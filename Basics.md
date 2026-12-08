Aditya, I think this is one of the most important skills you can develop in your OpenStack career.

You have spent approximately one year working with Kolla-Ansible and production OpenStack. You already know how to execute deployment commands, investigate container issues, check service health, troubleshoot compute nodes, and work with Ceph.

But there is a gap: **you know how to operate Kolla-Ansible, but you don't yet fully understand how Ansible makes everything happen behind the scenes.**

I want to change that.

And I don't want to teach you Ansible just so you can write a few playbooks or memorize commands. I want you to reach a level where, when you execute:

```bash
kolla-ansible -i inventory deploy
```

and thousands of lines appear on your terminal, you can understand:

- Which machine is executing the task?
- Which machine is receiving the task?
- Where is the task defined?
- How does Ansible decide what to execute?
- What does `ok`, `changed`, `skipped`, `failed`, and `unreachable` actually mean?
- How does Ansible connect to remote servers?
- How does Kolla-Ansible generate configurations for OpenStack services?
- How do Jinja2 templates become actual configuration files?
- How does Ansible manage Docker containers?
- How do handlers, variables, roles, tags, and conditionals work?
- How does Kolla-Ansible decide whether to create, update, restart, or recreate a container?

Ultimately, I want you to be able to open the Kolla-Ansible source code, follow the execution flow, and understand what is happening without blindly trusting the deployment output.

# 1. First, understand what we are going to learn

We will divide this into six levels.

| Level | What you will learn |
|---|---|
| 1. Ansible Fundamentals | Architecture, inventory, control node, managed nodes, modules, tasks, plays and playbooks |
| 2. Ansible Intermediate | Variables, facts, conditions, loops, handlers, templates and Jinja2 |
| 3. Ansible Advanced | Roles, task inclusion, imports, delegation, privilege escalation, tags, blocks and error handling |
| 4. Kolla-Ansible Internals | Directory structure, playbook execution, role execution, variables and configuration generation |
| 5. Kolla Container Management | Docker modules, configuration deployment, container comparisons, restart and recreation logic |
| 6. Production-Level Debugging | Reading Ansible output, tracing tasks, debugging failures, understanding execution flow and modifying playbooks safely |

We will use your existing OpenStack environment as our practical learning environment.

**One important rule:** We will initially use read-only exercises and small laboratory playbooks. We will not experiment with deployment, configuration changes or container restarts in your production OpenStack environment.

# 2. Before Ansible: understand its architecture

Let's start from absolute zero.

Imagine you have an OpenStack environment:

```text
                 YOUR TERMINAL
                      |
                      |
                CONTROLLER 1
                 (cont1)
                      |
                Ansible runs
                      |
          -------------------------
          |           |           |
        cont2       cont3       comp1
          |           |           |
       Docker      Docker      Docker
          |           |           |
       Keystone    RabbitMQ    Nova Compute
```

Suppose you want to configure Nova Compute on 20 compute nodes.

Would you SSH into all 20 servers and configure them individually?

No. This is where Ansible helps.

You write the automation instructions once, tell Ansible which servers should receive those instructions, and Ansible takes care of executing them.

## 2.1 The two most important components

Ansible divides the environment into two major parts.

### A. Control Node

The control node is the machine from which you execute Ansible commands.

For example, when you activate your environment:

```bash
source /opt/osp25.1/bin/activate
```

And execute:

```bash
kolla-ansible -i /root/kolla-ansible/ansible/inventory/multinode deploy
```

The machine where this command executes acts as the Ansible control node.

It is responsible for:
- Reading playbooks.
- Reading inventory.
- Loading variables.
- Processing tasks.
- Connecting to remote machines.
- Executing Ansible modules.
- Collecting execution results.

**Important:** The control node does not necessarily have to be a controller in OpenStack. It can be your laptop, a management server or another machine.

### B. Managed Nodes

These are the machines Ansible manages.

In your environment, examples include:

- cont1
- cont2
- cont3
- compute nodes
- Other infrastructure nodes

Ansible generally connects to Linux managed nodes using SSH.

