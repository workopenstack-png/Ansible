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
my inventory was at root/multinode remeber this and yes the graph commnad presented in trree structure i cant paste as it is too long -i /root/kolla-ansible/ansible/inventory/multinode \
--host cont1
[WARNING]: Invalid characters were found in group names but not replaced, use -vvvv to see details
[WARNING]: Could not match supplied host pattern, ignoring: cont1
usage: ansible-inventory [-h] [--version] [-v] [-i INVENTORY] [-l SUBSET] [--vault-id VAULT_IDS] [-J | --vault-password-file VAULT_PASSWORD_FILES] [--playbook-dir BASEDIR] [-e EXTRA_VARS] [--list]
                         [--host HOST] [--graph] [-y] [--toml] [--vars] [--export] [--output OUTPUT_FILE]
                         [group]

Show Ansible inventory information, by default it uses the inventory script JSON format

positional arguments:
  group                 The name of a group in the inventory, relevant when using --graph

options:
  --export              When doing --list, represent in a way that is optimized for export,not as an accurate representation of how Ansible has processed it
  --output OUTPUT_FILE  When doing --list, send the inventory to a file instead of to the screen
  --playbook-dir BASEDIR
                        Since this tool does not use playbooks, use this as a substitute playbook directory. This sets the relative path for many features including roles/ group_vars/ etc.
  --toml                Use TOML format instead of default JSON, ignored for --graph
  --vars                Add vars to graph display, ignored unless used with --graph
  --vault-id VAULT_IDS  the vault identity to use. This argument may be specified multiple times.
  --vault-password-file VAULT_PASSWORD_FILES, --vault-pass-file VAULT_PASSWORD_FILES
                        vault password file
  --version             show program's version number, config file location, configured module search path, module location, executable location and exit
  -J, --ask-vault-password, --ask-vault-pass
                        ask for vault password
  -e EXTRA_VARS, --extra-vars EXTRA_VARS
                        set additional variables as key=value or YAML/JSON, if filename prepend with @. This argument may be specified multiple times.
  -h, --help            show this help message and exit
  -i INVENTORY, --inventory INVENTORY, --inventory-file INVENTORY
                        specify inventory host path or comma separated host list. --inventory-file is deprecated. This argument may be specified multiple times.
  -l SUBSET, --limit SUBSET
                        further limit selected hosts to an additional pattern
  -v, --verbose         Causes Ansible to print more debug messages. Adding multiple -v will increase the verbosity, the builtin plugins currently evaluate up to -vvvvvv. A reasonable level to start is   
                        -vvv, connection debugging might require -vvvv. This argument may be specified multiple times.
  -y, --yaml            Use YAML format instead of default JSON, ignored for --graph

Actions:
  One of following must be used on invocation, ONLY ONE!

  --graph               create inventory graph, if supplying pattern it must be a valid group name. It will ignore limit
  --host HOST           Output specific host info, works as inventory script. It will ignore limit
  --list                Output all hosts info, works as inventory script
ERROR! You must pass a single valid host to --host parameter
(osp25.1) root@cont1:~# ansible-inventory -i /root/multinode --host cont1
[WARNING]: Invalid characters were found in group names but not replaced, use -vvvv to see details
{
    "discovered_interpreter_python": {
        "__ansible_unsafe": "/usr/bin/python3.12"
    }
}
(osp25.1) root@cont1:~#
You're right. Your actual inventory is located at:

```bash
/root/multinode
```

I'll use this path for all our future Kolla-Ansible exercises.

Also, your output has revealed something interesting. Let's understand it rather than just moving forward.

# 1. Why did the first command fail?

You initially executed:

```bash
ansible-inventory -i /root/kolla-ansible/ansible/inventory/multinode --host cont1
```

You received:

```text
Could not match supplied host pattern, ignoring: cont1
```

There were actually two issues:

1. We were using the wrong inventory file.
2. Ansible couldn't find a host named `cont1` in that inventory.

Remember, `--host` expects the hostname or inventory alias defined in the inventory, not necessarily the machine's actual Linux hostname.

# 2. Why did the second command return only this?

You executed:

```bash
ansible-inventory -i /root/multinode --host cont1
```

Output:

```json
{
    "discovered_interpreter_python": {
        "__ansible_unsafe": "/usr/bin/python3.12"
    }
}
```

This tells us that Ansible recognizes `cont1` as an inventory host.

However, the output only contains one variable: `discovered_interpreter_python`.

This variable identifies the Python interpreter discovered for that host during Ansible fact gathering.

It does not mean that Ansible has discovered all the host's configuration.

We will study facts and inventory variables separately.

# 3. Let's understand your inventory without displaying thousands of lines

Since your inventory graph is very large, we don't need to paste everything.

Instead, execute this:

```bash
ansible-inventory -i /root/multinode --list | python3 -c '
import json, sys
data = json.load(sys.stdin)

for group, details in data.items():
    if group.startswith("_"):
        continue
    hosts = details.get("hosts", [])
    print(f"\n[{group}]")
    for host in hosts[:10]:
        print(f"  {host}")
    if len(hosts) > 10:
        print(f"  ... and {len(hosts)-10} more")
'
```

This will show:
- Inventory group names.
- Up to 10 hosts per group.
- Number of additional hosts where applicable.

It won't modify anything.

Then execute:

```bash
ansible-inventory -i /root/multinode --graph control
```

Replace `control` with an actual group name if your inventory uses a different name.

This displays only that group's hierarchy.

---

# 4. One important concept before our next lesson

I want you to understand the difference between these three things:

| Term | Meaning |
|---|---|
| Linux hostname | Name configured on the operating system |
| Inventory hostname | Name by which Ansible identifies a machine |
| `ansible_host` | Actual address Ansible uses to connect to that machine |

For example, your inventory might contain:

```ini
[control]
controller01 ansible_host=192.168.12.11
```

Here:

- `controller01` is the inventory hostname.
- `192.168.12.11` is the connection address.
- The actual Linux hostname might be `cont1`.

This distinction becomes very important in production environments.

**Our next objective:** Understand how Ansible translates inventory groups into actual task execution on your OpenStack controllers and compute nodes.

