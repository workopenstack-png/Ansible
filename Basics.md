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

First, your answers are correct! You're understanding the fundamentals.

A small refinement to Q4:

`changed: [comp20]` means Ansible successfully performed the task **and changed something on comp20**. For example, it created a directory that didn't previously exist.

Now, your next question is extremely important. I think part of the confusion from your Red Hat training comes from mixing up several products and technologies that have similar names.

Let's separate everything.

# 1. Is Ansible different from Kolla-Ansible?

**Yes. They are different things, but Kolla-Ansible is built on top of Ansible.**

Think about it this way:

Imagine Ansible is an engine, and Kolla-Ansible is a complete vehicle built using that engine.

- Ansible provides the automation engine.
- Kolla-Ansible provides the automation instructions specifically designed to deploy and operate OpenStack.

Ansible is a general-purpose automation and configuration management tool.

You can use it to:
- Install packages on Linux.
- Configure networking.
- Manage systemd services.
- Create users.
- Deploy configuration files.
- Manage Docker containers.
- Configure databases.
- Automate Kubernetes operations.

But Ansible doesn't inherently know how to deploy OpenStack.

That's where Kolla-Ansible comes in.

Kolla-Ansible provides the OpenStack-specific knowledge.

For example:

| Ansible | Kolla-Ansible |
|---|---|
| General automation engine | OpenStack deployment framework |
| Executes playbooks | Provides OpenStack playbooks |
| Understands inventory | Provides OpenStack inventory structure |
| Executes modules | Uses modules to manage OpenStack infrastructure |
| Supports Jinja2 templates | Provides OpenStack service configuration templates |
| Can manage Docker | Implements OpenStack container lifecycle management |

### A practical example

Suppose you want to deploy Keystone.

Ansible itself doesn't know:
- Which Keystone Docker image to use.
- Which configuration files Keystone requires.
- Which database credentials Keystone needs.
- Which RabbitMQ settings Keystone needs.
- Which container configuration is required.

Kolla-Ansible defines all these things.

It provides the necessary playbooks, roles, variables, templates and tasks.

Ansible executes those instructions.

That's the relationship.

# 2. What exactly is Ansible Core?

This is where many beginners get confused.

You might have heard these terms:

- Ansible
- Ansible Core
- Ansible Community Package
- Ansible Galaxy
- Ansible Collections
- Ansible Roles

They are related, but they are not interchangeable.

Let's understand them one by one.

## 2.1 Ansible Core (`ansible-core`)

Think of Ansible Core as the actual engine.

It provides the fundamental components required to execute automation.

For example:

- `ansible`
- `ansible-playbook`
- `ansible-vault`
- `ansible-doc`
- YAML playbook processing.
- Task execution engine.
- Inventory processing.
- Built-in modules and plugins.
- Variable processing.
- Conditional execution.

Without Ansible Core, you don't have the fundamental Ansible execution engine.

For example, consider:

```bash
ansible-playbook deploy.yml
```

The `ansible-playbook` executable comes from Ansible Core.

Similarly:

```bash
ansible-inventory
```

And:

```bash
ansible-doc
```

These are also provided by Ansible Core.

**Now something interesting about your own environment:**

You previously mentioned that your Kolla-Ansible virtual environment contains:

```text
ansible-core 2.18.19
```

That means your Kolla-Ansible environment has Ansible Core installed to execute its automation.

You can verify this yourself:

```bash
source /opt/osp25.1/bin/activate

ansible --version

ansible-playbook --version

ansible-inventory --version
```

Notice that these commands don't deploy OpenStack. They are tools provided by the Ansible automation engine.