It executes the required operations on those machines and collects the results.

Ansible normally does not require its agent to be installed on every managed Linux server.

This is called an **agentless architecture**. [docs.ansible.com](https://docs.ansible.com/projects/ansible/latest/dev_guide/overview_architecture.html?utm_source=chatgpt.com)

---

# 3. Understand the five fundamental building blocks

Before opening Kolla-Ansible source code, you need to understand five terms.

| Component | Simple meaning |
|---|---|
| Inventory | Which machines should Ansible manage? |
| Playbook | What overall work should Ansible perform? |
| Play | Which machines should receive a particular set of instructions? |
| Task | What individual operation should be performed? |
| Module | Which tool actually performs that operation? |

Let's understand them using an example.

Imagine you want Ansible to install Docker on three servers.

### 3.1 Inventory

An inventory is simply a list of machines that Ansible knows about.

Example:

```ini
[controllers]
cont1
cont2
cont3

[computes]
comp1
comp2
comp3
```

Here:

- `[controllers]` is a group.
- `[computes]` is another group.
- `cont1`, `cont2`, etc. are hosts.

Think of inventory as your organization's server directory.

In Kolla-Ansible, the multinode inventory performs this job on a much larger scale.

It defines groups such as:

```ini
[control]
...

[compute]
...

[network]
...

[storage]
...
```

Kolla-Ansible uses these groups to determine which machines should receive particular services and operations.

### 3.2 Playbook

A playbook is a YAML file containing automation instructions.

For example:

```yaml
---
- name: Install Docker on compute nodes

  hosts: computes

  become: true

  tasks:

    - name: Install Docker package
      ansible.builtin.apt:
        name: docker.io
        state: present
```

Don't worry about understanding every line yet.

Just understand the structure.

### 3.3 Play

This section:

```yaml
- name: Install Docker on compute nodes
  hosts: computes
```

defines a play.

It tells Ansible:

"I want you to execute the following instructions against the machines belonging to the `computes` group."

A play connects the inventory with the tasks.

### 3.4 Task

This section:

```yaml
- name: Install Docker package
```

is a task.

A task represents one individual operation.

A playbook can contain hundreds of tasks.

For example:

1. Check whether Docker is installed.
2. Install Docker if missing.
3. Create a configuration directory.
4. Deploy a configuration file.
5. Start the Docker service.

Each operation can be represented by an individual task.

### 3.5 Module

Now look at this:

```yaml
ansible.builtin.apt:
```

This is an Ansible module.

A module is the actual implementation that performs the operation.

Here, the APT module manages packages on Debian/Ubuntu systems.

Ansible provides many modules:

| Module | Purpose |
|---|---|
| `apt` | Manage Ubuntu/Debian packages |
| `copy` | Copy files |
| `template` | Generate files using Jinja2 |
| `file` | Manage files and directories |
| `service` | Manage services |
| `command` | Execute commands |
| `shell` | Execute shell commands |
| `debug` | Display information |
| `docker_container` | Manage Docker containers |

One important distinction:

**A task describes what needs to happen. A module implements how that operation happens.**

This distinction will become extremely important when we start reading Kolla-Ansible's source code. [docs.ansible.com](https://docs.ansible.com/projects/ansible-core/devel/getting_started/basic_concepts.html?utm_source=chatgpt.com)


---

# 4. Now connect these concepts to Kolla-Ansible

Let's take a real-world example.

You execute:

```bash
kolla-ansible -i /root/kolla-ansible/ansible/inventory/multinode deploy
```

Here is the conceptual execution flow:

```text
                 kolla-ansible deploy
                          |
                          v
                   Kolla-Ansible CLI
                          |
                          v
                    Ansible Engine
                          |
             -------------------------
             |                       |
             v                       v
         Inventory               Playbook
             |                       |
             v                       v
       Server groups            Plays and Tasks
                                     |
                                     v
                                  Modules
                                     |
                                     v
                              SSH / Connection
                                     |
                 -------------------------------
                 |              |              |
               cont1           cont2          comp1
                 |              |              |
                 v              v              v
              Execute         Execute        Execute
               tasks           tasks          tasks
```

This is a simplified conceptual diagram. Kolla-Ansible also performs controller-side operations, uses delegation, and executes tasks locally where required.

The important thing is that **Kolla-Ansible is not independently performing thousands of operations. It uses Ansible's execution engine and supplies its own playbooks, roles, variables, templates and modules.**

This is why learning Ansible will make Kolla-Ansible much easier to understand.

# 5. Why does Ansible display thousands of lines?

This is something you specifically mentioned, so let's understand it now.

When Ansible executes a playbook, you might see:

```text
TASK [Gathering Facts] *************************

ok: [cont1]
ok: [cont2]
ok: [comp1]

TASK [Checking Docker installation] ************

ok: [cont1]
changed: [cont2]
ok: [comp1]

TASK [Creating configuration directory] ********

changed: [cont1]
changed: [cont2]
changed: [comp1]
```

These statuses are extremely important.

| Status | Meaning |
|---|---|
| `ok` | Task executed successfully; no change was required. |
| `changed` | Task executed successfully and modified something. |
| `skipping` | Task was not executed because its condition wasn't satisfied. |
| `failed` | Task execution failed. |
| `unreachable` | Ansible couldn't establish a connection to the host. |
| `ignored` | A failure occurred, but the playbook was instructed to ignore it. |

### Understand `ok` and `changed` with an example

Suppose Ansible has this task:

```yaml
- name: Create Docker directory
  ansible.builtin.file:
    path: /etc/docker
    state: directory
```

**First execution:**

The directory doesn't exist.

Ansible creates it.

Result:

```text
changed: [cont1]
```

**Second execution:**

The directory already exists in the desired state.

Ansible doesn't need to modify anything.

Result:

```text
ok: [cont1]
```

This introduces an important Ansible concept called **Idempotency**.

It means that executing the same automation repeatedly should not produce unnecessary changes once the desired state has been achieved.

This is fundamental to configuration management. [docs.ansible.com](https://docs.ansible.com/projects/ansible/latest/getting_started/introduction.html?utm_source=chatgpt.com)

---

# 6. How I want us to study

I don't want to give you 50 Ansible commands and expect you to remember them.

We will follow this teaching pattern:

1. Understand one concept.
2. Understand why it exists.
3. Understand how it works internally.
4. Connect it to Kolla-Ansible.
5. Perform a practical exercise.
6. Ask questions to verify your understanding.
7. Move to the next concept.

We will eventually investigate your actual Kolla-Ansible 2025.1 source code at:

```text
/root/kolla-ansible
```

And your Python virtual environment:

```text
/opt/osp25.1
```

We will also use small experiments with Docker and systemd to understand what Ansible actually does to a managed server.

Our eventual objective is to trace something like:

```text
Kolla deployment command
        |
        v
Ansible playbook
        |
        v
OpenStack service role
        |
        v
Configuration variables
        |
        v
Jinja2 template
        |
        v
Generated configuration
        |
        v
Configuration deployed to host
        |
        v
Docker container management
        |
        v
OpenStack service running
```

That is the level of understanding I want you to develop.

## 7. Your first understanding test

Before moving to the next lesson, answer these four questions in your own words. Don't worry about giving technically perfect answers.

**Q1.** Suppose you execute an Ansible playbook from `cont1` and want to configure Docker on `comp20`.

Which machine is the control node, and which is the managed node?

**Q2.** What is the difference between inventory and a playbook?

**Q3.** Consider this task:

```yaml
- name: Create a directory
  ansible.builtin.file:
    path: /opt/test
    state: directory
```

Which part is the task, and which part is the module?

**Q4.** Ansible executes a task and displays:

```text
changed: [comp20]
```

Does this mean Ansible encountered an error, or does it mean something else?

We'll discuss your answers before proceeding.

**One last thing:** Keep the official [Ansible documentation](https://docs.ansible.com/projects/ansible/latest/) bookmarked. We'll use it as a reference, but I'll explain the concepts in practical OpenStack language rather than making you read technical documentation independently.

Let's build your understanding properly, one concept at a time.