Run the inventory summary command and share its output. We'll use your real inventory to learn the next concept.
yes this is also my confusion when i need to deoply the cloud this always confuses me how /etc/host entries and hostname and manged node names are connected can you give me different permutation and combination to understand like names changed and inventory name is differnet ,also explain me this commnad as it is a prduction cluster so i dont feel like confifent i dont want to break anything ansible-inventory -i /root/multinode --list | python3 -c '
import json, sys
data = json.load(sys.stdin)

for group, details in data.items():
    if group.startswith("_"):
        continue
    hosts = details.get("hosts", [])
    print(f"\n[{group}]")
    for host in hosts[:10]:
        print(f"  {host}")
    if len(hosts) > 10:
        print(f"  ... and {len(hosts)-10} more")
'
This is an excellent question, and honestly, this confusion is very common when people start working with Ansible in production environments.

I want you to understand three different naming systems:

1. Linux hostname
2. `/etc/hosts` entries and DNS resolution
3. Ansible inventory hostname

They are connected, but **they are not the same thing, and they don't have to contain identical names.**

We'll use your OpenStack environment to understand this.

Also, your concern about executing commands on a production cluster is absolutely valid. We will distinguish between commands that only inspect information and commands that can actually change infrastructure.

# Part 1: Understand the three naming systems

## 1. Linux hostname

Every Linux machine has a hostname.

For example, on your controller:

```bash
hostname
```

Output:

```text
cont1
```

This tells us that the operating system identifies itself as `cont1`.

You can also execute:

```bash
hostnamectl
```

This displays hostname-related information.

A hostname is configured at the operating-system level.

For example:

| Machine | Linux hostname |
|---|---|
| Controller 1 | cont1 |
| Controller 2 | cont2 |
| Controller 3 | cont3 |
| Compute 1 | comp1 |
| Compute 2 | comp2 |

The hostname helps identify the machine within the operating system and across the network.

## 2. What is `/etc/hosts`?

Now imagine cont1 wants to communicate with cont2.

It needs to know the IP address of cont2.

One way Linux resolves hostnames is through `/etc/hosts`.

For example, cont1 might have:

```text
192.168.12.11    cont1
192.168.12.12    cont2
192.168.12.13    cont3
192.168.12.21    comp1
192.168.12.22    comp2
```

This is essentially a local name-to-IP mapping.

Think of it as a small address book.

When an application attempts to resolve `cont2`, the operating system can consult this file and obtain `192.168.12.12`.

However, `/etc/hosts` is not the only name-resolution mechanism. DNS can also perform this job.

Linux generally follows the configured lookup order in:

```bash
cat /etc/nsswitch.conf
```

Look for:

```text
hosts: files dns
```

This means the system checks local files before DNS.

The actual order depends on the configured NSS settings.

**Important:** `/etc/hosts` does not tell Ansible which machines to manage. It helps the operating system resolve names into IP addresses.

That distinction is extremely important.

## 3. What is Ansible Inventory Hostname?

Now we come to the third naming system.

Suppose your inventory contains:

```ini
[control]
cont1
cont2
cont3
```

Here, `cont1`, `cont2` and `cont3` are called **inventory hostnames** or inventory aliases.

They are the names Ansible uses to identify the machines in its inventory.

But what if your inventory looks like this?

```ini
[control]
controller01 ansible_host=192.168.12.11
controller02 ansible_host=192.168.12.12
controller03 ansible_host=192.168.12.13
```

Now something interesting happens.

Ansible sees:

```text
controller01
```

But it connects to:

```text
192.168.12.11
```

Why?

Because of this variable:

```ini
ansible_host=192.168.12.11
```

It explicitly tells Ansible which address to use for the connection.

Let's understand this with different combinations.

# Part 2: Different permutations and combinations

These examples are important. Read them carefully.

## Scenario 1: All three names are identical

Linux hostname:

```text
cont1
```

`/etc/hosts`:

```text
192.168.12.11 cont1
```

Inventory:

```ini
[control]
cont1
```

What happens?

1. Ansible reads the inventory hostname `cont1`.
2. It doesn't find an explicit `ansible_host`.
3. It uses `cont1` as the connection address.
4. The operating system resolves `cont1` using `/etc/hosts` or DNS.
5. SSH connects to `192.168.12.11`.
6. The remote operating system identifies itself as `cont1`.

Everything matches.

This is the simplest arrangement.

## Scenario 2: Inventory name is different from Linux hostname

Linux hostname:

```text
cont1
```

`/etc/hosts`:

```text
192.168.12.11 cont1
```

Inventory:

```ini
[control]
controller01 ansible_host=192.168.12.11
```

What happens?

| Component | Value |
|---|---|
| Linux hostname | cont1 |
| `/etc/hosts` name | cont1 |
| Inventory hostname | controller01 |
| `ansible_host` | 192.168.12.11 |

Ansible identifies the machine as `controller01`.

But it connects to `192.168.12.11`.

After connecting, if you execute:

```bash
hostname
```

on that remote machine, it returns:

```text
cont1
```

**This is perfectly valid.**

The inventory alias does not have to match the Linux hostname.

## Scenario 3: Inventory name and Linux hostname are different, but DNS is used

Linux hostname:

```text
cont1
```

DNS record:

```text
controller01.example.com -> 192.168.12.11
```

Inventory:

```ini
[control]
controller01.example.com
```

Here:

- Ansible identifies the host using its FQDN.
- The operating system resolves that FQDN through DNS.
- SSH connects to the resulting IP.
- The remote machine still identifies itself as `cont1`.

Again, perfectly valid.

## Scenario 4: Inventory name is different, and `/etc/hosts` resolves it

Linux hostname:

```text
cont1
```

`/etc/hosts`:

```text
192.168.12.11 controller01
```

Inventory:

```ini
[control]
controller01
```

There is no `ansible_host`.

What happens?

Ansible uses `controller01` as the connection address.

The operating system checks `/etc/hosts`, resolves it to `192.168.12.11`, and SSH connects to that address.

The remote hostname remains `cont1`.

## Scenario 5: Inventory alias and IP are completely different

Linux hostname:

```text
openstack-controller-a
```

`/etc/hosts`:

```text
192.168.12.11 openstack-controller-a
```

Inventory:

```ini
[control]
production-db-node ansible_host=192.168.12.11
```

This also works technically.

Ansible identifies the machine as:

```text
production-db-node
```

But connects to:

```text
192.168.12.11
```

The remote Linux hostname is:

```text
openstack-controller-a
```

However, using misleading inventory names like this is a bad operational practice, particularly in Kolla-Ansible.