Official documentation: [Ansible Core](https://docs.ansible.com/projects/ansible-core/devel/index.html?utm_source=chatgpt.com)

## 2.2 Ansible Community Package (`ansible`)

Now imagine Ansible Core provides the engine.

But you want to automate:
- VMware.
- AWS.
- Kubernetes.
- Windows.
- Networking equipment.
- Databases.

You need additional automation content, such as modules, plugins and roles.

This is where the Ansible Community Package comes in.

There are two commonly discussed installation packages:

| Package | What it contains |
|---|---|
| `ansible-core` | Core automation engine and built-in content |
| `ansible` | Ansible Core plus a curated collection of additional Ansible content |

An important distinction: installing the larger `ansible` package doesn't mean installing a completely different automation engine. It builds on Ansible Core.

You can also install only the collections you need.

Official documentation: [Ansible installation guide](https://docs.ansible.com/projects/ansible/latest/installation_guide/intro_installation.html?utm_source=chatgpt.com)

# 3. What is Ansible Galaxy?

This is another important concept.

Imagine you want to automate the installation of MySQL.

You could write everything yourself:

- Install MySQL.
- Create directories.
- Configure users.
- Deploy configuration.
- Start the service.
- Verify the service.

But somebody might already have created reusable automation for MySQL.

Wouldn't it be easier to reuse that?

That's the idea behind Ansible Galaxy.

**Ansible Galaxy is a platform for discovering and distributing reusable Ansible content.**

It provides access to things like:

- Roles.
- Collections.

### 3.1 What is an Ansible Role?

A role is a reusable structure for organizing automation.

For example:

```text
mysql/
├── tasks/
│   └── main.yml
├── handlers/
│   └── main.yml
├── templates/
│   └── mysql.cnf.j2
├── defaults/
│   └── main.yml
├── vars/
│   └── main.yml
└── files/
```

Each directory has a particular responsibility.

| Directory | Purpose |
|---|---|
| tasks | Automation instructions |
| handlers | Tasks triggered by notifications |
| templates | Jinja2 configuration templates |
| defaults | Default variables |
| vars | Role variables |
| files | Static files |

You will see this structure repeatedly when we start exploring Kolla-Ansible.

In fact, Kolla-Ansible is heavily organized around Ansible roles.

For example, it has roles for services such as:

- Keystone
- Nova
- Neutron
- Glance
- RabbitMQ
- HAProxy

Each role contains automation instructions for managing its respective service.

### 3.2 What is a Collection?

A collection is a packaging format for distributing Ansible automation content.

It can contain:

- Modules.
- Plugins.
- Roles.
- Playbooks.

For example, Docker automation content can be distributed through a collection.

You might encounter a module written like this:

```yaml
community.docker.docker_container:
```

Let's break it down:

```text
community.docker
       |
       v
   Collection

docker_container
       |
       v
     Module
```

The module manages Docker containers.

Compare that with:

```yaml
ansible.builtin.copy:
```

Here:

- `ansible.builtin` is the built-in collection namespace.
- `copy` is the module.

This notation is called the Fully Qualified Collection Name (FQCN).

**One thing to remember:**

Ansible Galaxy is not the Ansible engine. It is a distribution and discovery platform for reusable automation content.

You can interact with it using:

```bash
ansible-galaxy collection install community.docker
```

You can explore available collections here: [Ansible Galaxy](https://galaxy.ansible.com?utm_source=chatgpt.com).

More documentation: [Ansible Collections](https://docs.ansible.com/collections.html?utm_source=chatgpt.com)

---

# 4. What is Red Hat Ansible Automation Platform?

Now let's address your Red Hat training.

You might have encountered:

- Ansible.
- Ansible Core.
- Ansible Automation Controller.
- Automation Hub.
- Execution Environments.
- AWX.
- Ansible Navigator.
- Ansible Runner.

These belong to a larger automation ecosystem.

Red Hat offers a commercial enterprise automation product called **Red Hat Ansible Automation Platform (AAP).**

Think about the difference:

Ansible Core allows you to execute automation from the command line.

But imagine a company has 500 servers and 50 engineers.

The company might want:

- A centralized automation dashboard.
- User access control.
- Scheduled automation.
- Job history.
- Audit logs.
- Credential management.
- Centralized automation execution.
- Reusable automation environments.

This is where Ansible Automation Platform becomes useful.

Its components provide enterprise-level automation management.

A simplified picture:

```text
       RED HAT ANSIBLE AUTOMATION PLATFORM
                       |
          ---------------------------
          |                         |
          v                         v
  Automation Controller       Automation Hub
          |                         |
          v                         v
   Run automation jobs       Store/distribute
   Manage credentials        collections
   Schedule jobs             and content
          |
          v
   Execution Environments
          |
          v
     Managed Servers
```

You don't need to learn the entire platform right now.

For your Kolla-Ansible work, understanding Ansible Core, roles, collections and execution environments is more important initially.

# 5. What is Containerized Ansible? (The part that confused you in Red Hat training)

This is probably the most interesting concept.

You already know Docker and containers from your OpenStack work.

Let's use that knowledge.

Normally, your Ansible installation might look like this:

```text
cont1
  |
  ├── Python
  |
  ├── Ansible Core
  |
  ├── Ansible Collections
  |
  ├── Required Python Libraries
  |
  └── Playbooks
```

Everything is installed directly into the operating system or a Python virtual environment.

This is how you currently use Ansible with your Kolla-Ansible environment.

But imagine another engineer has:

- Ansible Core 2.18.
- Python 3.12.
- Docker collection version X.
- Specific Python libraries.

Another engineer has:

- Ansible Core 2.16.
- Python 3.11.
- Different collection versions.
- Different dependencies.

They might get different results when executing the same automation.

Managing these dependencies across many automation environments becomes difficult.

## 5.1 The solution: Execution Environments (EE)

Instead of installing everything directly on the host, you package the Ansible execution environment inside a container image.

For example:

```text
          EXECUTION ENVIRONMENT
             Docker Container
          ______________________
         |                      |
         |    Python            |
         |                      |
         |    Ansible Core      |
         |                      |
         |    Ansible Runner    |
         |                      |
         |    Collections       |
         |                      |
         |    Dependencies      |
         |______________________|
                    |
                    |
              Runs Playbooks
                    |
                    v
             Managed Servers
```

This container is called an **Ansible Execution Environment**.

It contains everything required to execute your automation.

The important thing is that the container acts as the Ansible control environment.

It connects to external managed servers and performs automation on them.

It doesn't mean that every managed server needs an Ansible container.

Official documentation: [Ansible Execution Environments](https://docs.ansible.com/projects/ansible/latest/getting_started_ee/index.html?utm_source=chatgpt.com)

## 5.2 Is this the same as Kolla-Ansible Docker containers?

Absolutely not!

This distinction is particularly important for you.

Let's compare:

| Ansible Execution Environment | Kolla OpenStack Containers |
|---|---|
| Runs Ansible automation | Runs OpenStack services |
| Contains Ansible Core | Contains OpenStack service software |
| Contains automation dependencies | Contains service dependencies |
| Acts as an automation control environment | Acts as an application runtime |
| Executes playbooks | Runs services such as Nova and Keystone |

For example:

```text
             ANSIBLE EXECUTION ENVIRONMENT
                        |
                        |
                 Executes Kolla tasks
                        |
          -----------------------------
          |                           |
          v                           v
        cont1                       comp1
          |                           |
          v                           v
      Docker Host                 Docker Host
          |                           |
     -------------                -------------
     |           |                |           |
  Keystone    RabbitMQ         Nova       Libvirt
```

In this example:

- The Execution Environment runs Ansible.
- Ansible executes Kolla-Ansible automation.
- Kolla-Ansible manages the Docker containers.
- The Docker containers run OpenStack services.

These are two completely different containerization concepts.

**And remember: Your current Kolla-Ansible deployment does not automatically require Ansible Execution Environments.** You are currently using a Python virtual environment for your Ansible installation.

---

# 6. Let's connect everything together

I want you to remember this hierarchy.

```text
                 ANSIBLE ECOSYSTEM
                        |
          +-------------+-------------+
          |                           |
          v                           v
     Ansible Core              Ansible Galaxy
          |                           |
          |                     Roles / Collections
          |                           |
          +-------------+-------------+
                        |
                        v
                 Ansible Playbooks
                        |
                        v
                 Ansible Execution
                        |
                        v
                 Managed Servers


                OPENSTACK ECOSYSTEM
                        |
                        v
                  KOLLA-ANSIBLE
                        |
          +-------------+-------------+
          |             |             |
          v             v             v
       Playbooks      Roles        Templates
          |             |             |
          +-------------+-------------+
                        |
                        v
                  Ansible Core
                        |
                        v
                 Docker Management
                        |
                        v
               OpenStack Containers
                        |
                        v
                  OpenStack Cloud
```

The diagram is conceptual: Galaxy is a content distribution platform, not a mandatory runtime component. Kolla-Ansible supplies its own automation content and uses Ansible Core to execute it.

---

# 7. Let's do a small practical exercise on your environment

I don't want you to install anything or change your production environment.

We will simply inspect what you already have.

Activate your existing environment:

```bash
source /opt/osp25.1/bin/activate
```

Now execute these commands one by one.

**Command 1:**

```bash
ansible --version
```

Understand:
- Which Ansible version is installed?
- Which Python interpreter is being used?
- Where is the Ansible configuration file?

**Command 2:**

```bash
ansible-playbook --version
```

This shows the version of the playbook execution tool.

**Command 3:**

```bash
ansible-galaxy --version
```

This checks the Galaxy CLI.

**Command 4:**

```bash
pip show ansible-core
```

This shows the installed Ansible Core package details.

**Command 5:**

```bash
ansible-doc -l | head -30
```

This displays some available Ansible modules.

Don't worry about understanding all the modules yet.

We are just exploring the environment.

---

# 8. What comes next?

Our next lesson will be:

## Ansible Inventory — Understanding how Kolla-Ansible identifies and manages your OpenStack infrastructure.

This is where things will become interesting.

We will take your actual inventory:

```text
/root/kolla-ansible/ansible/inventory/multinode
```

And understand:

1. What are inventory groups?
2. What is the difference between `[control]`, `[compute]` and `[network]`?
3. What are parent and child groups?
4. What are `group_vars` and `host_vars`?
5. What is `ansible_host`?
6. What are `ansible_user` and `ansible_ssh_private_key_file`?
7. How does Ansible know which machine should receive which task?
8. How does Kolla-Ansible use inventory groups to determine service placement?

We will also investigate how the inventory influences the actual OpenStack deployment.

**One request:** Run the five practical commands above and share their output. We will use your actual Ansible 2.18.19 environment as our classroom rather than creating an unrelated theoretical environment.

I want you to reach a stage where you can independently read Kolla-Ansible's source code and understand what it is doing, not just execute its commands.

root@cont1:~# source /opt/osp25.1/bin/activate
(osp25.1) root@cont1:~# ansible --version
ansible [core 2.18.19]
  config file = /etc/ansible/ansible.cfg
  configured module search path = ['/root/.ansible/plugins/modules', '/usr/share/ansible/plugins/modules']
  ansible python module location = /opt/osp25.1/lib/python3.12/site-packages/ansible
  ansible collection location = /root/.ansible/collections:/usr/share/ansible/collections
  executable location = /opt/osp25.1/bin/ansible
  python version = 3.12.3 (main, Nov 25 2026, 18:13:16) [GCC 13.3.0] (/opt/osp25.1/bin/python3)
  jinja version = 3.1.6
  libyaml = True
(osp25.1) root@cont1:~# ansible-playbook --version
ansible-playbook [core 2.18.19]
  config file = /etc/ansible/ansible.cfg
  configured module search path = ['/root/.ansible/plugins/modules', '/usr/share/ansible/plugins/modules']
  ansible python module location = /opt/osp25.1/lib/python3.12/site-packages/ansible
  ansible collection location = /root/.ansible/collections:/usr/share/ansible/collections
  executable location = /opt/osp25.1/bin/ansible-playbook
  python version = 3.12.3 (main, Nov 25 2026, 18:13:16) [GCC 13.3.0] (/opt/osp25.1/bin/python3)
  jinja version = 3.1.6
  libyaml = True
(osp25.1) root@cont1:~# ansible-galaxy --version
ansible-galaxy [core 2.18.19]
  config file = /etc/ansible/ansible.cfg
  configured module search path = ['/root/.ansible/plugins/modules', '/usr/share/ansible/plugins/modules']
  ansible python module location = /opt/osp25.1/lib/python3.12/site-packages/ansible
  ansible collection location = /root/.ansible/collections:/usr/share/ansible/collections
  executable location = /opt/osp25.1/bin/ansible-galaxy
  python version = 3.12.3 (main, Nov 25 2026, 18:13:16) [GCC 13.3.0] (/opt/osp25.1/bin/python3)
  jinja version = 3.1.6
  libyaml = True
(osp25.1) root@cont1:~# pip show ansible-core
Name: ansible-core
Version: 2.18.19
Summary: Radically simple IT automation
Home-page: https://ansible.com/
Author: Ansible Project
Author-email:
License:
Location: /opt/osp25.1/lib/python3.12/site-packages
Requires: cryptography, jinja2, packaging, PyYAML, resolvelib
Required-by: kolla-ansible
(osp25.1) root@cont1:~# ansible-doc -l | head -30
ansible.builtin.add_host                                   Add a host (and ...
ansible.builtin.apt                                        Manages apt-pack...
ansible.builtin.apt_key                                    Add or remove an...
ansible.builtin.apt_repository                             Add and remove A...
ansible.builtin.assemble                                   Assemble configu...
ansible.builtin.assert                                     Asserts given ex...
ansible.builtin.async_status                               Obtain status of...
ansible.builtin.blockinfile                                Insert/update/re...
ansible.builtin.command                                    Execute commands...
ansible.builtin.copy                                       Copy files to re...
ansible.builtin.cron                                       Manage cron.d an...
ansible.builtin.deb822_repository                          Add and remove d...
ansible.builtin.debconf                                    Configure a .deb...
ansible.builtin.debug                                      Print statements...
ansible.builtin.dnf                                        Manages packages...
ansible.builtin.dnf5                                       Manages packages...
ansible.builtin.dpkg_selections                            Dpkg package sel...
ansible.builtin.expect                                     Executes a comma...
ansible.builtin.fail                                       Fail with custom...
ansible.builtin.fetch                                      Fetch files from...
ansible.builtin.file                                       Manage files and...
ansible.builtin.find                                       Return a list of...
ansible.builtin.gather_facts                               Gathers facts ab...
ansible.builtin.get_url                                    Downloads files ...
ansible.builtin.getent                                     A wrapper to the...
ansible.builtin.git                                        Deploy software ...
ansible.builtin.group                                      Add or remove gr...
ansible.builtin.group_by                                   Create Ansible g...
ansible.builtin.hostname                                   Manage hostname
ansible.builtin.import_playbook                            Import a playboo...
(osp25.1) root@cont1:~#
Excellent. Now we have confirmed something important: your actual Kolla-Ansible environment is using **Ansible Core 2.18.19**, installed inside your Python virtual environment.

Let's examine your output like an Ansible engineer would, rather than simply checking whether the commands work.

# Lesson 2: Understanding your actual Ansible installation

## 1. What happens when you activate the virtual environment?

You executed:

```bash
source /opt/osp25.1/bin/activate
```

Your prompt changed to:

```text
(osp25.1) root@cont1:~#
```

What does this mean?

Your system now uses the Python environment located at:

```text
/opt/osp25.1/
```

This environment contains the Python packages required by your Kolla-Ansible installation.

Your Ansible installation is not necessarily the same as the system-wide Ansible installation.

Look at this line:

```text
executable location = /opt/osp25.1/bin/ansible
```

This tells us that when you execute:

```bash
ansible
```

Linux finds the executable inside your virtual environment.

Similarly:

```text
ansible python module location =
/opt/osp25.1/lib/python3.12/site-packages/ansible
```

This is where the Ansible Core Python package is installed.

And:

```text
python version = 3.12.3
```

This is the Python interpreter used by your Ansible installation.

### Understand the relationship

```text
cont1
  |
  +-- Python Virtual Environment
         |
         +-- /opt/osp25.1/
                |
                +-- bin/
                |    |
                |    +-- ansible
                |    +-- ansible-playbook
                |    +-- ansible-galaxy
                |    +-- ansible-doc
                |
                +-- lib/python3.12/
                     |
                     +-- site-packages/
                            |
                            +-- ansible/
                            +-- kolla_ansible/
                            +-- jinja2/
                            +-- yaml/
```

This is a simplified view of your installation.

**Important:** Kolla-Ansible is installed in the same Python environment, but it is a separate Python package from Ansible Core.

---

## 2. Let's understand your Ansible configuration file

You got:

```text
config file = /etc/ansible/ansible.cfg
```

This is very important.

Ansible has a configuration file that controls its default execution behaviour.

For example, it can control:

- Default inventory location.
- Number of parallel connections.
- SSH connection settings.
- Privilege escalation defaults.
- Default roles and collections paths.
- Output formatting.
- Fact caching.

Think of `ansible.cfg` as the configuration file for the Ansible engine itself.

It is different from the Kolla-Ansible configuration file.

For example:

| Configuration | Responsibility |
|---|---|
| `/etc/ansible/ansible.cfg` | Ansible execution behaviour |
| `/etc/kolla/globals.yml` | OpenStack deployment configuration |
| Kolla-Ansible inventory | Infrastructure hosts and groups |

One important detail: Ansible can discover configuration files from multiple locations, and its precedence rules determine which one is used. We will study that later.

For now, let's inspect your configuration:

```bash
ansible-config dump --only-changed
```

This is a read-only command.

It displays settings that differ from Ansible's defaults.

Also execute:

```bash
ansible-config view
```

This displays the active configuration file's contents.

Do not modify anything.

## 3. What are these module search paths?

Your output:

```text
configured module search path =
['/root/.ansible/plugins/modules',
 '/usr/share/ansible/plugins/modules']
```

Remember our earlier discussion about modules?

Ansible uses modules to perform operations on managed machines.

For example:

```yaml
ansible.builtin.copy:
```

Ansible needs to locate the implementation of the `copy` module.

These paths tell Ansible where to look for additional modules.

There is another important line:

```text
ansible collection location =
/root/.ansible/collections:/usr/share/ansible/collections
```

This is where Ansible searches for installed collections.

Remember our example:

```yaml
community.docker.docker_container:
```

Ansible needs to find the `community.docker` collection before it can use that module.

The paths above tell it where to search.

We will later investigate which collections Kolla-Ansible actually uses.

---

## 4. What did `pip show ansible-core` tell us?

Your output contains:

```text
Name: ansible-core
Version: 2.18.19
Required-by: kolla-ansible
```

This is particularly interesting.

It tells us:

1. Ansible Core version 2.18.19 is installed.
2. It is installed inside your Kolla-Ansible virtual environment.
3. Kolla-Ansible declares Ansible Core as a dependency.

In other words:

```text
Kolla-Ansible
      |
      | Requires
      v
 Ansible Core
      |
      v
 Executes automation
```

This confirms the relationship we discussed earlier.

---

## 5. Understanding `ansible-doc -l`

You executed:

```bash
ansible-doc -l | head -30
```

And received:

```text
ansible.builtin.apt
ansible.builtin.copy
ansible.builtin.command
ansible.builtin.debug
ansible.builtin.file
ansible.builtin.service
```

This command lists available Ansible module documentation.

Here is something I want you to understand.

Suppose you encounter this task inside Kolla-Ansible:

```yaml
- name: Create configuration directory
  ansible.builtin.file:
    path: /etc/kolla/nova
    state: directory
```

You don't have to search Google to understand what `ansible.builtin.file` does.

You can execute:

```bash
ansible-doc ansible.builtin.file
```

It displays:
- What the module does.
- Available parameters.
- Required parameters.
- Examples.
- Return values.

Similarly:

```bash
ansible-doc ansible.builtin.template
```

```bash
ansible-doc ansible.builtin.copy
```

```bash
ansible-doc ansible.builtin.command
```

**This is one of the most useful habits you can develop while reading Kolla-Ansible source code.**

Whenever you encounter an unfamiliar module, use `ansible-doc`.

# 6. Now let's move towards the actual Kolla-Ansible internals

We have finished inspecting your Ansible installation.

Now I want to start teaching you something that directly affects every Kolla-Ansible deployment: **Inventory**.

You already know inventory is a list of servers. But that is only half of the story.

In Kolla-Ansible, inventory is also used to determine service placement.

For example:

- Which servers are controllers?
- Which servers are compute nodes?
- Which servers run Neutron agents?
- Which servers run Cinder services?
- Which servers participate in RabbitMQ?
- Which servers should receive particular configuration files?

Ansible uses inventory groups to target machines, while Kolla-Ansible uses those groups in its automation logic.

## 7. Our next practical exercise

Let's inspect your actual Kolla-Ansible inventory.

I remember your inventory is located at:

```text
/root/kolla-ansible/ansible/inventory/multinode
```

Execute these commands.

**Step 1: Check the inventory file**

```bash
ls -lh /root/kolla-ansible/ansible/inventory/multinode
```

**Step 2: Display the inventory structure**

```bash
ansible-inventory \
-i /root/kolla-ansible/ansible/inventory/multinode \
--graph
```

This is particularly useful because it displays inventory groups and their members in a tree-like structure.

**Step 3: Check inventory variables for a particular host**

```bash
ansible-inventory \
-i /root/kolla-ansible/ansible/inventory/multinode \
--host cont1
```

This displays the variables associated with that host, if it is defined under that inventory hostname.

Don't worry if the output is large. We will interpret it together.

### What I want you to understand in the next lesson

We will investigate this question:

**Suppose cont1, cont2 and cont3 belong to the `[control]` group. How does Ansible know that a particular task should execute on all three controllers rather than on compute nodes?**

Once you understand that, we can investigate how Kolla-Ansible uses inventory groups, roles and variables to deploy actual OpenStack services.

We are moving from knowing Ansible commands to understanding how the automation engine thinks and executes instructions.