---

# Part 3: Visualise the entire relationship

This is the most important diagram to remember.



Imagine the following configuration:

**On your control node (cont1):**

Inventory:

```ini
[compute]
compute01 ansible_host=192.168.12.21
```

Ansible processes it:

```text
Inventory hostname
       |
       v
   compute01
       |
       v
ansible_host variable
       |
       v
 192.168.12.21
       |
       v
      SSH
       |
       v
   Remote server
       |
       v
hostname command
       |
       v
      comp1
```

See the difference?

Ansible's inventory identity and the remote Linux hostname are two separate things.

### One more important detail

There are two different `/etc/hosts` files involved in a typical setup:

- `/etc/hosts` on cont1: used when cont1 resolves names for its outgoing connections.
- `/etc/hosts` on comp1: used when comp1 resolves names for its own connections.

They are independent files.

If you have a hostname mapping on cont1, it does not automatically exist on comp1.

---

# Part 4: Why this matters so much in Kolla-Ansible

Let's connect this to your actual work.

Suppose your inventory contains:

```ini
[control]
cont1
cont2
cont3

[compute]
comp1
comp2
comp3
```

Kolla-Ansible uses these inventory groups to determine where to execute particular tasks.

For example, conceptually:

```yaml
- name: Configure Nova Compute
  hosts: compute
  tasks:
    - name: Configure Nova
      ...
```

Ansible sees:

```text
[compute]
comp1
comp2
comp3
```

And executes the task on those three inventory hosts.

But suppose you rename the inventory aliases:

```ini
[compute]
server01 ansible_host=192.168.12.21
server02 ansible_host=192.168.12.22
server03 ansible_host=192.168.12.23
```

The machines may still be reachable.

However, Kolla-Ansible can use inventory hostnames in its variables and service configuration logic. Changing inventory aliases in an existing deployment can therefore have consequences beyond SSH connectivity.

**Never casually rename production inventory hosts just because Ansible allows different aliases.**

For an existing Kolla-Ansible cloud, maintain consistency between inventory, host identity and the deployment's existing configuration.

---

# Part 5: Is your inventory summary command safe?

Now let's address your concern about this command.

You are right to be cautious because cont1 is a production controller.

Here is the command again:

```bash
ansible-inventory -i /root/multinode --list | python3 -c '
import json, sys
data = json.load(sys.stdin)

for group, details in data.items():
    if group.startswith("_"):
        continue
    hosts = details.get("hosts", [])
    print(f"\n[{group}]")
    for host in hosts[:10]:
        print(f"  {host}")
    if len(hosts) > 10:
        print(f"  ... and {len(hosts)-10} more")
'
```

Let's break it down.

## Step 1: `ansible-inventory`

```bash
ansible-inventory
```

This is an Ansible inspection utility.

It reads and processes inventory information.

It does not deploy OpenStack.

## Step 2: `-i /root/multinode`

```bash
-i /root/multinode
```

This tells Ansible:

"Use `/root/multinode` as my inventory source."

It doesn't modify the inventory.

## Step 3: `--list`

```bash
--list
```

This asks Ansible to display the inventory in JSON format.

For example, the underlying output might look like:

```json
{
    "control": {
        "hosts": [
            "cont1",
            "cont2",
            "cont3"
        ]
    },
    "compute": {
        "hosts": [
            "comp1",
            "comp2"
        ]
    }
}
```

This is only an illustration of the output structure.

## Step 4: The pipe symbol `|`

```bash
|
```

This is a Linux shell feature called a pipe.

It takes the output from the command on the left and passes it as input to the command on the right.

For example:

```bash
cat /etc/hosts | grep cont1
```

Here:

- `cat` reads the file.
- `grep` receives its output.
- `grep` displays matching lines.

In our case:

```bash
ansible-inventory --list | python3
```

Ansible generates JSON, and Python processes that JSON.

## Step 5: Python processes the JSON

```python
import json, sys
data = json.load(sys.stdin)
```

Let's understand:

- `json` is a Python library for processing JSON.
- `sys.stdin` reads incoming data from the pipe.
- `json.load()` converts the JSON text into Python data structures.

Now:

```python
for group, details in data.items():
```

This loops through inventory groups.

For example:

```text
control
compute
network
storage
```

Next:

```python
if group.startswith("_"):
    continue
```

This skips internal inventory entries whose names start with an underscore.

Then:

```python
hosts = details.get("hosts", [])
```

This retrieves the hosts directly listed in that group.

And:

```python
for host in hosts[:10]:
```

This prints a maximum of 10 hosts per group.

Finally:

```python
if len(hosts) > 10:
    print(f"... and {len(hosts)-10} more")
```

If there are 50 hosts, it prints 10 and tells you that 40 more exist.

**One limitation:** This script displays direct group membership. It doesn't recursively expand nested child groups, so it is a summary rather than a complete representation of every group's inherited membership.

## Is this safe on production?

Yes. For your current static inventory file, this is a read-only inspection operation.

Let's classify the commands:

| Command | Operation | Production risk |
|---|---|---|
| `hostname` | Reads hostname | Safe |
| `hostnamectl` | Displays hostname | Safe |
| `cat /etc/hosts` | Reads file | Safe |
| `getent hosts cont2` | Resolves hostname | Safe |
| `ansible --version` | Displays version | Safe |
| `ansible-inventory --graph` | Reads inventory | Safe |
| `ansible-inventory --list` | Reads inventory | Safe |
| `ansible-inventory --host cont1` | Reads host variables | Safe |
| `ansible-playbook deploy.yml` | Executes automation | Requires review |

A small qualification: dynamic inventory sources can execute inventory plugins or scripts during parsing. But they still don't execute deployment tasks. Your `/root/multinode` inventory should be inspected to establish its source type.

---

# Part 6: Let's verify this on your actual production environment

I want you to execute the following commands.

They are inspection commands; none changes hostname, DNS, inventory or OpenStack configuration.

**On cont1:**

### 1. Check the Linux hostname

```bash
hostname
```

### 2. Check the hostname configuration

```bash
hostnamectl
```

### 3. Check the hosts file

```bash
cat /etc/hosts
```

### 4. Check how Linux resolves your controller names

```bash
getent hosts cont1 cont2 cont3
```

### 5. Check how Linux resolves your compute names

```bash
getent hosts comp1 comp2 comp3
```

### 6. Check the actual inventory entries

```bash
grep -nE '^\[|^[^#[:space:]][^=]*' /root/multinode | head -80
```

This last command displays the first 80 matching inventory lines, including group headers and host definitions. Review the output before sharing it, and redact any sensitive IPs or connection details if necessary.

---

## Your understanding test

Consider this configuration:

Linux hostname:

```text
nova-compute-01
```

`/etc/hosts`:

```text
192.168.12.50 nova-compute-01
```

Inventory:

```ini
[compute]
worker01 ansible_host=192.168.12.50
```

Answer these three questions:

1. What name will Ansible use to identify this machine?
2. Which IP address will Ansible use to establish its SSH connection?
3. If you execute `hostname` on the remote machine, what will it return?

Once you answer, we'll move to the next important concept: **how Ansible connects to managed nodes using SSH, how it executes modules remotely, and how `become: true` gives it root privileges.**

That will help you understand exactly what happens when Kolla-Ansible starts executing tasks on your controllers and compute nodes.
Perfect! All three answers are correct. You've understood the relationship between inventory identity, connection address and Linux hostname.

Let's lock this into your understanding:

| Question | Your answer | Correct |
|---|---|---|
| Ansible inventory identity | `worker01` | ✅ |
| SSH destination | `192.168.12.50` | ✅ |
| Remote Linux hostname | `nova-compute-01` | ✅ |

One important takeaway:

**Ansible uses `worker01` as its internal inventory identity, but it connects to `192.168.12.50`, where the operating system identifies itself as `nova-compute-01`.**

Now let's move to the next fundamental concept.

# Lesson 3: How Ansible connects to managed nodes using SSH

This is where we start understanding what actually happens when you execute Kolla-Ansible deployment commands.

## 1. First, understand SSH in Ansible

You already know how to connect manually to a compute node:

```bash
ssh root@192.168.12.50
```

You enter the remote server.

Now imagine you have 100 compute nodes.

Would you manually SSH into every server?

No. Ansible automates this process.

For example:

```ini
[compute]
worker01 ansible_host=192.168.12.50
worker02 ansible_host=192.168.12.51
worker03 ansible_host=192.168.12.52
```

You execute an Ansible command from cont1.

Ansible establishes SSH connections to the managed nodes.

Conceptually:

```text
                 CONT1
             Ansible Control
                   |
          Ansible SSH Plugin
                   |
        -----------------------
        |          |          |
        v          v          v
      SSH        SSH        SSH
        |          |          |
        v          v          v
     worker01  worker02   worker03
     .50       .51        .52
```

This is how Ansible communicates with Linux managed nodes.

Ansible generally doesn't require an Ansible agent on those machines.

---

## 2. What happens after SSH connection?

This is where things become interesting.

Suppose you have this playbook:

```yaml
- name: Check disk space
  hosts: compute

  tasks:
    - name: Execute disk usage command
      ansible.builtin.command: df -h
```

What happens internally?

### Step 1: Ansible reads the playbook

It identifies:

```yaml
hosts: compute
```

It checks the inventory and identifies all machines belonging to the `compute` group.

### Step 2: Ansible establishes SSH connections

It connects to the managed nodes.

### Step 3: Ansible prepares the module

Remember this:

```yaml
ansible.builtin.command:
```

Ansible needs to execute the implementation of this module on the managed machine.

For typical Linux modules, Ansible prepares a Python-based module payload and transfers it to a temporary location on the managed node.

For example, conceptually:

```text
/tmp/.ansible/tmp/ansible-tmp-xxxxx/
```

The exact execution mechanism can vary depending on the module and settings such as pipelining.

### Step 4: The module executes remotely

The module executes:

```bash
df -h
```

on the managed node.

### Step 5: Results return to the control node

The module returns structured results, generally JSON, to Ansible.

Ansible processes the result and displays something like:

```text
TASK [Execute disk usage command]

ok: [worker01]
ok: [worker02]
ok: [worker03]
```

### Step 6: Temporary files are cleaned up

Ansible normally cleans up temporary module files after execution.

That's the basic lifecycle of a typical Ansible task.

---

# 3. What is `become: true`?

This is particularly important in Kolla-Ansible.

Imagine you SSH into a compute node using a normal user:

```bash
ssh ubuntu@192.168.12.50
```

Now execute:

```bash
apt install docker.io
```

You will probably receive a permission error.

Why?

Because installing packages requires root privileges.

Normally, you would execute:

```bash
sudo apt install docker.io
```

Ansible handles this through privilege escalation.

Example:

```yaml
- name: Install Docker
  hosts: compute

  become: true

  tasks:
    - name: Install Docker package
      ansible.builtin.apt:
        name: docker.io
        state: present
```

Here:

```yaml
become: true
```

tells Ansible to execute tasks with elevated privileges.

On Linux, the default become mechanism is generally `sudo`.

The execution looks like this:

```text
             CONT1
               |
               | SSH
               |
               v
          COMPUTE NODE
               |
               v
          SSH USER
          (ubuntu)
               |
               v
          sudo / become
               |
               v
             ROOT
               |
               v
       Execute privileged task
```

One important distinction:

- `remote_user` determines which user Ansible initially connects as.
- `become` determines whether Ansible escalates privileges.
- `become_user` determines which user it escalates to (root by default).

These are three different concepts.

---

# 4. Connect this to your Kolla-Ansible environment

You will frequently encounter tasks like:

```yaml
- name: Create configuration directory
  become: true
  ansible.builtin.file:
    path: /etc/kolla/nova-compute
    state: directory
```

Why is `become: true` needed?

Because `/etc/kolla/` is a system configuration directory and typically requires root privileges.

Similarly, Kolla-Ansible needs privileged access to perform operations such as:

- Managing Docker containers.
- Creating configuration directories.
- Deploying service configuration files.
- Managing system services.
- Configuring networking.

This is why understanding SSH and privilege escalation is essential.

---

# 5. Your next practical exercise

Before executing anything against production, let's inspect how your inventory defines SSH connectivity.

Run:

```bash
grep -nE 'ansible_user|ansible_host|ansible_port|ansible_ssh|ansible_become|ansible_connection' /root/multinode
```

This only reads the inventory file.

Also execute:

```bash
grep -nE 'remote_user|become|private_key|pipelining|timeout' /etc/ansible/ansible.cfg
```

This only reads Ansible configuration.

If the commands return nothing, that's fine. Ansible may be using defaults or variables defined elsewhere.

**Don't execute an Ansible playbook or deployment command for this exercise.**

We will first understand where your SSH user, connection details and privilege escalation settings come from.

### What we will learn after this

1. Ansible Facts — how Ansible discovers CPU, RAM, IP addresses, OS and other machine information.
2. Variables — how Kolla-Ansible decides which configuration values to use.
3. Jinja2 — how configuration templates become actual OpenStack configuration files.
4. Roles and handlers — how Kolla-Ansible organizes and executes service deployment.

The ultimate goal is to understand the complete journey from an Ansible task to an actual Docker container running Nova, Keystone or Neutron.
(osp25.1) root@cont1:~# grep -nE 'ansible_user|ansible_host|ansible_port|ansible_ssh|ansible_become|ansible_connection' /root/multinode
10:#control[01:03]     ansible_user=kolla
98:localhost       ansible_connection=local
(osp25.1) root@cont1:~# grep -nE 'remote_user|become|private_key|pipelining|timeout' /etc/ansible/ansible.cfg
8:pipelining = True
(osp25.1) root@cont1:~# 
i couldnt understand is ansible uses the user named ansible to ssh into manged node moreover on the manged there is no ansible user
Good question. This is an important distinction, and your confusion is completely understandable.

**No, Ansible does not automatically use a Linux user named `ansible` to connect to managed nodes.**

Ansible needs a username for SSH, but that username can be different depending on your configuration.

## 1. Which user does Ansible use?

Ansible follows this general order to determine the SSH user:

1. `ansible_user` specified for a host in the inventory.
2. `remote_user` specified in the playbook or configuration.
3. If neither is specified, it generally uses the user running the Ansible command.

For example, if you execute Ansible as:

```bash
root@cont1:~#
```

and no SSH username is configured, Ansible generally attempts to connect using `root`.

But your inventory contains:

```ini
#control[01:03] ansible_user=kolla
```

Notice the `#` at the beginning.

**That line is commented out. It is not active configuration.**

Therefore, it does not tell Ansible to use `kolla`.

## 2. What about your `/root/multinode` inventory?

Your grep output shows:

```ini
localhost ansible_connection=local
```

This means Ansible has explicitly been told to use a local connection for `localhost`.

It does not use SSH for that inventory entry.

Your grep output does not show an active `ansible_user` or `ansible_host` setting.

## 3. What about `pipelining = True`?

You found:

```ini
pipelining = True
```

This is unrelated to the SSH username.

Pipelining is an optimization that can reduce the number of SSH operations by sending module execution data through the SSH connection rather than transferring it through a temporary file in the usual way.

It does not create an `ansible` user or determine which user Ansible logs in as.

## 4. Let's verify which SSH user Kolla-Ansible actually uses

Before assuming anything, let's inspect the effective configuration.

Run this read-only command:

```bash
ansible-config dump | grep -E 'DEFAULT_REMOTE_USER|DEFAULT_BECOME|DEFAULT_BECOME_USER|DEFAULT_PRIVATE_KEY_FILE|HOST_KEY_CHECKING|PERSISTENT'
```

Also run:

```bash
grep -nE '^[[:space:]]*(ansible_user|ansible_ssh_user|ansible_host|ansible_become|ansible_become_user)' /root/multinode
```

These commands only inspect configuration; they do not connect to managed nodes or change anything.

**One important thing to remember:**

- `root` on cont1 = the user running Ansible.
- `ansible_user` = the SSH login username Ansible uses.
- `become_user` = the account Ansible switches to after connecting, usually root.

These can all be different.

Let's establish the actual SSH user in your environment before moving forward.
(osp25.1) root@cont1:~# ansible-config dump | grep -E 'DEFAULT_REMOTE_USER|DEFAULT_BECOME|DEFAULT_BECOME_USER|DEFAULT_PRIVATE_KEY_FILE|HOST_KEY_CHECKING|PERSISTENT'
DEFAULT_BECOME(default) = False
DEFAULT_BECOME_ASK_PASS(default) = False
DEFAULT_BECOME_EXE(default) = None
DEFAULT_BECOME_FLAGS(default) =
DEFAULT_BECOME_METHOD(default) = sudo
DEFAULT_BECOME_USER(default) = root
DEFAULT_PRIVATE_KEY_FILE(default) = None
DEFAULT_REMOTE_USER(default) = None
HOST_KEY_CHECKING(default) = True
PERSISTENT_COMMAND_TIMEOUT(default) = 30
PERSISTENT_CONNECT_RETRY_TIMEOUT(default) = 15
PERSISTENT_CONNECT_TIMEOUT(default) = 30
PERSISTENT_CONTROL_PATH_DIR(default) = /root/.ansible/pc
USE_PERSISTENT_CONNECTIONS(default) = False
(osp25.1) root@cont1:~# grep -nE '^[[:space:]]*(ansible_user|ansible_ssh_user|ansible_host|ansible_become|ansible_become_user)' /root/multinode
(osp25.1) root@cont1:~#
Excellent. Now we have a clearer picture of your Ansible configuration.

Let's understand what your output tells us.

## 1. Your effective Ansible configuration

You got:

```ini
DEFAULT_REMOTE_USER(default) = None
DEFAULT_BECOME(default) = False
DEFAULT_BECOME_METHOD(default) = sudo
DEFAULT_BECOME_USER(default) = root
DEFAULT_PRIVATE_KEY_FILE(default) = None
```

Here's what each means:

| Setting | Your value | Meaning |
|---|---|---|
| `DEFAULT_REMOTE_USER` | None | No default SSH username configured |
| `DEFAULT_BECOME` | False | Privilege escalation is disabled by default |
| `DEFAULT_BECOME_METHOD` | sudo | If enabled, sudo is the escalation method |
| `DEFAULT_BECOME_USER` | root | If escalation is enabled, target user is root |
| `DEFAULT_PRIVATE_KEY_FILE` | None | No default SSH private key configured |

The `(default)` label means Ansible is using its built-in default rather than an explicitly configured value.

## 2. So which user does Ansible use?

You execute Ansible from:

```bash
(osp25.1) root@cont1:~#
```

Your configuration does not specify an SSH user, and your inventory does not specify one either.

Therefore, **if you run an Ansible command without overriding the SSH user, Ansible will generally try to connect as root.**

For example:

```bash
ansible compute -i /root/multinode -m command -a "hostname"
```

Conceptually, Ansible attempts something equivalent to:

```bash
ssh root@<managed-node>
```

This does not mean the managed node needs an `ansible` user.

It needs whichever account Ansible is configured to use, and that account must have working SSH access.

## 3. One important distinction: SSH user vs become user

Imagine this scenario:

- Control node: `cont1`
- Managed node: `comp1`
- SSH login user: `ubuntu`
- Become user: `root`

The process would look like this:

```text
cont1 (Ansible running as root)
          |
          | SSH login as ubuntu
          v
       comp1
          |
          | sudo
          v
         root
```

Ansible first connects as `ubuntu`, then uses sudo to become root if `become: true` is enabled.

In your current configuration, `become` is disabled by default. A playbook or task can still explicitly enable it.

## 4. One question to investigate

We have established the defaults, but we haven't yet established which SSH user Kolla-Ansible actually uses when deploying your OpenStack environment.

Kolla-Ansible may specify connection settings in its own playbooks or inventory variables.

**Next, let's inspect the Kolla-Ansible configuration without changing anything:**

```bash
grep -nE 'ansible_user|ansible_ssh_user|ansible_become|remote_user|become:' \
/root/kolla-ansible/ansible/*.yml
```

This is a read-only search. It may not find settings defined indirectly through roles or variables, but it is a useful starting point.

The key lesson: **Ansible is an automation engine, not a Linux user.** There is no requirement to create a Linux account named `ansible` on every managed node.
(osp25.1) root@cont1:~# grep -nE 'ansible_user|ansible_ssh_user|ansible_become|remote_user|become:' \
/root/kolla-ansible/ansible/*.yml
/root/kolla-ansible/ansible/migrate-valkey.yml:21:      become: true
/root/kolla-ansible/ansible/migrate-valkey.yml:55:          become: true
/root/kolla-ansible/ansible/migrate-valkey.yml:68:          become: true
/root/kolla-ansible/ansible/migrate-valkey.yml:78:          become: true
/root/kolla-ansible/ansible/migrate-valkey.yml:86:          become: true
/root/kolla-ansible/ansible/migrate-valkey.yml:93:          become: true
/root/kolla-ansible/ansible/migrate-valkey.yml:104:          become: true
/root/kolla-ansible/ansible/migrate-valkey.yml:117:          become: true
/root/kolla-ansible/ansible/migrate-valkey.yml:124:          become: true
/root/kolla-ansible/ansible/migrate-valkey.yml:131:          become: true
/root/kolla-ansible/ansible/post-deploy.yml:19:      become: "{{ needs_root }}"
/root/kolla-ansible/ansible/post-deploy.yml:31:      become: "{{ needs_root }}"
/root/kolla-ansible/ansible/post-deploy.yml:40:      become: "{{ needs_root }}"
/root/kolla-ansible/ansible/post-deploy.yml:49:      become: "{{ needs_root }}"
/root/kolla-ansible/ansible/post-deploy.yml:58:      become: "{{ needs_root }}"
/root/kolla-ansible/ansible/post-deploy.yml:70:        octavia_openrc_become: "{{ needs_root }}"
(osp25.1) root@cont1:~#

this part is getting messy and confusing
Fair enough. Let's stop here. We're going too deep into configuration files before the basic concept is clear.

Let's simplify everything.

### Remember just these 3 things

**1. Ansible user**

This is the Linux account Ansible uses to log in to another server through SSH.

Example: `root`, `ubuntu`, `kolla`.

There is no mandatory Linux user named `ansible`.

**2. Become**

After logging in, Ansible can switch to another Linux account using `sudo`.

Example:

```text
SSH login: ubuntu
       |
       | sudo
       v
Become user: root
```

**3. Your current environment**

From the outputs you shared:

- You run Ansible as `root` on cont1.
- No default SSH username is configured.
- No active SSH username is specified in `/root/multinode`.
- Privilege escalation is disabled by default.
- When enabled, the default become user is `root`.

We haven't yet established the exact SSH user used during a Kolla deployment. That's okay. We don't need to investigate it right now.

### Let's make sure you understand the concept

Imagine:

- Control node: `cont1`
- Managed node: `comp1`
- Linux user on comp1: `ubuntu`
- Ansible needs root privileges to perform an operation.

What happens?

1. Ansible connects to comp1 using SSH as `ubuntu`.
2. Ansible uses sudo to become `root`.
3. Ansible performs the task.

**That's the entire concept for now.**

Don't run any more commands. Let's get comfortable with this before moving ahead.
Great. Let's move to the next concept: **Ansible Facts**.

This is one of the most important concepts because Kolla-Ansible uses facts to understand the servers before configuring OpenStack services.

# Lesson 4: Ansible Facts

### 1. First, understand the problem

Imagine you have 30 servers in your OpenStack environment.

Ansible needs to know things about each server:

- What operating system is installed?
- Which Linux distribution and version?
- How much RAM is available?
- How many CPUs?
- What is the hostname?
- What IP addresses and network interfaces exist?
- Which Python interpreter is available?

You could manually write all this information into an inventory.

But imagine maintaining that information for 30, 50 or 100 servers!

Ansible solves this using **Facts**.

### 2. What exactly are Facts?

Facts are pieces of information Ansible automatically collects from managed nodes.

For example, imagine Ansible connects to `comp1` and discovers:

```yaml
ansible_hostname: comp1
ansible_distribution: Ubuntu
ansible_distribution_version: "24.04"
ansible_os_family: Debian
ansible_processor_vcpus: 64
ansible_memtotal_mb: 262144
```

These are examples of Ansible facts.

Think of it this way:

**Inventory tells Ansible which servers exist. Facts tell Ansible what those servers look like.**

### 3. How does Ansible collect Facts?

When Ansible executes a playbook, it normally performs a task called:

```yaml
gather_facts: true
```

This invokes the `ansible.builtin.setup` module.

The process looks like this:

```text
             cont1
        (Ansible Control Node)
                 |
                 | SSH
                 v
               comp1
                 |
                 | Collect system information
                 v
          Ansible setup module
                 |
                 v
          Facts returned to cont1
                 |
                 v
          Available to playbook
```

Ansible can then use these facts to make decisions.

### 4. Why are Facts useful in Kolla-Ansible?

Imagine Kolla-Ansible needs to configure a service differently depending on the operating system.

Conceptually, it could use:

```yaml
- name: Configure Ubuntu-specific settings
  ansible.builtin.debug:
    msg: "This server runs Ubuntu"
  when: ansible_distribution == "Ubuntu"
```

Here:

- `ansible_distribution` is a fact.
- `when` is a conditional.
- The task executes only when the condition is true.

This is how automation can adapt to different servers without requiring separate playbooks for every machine.

### 5. Facts vs Inventory Variables

This distinction is important:

| Facts | Inventory variables |
|---|---|
| Usually discovered automatically | Usually defined by an administrator |
| Describe the managed server | Define configuration for the server |
| Example: Ubuntu 24.04 | Example: `ansible_user=root` |
| Example: 64 CPUs | Example: `network_interface=bond0` |

### 6. Let's check your understanding

Suppose your inventory contains:

```ini
[compute]
comp1
comp2
```

Ansible connects to `comp1` and discovers:

```yaml
ansible_distribution: Ubuntu
ansible_processor_vcpus: 64
```

Tell me:

1. Is `comp1` an inventory entry or a fact?
2. Is `ansible_distribution` an inventory variable or a fact?
3. If Kolla-Ansible needs to check whether a server runs Ubuntu, which fact could it use?

Once this is cleLet's move ahead. Now that you understand Inventory and Facts, the next important concept is **Ansible Variables**.

This is especially important for Kolla-Ansible because almost everything you configure in `globals.yml` is driven by variables.

# Lesson 5: Ansible Variables

## 1. What is a variable?

A variable is simply a named value that Ansible can use while executing automation.

For example:

```yaml
service_name: nova
service_port: 8774
container_engine: docker
```

Here:

| Variable | Value |
|---|---|
| `service_name` | nova |
| `service_port` | 8774 |
| `container_engine` | docker |

Think of a variable as a box containing information.

Instead of repeatedly writing `nova`, you can refer to the variable `service_name`.

## 2. How does Ansible use variables?

Consider this playbook:

```yaml
- name: Display OpenStack service
  hosts: localhost
  gather_facts: false

  vars:
    service_name: nova

  tasks:
    - name: Print service name
      ansible.builtin.debug:
        msg: "The service is {{ service_name }}"
```

Output:

```text
TASK [Print service name]
ok: [localhost] =>
  msg: The service is nova
```

Notice this:

```yaml
{{ service_name }}
```

This is called **Jinja2 variable syntax**.

It tells Ansible to replace the expression with the variable's actual value.

For example:

```yaml
service_name: nova
```

becomes:

```text
The service is nova
```

## 3. Where can variables be defined?

Ansible variables can come from several places.

Some important sources are:

| Location | Purpose |
|---|---|
| Inventory | Host and group-specific configuration |
| Playbook | Variables defined directly inside a play |
| `group_vars` | Variables shared by a group of servers |
| `host_vars` | Variables specific to an individual server |
| Role defaults | Default values provided by a role |
| Role vars | Variables defined inside a role |
| Extra variables | Values passed through the command line |

Don't worry about memorising all these right now. We'll understand them individually later.

## 4. Let's connect this to Kolla-Ansible

Open your Kolla configuration:

```text
/etc/kolla/globals.yml
```

You may have configurations similar to:

```yaml
kolla_base_distro: ubuntu
kolla_install_type: source
enable_haproxy: "yes"
enable_octavia: "yes"
neutron_plugin_agent: openvswitch
```

These are variables.

What does Kolla-Ansible do with them?

Imagine you have:

```yaml
enable_octavia: "yes"
```

Kolla-Ansible uses this configuration to determine whether Octavia-related automation should be included.

Similarly:

```yaml
neutron_plugin_agent: openvswitch
```

helps determine which Neutron agent configuration and deployment logic should be used.

**Important:** A variable doesn't perform an operation by itself. It provides information that Ansible tasks, conditions and templates can use.

## 5. What is Jinja2?

You just saw:

```yaml
{{ service_name }}
```

This is Jinja2 syntax.

Jinja2 is a templating engine used by Ansible to dynamically generate configuration files.

For example, imagine a template:

```ini
[DEFAULT]
transport_url = {{ transport_url }}
```

And the variable:

```yaml
transport_url: rabbit://user:password@rabbitmq:5672/
```

Ansible can render the template into:

```ini
[DEFAULT]
transport_url = rabbit://user:password@rabbitmq:5672/
```

This is extremely important in Kolla-Ansible.

Kolla uses templates to generate configuration files for OpenStack services, such as:

- `nova.conf`
- `neutron.conf`
- `keystone.conf`
- `octavia.conf`

We'll study templates properly in a separate lesson.

---

## 6. Test your understanding

Consider:

```yaml
vars:
  database_name: keystone

tasks:
  - name: Display database
    ansible.builtin.debug:
      msg: "{{ database_name }}"
```

Answer these three questions:

1. What is the variable name?
2. What is its value?
3. What will Ansible print?

---

### What comes after Variables?

Our next concepts will be:

1. **Jinja2 Templates** – How Kolla generates OpenStack configuration files.
2. **Conditions and Loops** – How Ansible decides what to execute and repeats tasks.
3. **Handlers** – How Ansible triggers service restarts when configuration changes.
4. **Roles** – How large automation projects organise thousands of tasks.
5. **Playbooks and Task Execution** – How Kolla-Ansible orchestrates everything.
   

Eventually, we'll trace an actual Kolla-Ansible deployment from its entry point to the creation and configuration of an OpenStack container.ar, we'll look at **Variables** and understand how Ansible combines inventory variables, facts and playbook variables.
Exactly right! All three answers are correct. 👍

```text
Variable name  = database_name
Variable value = keystone
Output         = keystone
```

Now let's move to the next concept, which is particularly important for understanding Kolla-Ansible.

# Lesson 6: Jinja2 Templates

You already know that variables store values. But how does Kolla-Ansible use those values to generate actual OpenStack configuration files?

That's where **Jinja2 templates** come in.

## 1. Understand the problem

Imagine you have three OpenStack controllers:

- cont1
- cont2
- cont3

All three need a `nova.conf` configuration file.

Some configuration values might be identical, while others might depend on the individual controller.

Instead of manually creating three separate configuration files, Kolla-Ansible uses templates.

A template is a file containing:
- Normal configuration text.
- Variables.
- Conditions.
- Sometimes loops.

## 2. A simple example

Imagine this template:

**File: `nova.conf.j2`**

```ini
[DEFAULT]
my_ip = {{ api_interface_address }}
transport_url = {{ transport_url }}
```

And these variables:

```yaml
api_interface_address: 10.10.13.11
transport_url: rabbit://user:password@rabbitmq:5672/
```

Ansible processes the template and generates:

**Generated file: `nova.conf`**

```ini
[DEFAULT]
my_ip = 10.10.13.11
transport_url = rabbit://user:password@rabbitmq:5672/
```

Notice the difference:

| Template | Generated configuration |
|---|---|
| `nova.conf.j2` | `nova.conf` |
| Contains Jinja2 expressions | Contains actual values |
| Used as an input | Used by the OpenStack service |

The `.j2` extension is a common naming convention for Jinja2 templates.

## 3. How does Ansible generate the file?

Ansible has a built-in module:

```yaml
ansible.builtin.template
```

Example:

```yaml
- name: Generate Nova configuration
  ansible.builtin.template:
    src: nova.conf.j2
    dest: /etc/nova/nova.conf
```

Meaning:

- `src`: Template file Ansible reads.
- `dest`: Location where the generated configuration is placed.

Ansible renders the template using the available variables and writes the resulting file to the destination.

## 4. How Kolla-Ansible uses this

Think about your OpenStack environment.

You have configuration files such as:

```text
nova.conf
neutron.conf
keystone.conf
octavia.conf
```

Kolla-Ansible maintains templates for these services and uses Ansible to render and distribute their configurations.

A simplified workflow:

```text
/etc/kolla/globals.yml
          |
          v
    Ansible variables
          |
          v
    Jinja2 template
       nova.conf.j2
          |
          v
    Ansible template module
          |
          v
    Generated nova.conf
          |
          v
    Nova container uses configuration
```

This is a simplified illustration; Kolla has additional layers for service-specific configuration, host placement and container configuration.

## 5. One more important Jinja2 feature: Conditions

Templates can also contain conditions.

For example:

```jinja2
{% if enable_octavia | bool %}
[octavia]
enabled = true
{% endif %}
```

If `enable_octavia` is true, the section is generated.

If it is false, the section is omitted.

There are two Jinja2 syntaxes worth remembering:

| Syntax | Purpose |
|---|---|
| `{{ variable }}` | Insert a value |
| `{% ... %}` | Execute template logic, such as conditions and loops |

---

### Quick knowledge check

Suppose you have:

```yaml
database_port: 3306
```

And this template:

```ini
[database]
port = {{ database_port }}
```

**Question 1:** What will the generated configuration contain?

**Question 2:** Which Ansible module is responsible for rendering a Jinja2 template into a file?

After this, we'll learn **Conditions and Loops**, which explain how Kolla-Ansible decides which tasks to execute and how it handles multiple servers or services.
Perfect! Both answers are correct. ✅

1. Generated configuration:
   ```ini
   [database]
   port = 3306
   ```

2. Ansible module: `ansible.builtin.template`

You're following the concepts well. Let's move forward.

# Lesson 7: Conditions and Loops

These two concepts are used extensively in automation projects like Kolla-Ansible.

## Part 1: Conditions (`when`)

### 1. What is a condition?

A condition tells Ansible:

**Execute this task only when a particular condition is true.**

Imagine your OpenStack environment has Ubuntu servers, and you want to execute a task only on Ubuntu.

Example:

```yaml
- name: Install Ubuntu package
  ansible.builtin.debug:
    msg: "This is an Ubuntu server"
  when: ansible_distribution == "Ubuntu"
```

Let's understand it:

| Component | Meaning |
|---|---|
| `name` | Task description |
| `debug` | Module being executed |
| `msg` | Message to display |
| `when` | Condition that must be true |
| `ansible_distribution` | Ansible fact |

If the server runs Ubuntu, the task executes.

If the server runs Rocky Linux, the task is skipped.

### 2. How does this help Kolla-Ansible?

Imagine Kolla-Ansible has:

```yaml
when: enable_octavia | bool
```

This means the task executes only when Octavia is enabled.

In your environment, you have:

```yaml
enable_octavia: "yes"
```

So the condition evaluates to true.

The `| bool` converts values such as `"yes"`, `"no"`, `"true"` and `"false"` into Boolean values.

---

## Part 2: Loops (`loop`)

### 1. What is a loop?

A loop tells Ansible to execute the same task repeatedly for multiple items.

Imagine you want to display three OpenStack services.

Without a loop:

```yaml
- name: Display Nova
  ansible.builtin.debug:
    msg: "Nova"

- name: Display Neutron
  ansible.builtin.debug:
    msg: "Neutron"

- name: Display Keystone
  ansible.builtin.debug:
    msg: "Keystone"
```

This requires three separate tasks.

With a loop:

```yaml
- name: Display OpenStack services
  ansible.builtin.debug:
    msg: "{{ item }}"
  loop:
    - nova
    - neutron
    - keystone
```

Here, `item` represents the current value in the loop.

Execution:

```text
First iteration  → item = nova
Second iteration → item = neutron
Third iteration  → item = keystone
```

One task executes three times.

### 2. How does this help Kolla-Ansible?

Imagine Kolla-Ansible needs to manage several containers:

```yaml
loop:
  - nova_api
  - nova_scheduler
  - nova_conductor
```

It can use one task to perform an operation on all three containers.

This avoids writing separate tasks for every service.

---

## Part 3: Conditions and Loops together

You can combine both.

```yaml
- name: Display enabled services
  ansible.builtin.debug:
    msg: "Managing {{ item }}"
  loop:
    - nova
    - neutron
    - octavia
  when: enable_octavia | bool
```

For this simplified example, if `enable_octavia` is true, the task executes for all three items.

**Important:** The condition applies to the whole task, not just the Octavia item.

---

## Quick knowledge check

Consider:

```yaml
- name: Check services
  ansible.builtin.debug:
    msg: "{{ item }}"
  loop:
    - nova
    - neutron
    - octavia
  when: enable_octavia | bool
```

And:

```yaml
enable_octavia: "yes"
```

Answer these:

1. How many times will the task execute?
2. What does `item` represent?
3. What happens if `enable_octavia` is `"no"`?

Once you understand this, we'll move to **Handlers**, which are especially important for understanding how Kolla-Ansible handles configuration changes and service restarts.

