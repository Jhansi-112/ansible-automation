<div align="center">

<img src="assets/diagrams/hero.svg" alt="Ansible build server automation" width="100%">

# Ansible Build Server Automation

**One command turns a blank Ubuntu server into a Java, Maven and Docker build server.**

![Ansible](https://img.shields.io/badge/Ansible-EE0000?style=for-the-badge&logo=ansible&logoColor=white) ![AWS](https://img.shields.io/badge/AWS_EC2-FF9900?style=for-the-badge&logo=amazonaws&logoColor=white) ![Ubuntu](https://img.shields.io/badge/Ubuntu_24.04-E95420?style=for-the-badge&logo=ubuntu&logoColor=white) ![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white) ![Java](https://img.shields.io/badge/OpenJDK_17-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white) ![Maven](https://img.shields.io/badge/Maven-C71A36?style=for-the-badge&logo=apachemaven&logoColor=white) ![Jira](https://img.shields.io/badge/Jira-0052CC?style=for-the-badge&logo=jira&logoColor=white) ![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)

</div>

## Highlights

| | |
|---|---|
| **Goal** | Turn a blank Ubuntu EC2 server into a Java 17, Maven and Docker build server with one command |
| **Result** | Server ready with one playbook. A second run shows `changed=0` (idempotent) |
| **Skills shown** | Ansible roles, Jinja2 templates, handlers, tags, variables, inventory, SSH key security |
| **Cloud and OS** | AWS EC2, Ubuntu 24.04, WSL 2 |
| **Team workflow** | Jira tickets, Git branches, short commits, pull requests |
| **Safe by design** | Own ed25519 key, `.gitignore` for secrets, no passwords or keys in the repo |
| **Proof** | 40 screenshots with commands highlighted, plus every error and its fix |

**Run it:** `ansible-playbook build_server.yml` (see [Run it yourself](#run-it-yourself-in-5-minutes))

## Contents

1. [Project overview](#project-overview)
2. [Tools used](#tools-used)
3. [Architecture](#architecture)
4. [Project flow](#project-flow)
5. [Ansible theory in simple words](#ansible-theory-in-simple-words)
6. [Jira: how I managed the work](#jira-how-i-managed-the-work)
7. [Step-by-step guide](#step-by-step-guide)
8. [Final project structure](#final-project-structure)
9. [Run it yourself in 5 minutes](#run-it-yourself-in-5-minutes)

## Project overview

### The problem

A new server is empty. To use it as a build server, someone must log in and install Java, Maven and Docker by hand, then set them up. Doing this by hand is slow. It is easy to forget a step, and two servers never end up exactly the same.

### The idea: configuration management

With **configuration management**, you write down how the server should look, in files. A tool reads the files and makes the server match. The files live in Git, so every change is saved, reviewed and can be repeated.

### The solution: Ansible

**Ansible** is a free automation tool. It runs on one machine (the control node), logs in to other servers over **SSH**, and changes only what is not already correct. Nothing needs to be installed on the server first.

### What this project builds

- One playbook, `build_server.yml`, that turns a blank **Ubuntu 24.04 EC2** server into a **build server**.
- Three roles: **Java 17**, **Maven** and **Docker**. Docker uses a template and a handler.
- A safe setup: own SSH key, and `.gitignore` blocks keys and secrets.
- A real team workflow: every step is a **Jira ticket**, a **Git branch**, a short **commit** and a **pull request**.

### Result

One command sets up the whole server. Run it again and nothing changes (`changed=0`). That is **idempotency**.

### What you will learn

SSH keys, Ansible inventory and config, roles, templates, handlers, tags, idempotency, and a clean Git + Jira workflow.

## Tools used

<div align="center"><img src="assets/diagrams/tools.svg" alt="Tools" width="100%"></div>

| Area | Tools |
|---|---|
| Automation | Ansible, Jinja2 templates, YAML |
| Cloud and OS | AWS EC2, Ubuntu 24.04, WSL 2 (Ubuntu) |
| Installed by Ansible | OpenJDK 17, Maven, Docker |
| Access | SSH, ed25519 key pair |
| Code and tracking | Git, GitHub, Jira, VS Code |

**GitHub topics:** `ansible` `aws-ec2` `ubuntu` `wsl` `git` `github` `jira` `vscode` `java` `openjdk-17` `maven` `docker` `jinja2` `yaml` `ssh` `devops` `configuration-management` `infrastructure-automation` `idempotency` `ansible-roles`

## Architecture

<div align="center"><img src="assets/diagrams/architecture.svg" alt="Architecture" width="100%"></div>

My laptop is the **control node**. It sends Ansible instructions over **SSH** to the **managed node** (an EC2 server). The code lives in GitHub, and the work is tracked in Jira.

## Project flow

<div align="center"><img src="assets/diagrams/workflow.svg" alt="Workflow" width="100%"></div>

The real-world flow I followed for every ticket:

1. Plan the work in Jira (ticket)
2. Make a branch named with the ticket
3. Write the code (roles, templates)
4. Check: syntax-check, then run
5. Run again to prove idempotency
6. git status, commit, push
7. Pull request, merge, Jira Done

## Ansible theory in simple words

| Idea | Meaning |
|---|---|
| **Control node and managed node** | Ansible runs on one machine (the **control node**, my WSL Ubuntu) and configures other machines (the **managed nodes**, my EC2 server). |
| **Agentless** | Nothing is installed on the server. Ansible logs in over SSH, runs small Python modules, and removes them. |
| **Inventory** | A list of servers, grouped by name. Mine is `[build_servers]`. |
| **Playbook and roles** | A playbook says *which servers* and *which roles*. A role holds the tasks, variables and templates for one job (Java, Maven, Docker). |
| **Idempotency** | Run it 1 time or 100 times, the result is the same. The second run shows `changed=0`. |
| **Templates (Jinja2)** | Files with variables, like `{{ java_home }}`. Ansible fills them in and copies them to the server. |
| **Handlers** | Tasks that run only when another task changed something, for example restart Docker only when `daemon.json` changed. |
| **Tags** | Labels so I can run a part only: `--tags docker`. |
| **Variable priority** | Command line `-e` beats role vars, which beat `defaults`. I keep values in `defaults` so they are easy to override. |
| **Safe checks** | `--syntax-check` finds typing mistakes. `--check --diff` shows what would change without changing it. |

## Jira: how I managed the work

I made one **Epic** and one **Task** for each step. I assigned every ticket to myself, moved it **To Do → In Progress → Done**, and wrote a progress comment and a review comment on it.

<div align="center"><img src="assets/diagrams/jira-board.svg" alt="Jira board diagram" width="100%"><br><img src="assets/diagrams/jira-flow.svg" alt="Jira to GitHub flow" width="100%"></div>

| Ticket | Type | Work |
|---|---|---|
| **ANS-1** | Epic | Ansible Build Server Automation |
| **ANS-2** | Step 1 | Controller and first push |
| **ANS-3** | Step 2 | AWS EC2 server |
| **ANS-4** | Step 3 | SSH with the .pem key |
| **ANS-5** | Step 4 | Own ed25519 SSH key |
| **ANS-6** | Step 5 | ansible.cfg, inventory.ini, .gitignore |
| **ANS-7** | Step 6 | Ping test |
| **ANS-8** | Step 7 | Java and Maven roles |
| **ANS-9** | Step 8 | Docker role |
| **ANS-10** | Step 9 | Test, README, PR merge |
| **ANS-11** | Clean-up | Remove extra files from repo |

**Rules I followed**

- Ticket number in the branch name: `ANS-6-config-files`
- Ticket number first in the commit message: `ANS-6 Add Ansible config files`
- Short messages. One idea per commit.
- Run `git status` before every commit.
- Merge by pull request, then move the ticket to Done.

*The board picture above is a diagram of my workflow.*

## Step-by-step guide

| # | Step | Jira |
|---|---|---|
| 1 | [Controller and first push](#step-1-controller-and-first-push) | ANS-2 |
| 2 | [AWS EC2 server](#step-2-aws-ec2-server) | ANS-3 |
| 3 | [SSH with the .pem key](#step-3-ssh-with-the-pem-key) | ANS-4 |
| 4 | [My own SSH key](#step-4-my-own-ssh-key) | ANS-5 |
| 5 | [Config files: ansible.cfg, inventory.ini, .gitignore](#step-5-config-files-ansible-cfg-inventory-ini-gitignore) | ANS-6 |
| 6 | [Ping test](#step-6-ping-test) | ANS-7 |
| 7 | [Java and Maven roles](#step-7-java-and-maven-roles) | ANS-8 |
| 8 | [Docker role and handler](#step-8-docker-role-and-handler) | ANS-9 |
| 9 | [Test, README and merge](#step-9-test-readme-and-merge) | ANS-10 |
| 10 | [Clean-up](#step-10-clean-up) | ANS-11 |

---

### Step 1: Controller and first push

<div align="center"><img src="assets/diagrams/step-1.svg" alt="Step 1" width="100%"></div>

**Jira ticket:** ANS-2 &nbsp;·&nbsp; **Commit:** `ANS-2 Add first README`

**Why:** The control node is the machine where Ansible runs. I use Ubuntu on WSL (Windows Subsystem for Linux). I also connect Git to GitHub here, so every later step can be pushed.

**Check the tools**

```bash
ansible --version
git --version
python3 --version
```

> 💡 If a tool is missing, install it: `sudo apt update && sudo apt install -y ansible git`

**Tell Git who I am (use your own name and email)**

```bash
git config --global user.name "Your Name"
git config --global user.email "<your-email>"
git config --global init.defaultBranch main
```

**Clone my empty repo and open it in VS Code**

```bash
cd ~
git clone https://github.com/Jhansi-112/ansible-automation.git
cd ansible-automation
code .
```

**Add a first note, check, commit and push**

```bash
echo "# ansible-automation" > README.md
git status
git add README.md
git commit -m "ANS-2 Add first README"
git push -u origin main
```

GitHub asks for a username and a **personal access token** (not your password). Create it in GitHub → Settings → Developer settings. Never paste it in a file or in the repo.

**Screenshots** (the commands are highlighted)

<div align="center"><img src="assets/screenshots/s01-versions-and-git-config.webp" alt="Tool versions and Git setup" width="92%"><br><sub>Tool versions and Git setup</sub></div>

<div align="center"><img src="assets/screenshots/s01-clone-and-open-vscode.webp" alt="Clone the repo and open VS Code" width="92%"><br><sub>Clone the repo and open VS Code</sub></div>

<div align="center"><img src="assets/screenshots/s01-readme-note-and-status.webp" alt="First file and git status" width="92%"><br><sub>First file and git status</sub></div>

<div align="center"><img src="assets/screenshots/s01-first-push.webp" alt="First push to GitHub" width="92%"><br><sub>First push to GitHub</sub></div>

**Errors and fixes**

| Problem | Fix |
|---|---|
| sudo asked for a password and I typed it wrong | In WSL the password is hidden while you type. Type it slowly and press Enter. After 3 wrong tries, run the command again. |
| Push asked for a password and failed | GitHub no longer accepts account passwords. Use a personal access token as the password. |

---

### Step 2: AWS EC2 server

<div align="center"><img src="assets/diagrams/step-2.svg" alt="Step 2" width="100%"></div>

**Jira ticket:** ANS-3 &nbsp;·&nbsp; **Commit:** `No code change (console work only)`

**Why:** Ansible needs a machine to configure. This is the managed node: a small Ubuntu server on AWS EC2 (free tier). Ansible will connect to it over SSH.

| Setting | Value |
|---|---|
| Name | build-server |
| Image (AMI) | Ubuntu Server 24.04 LTS |
| Instance type | t3.micro (free tier) |
| Key pair | New key pair, type RSA, format .pem, name `ansible-key` |
| Network | Allow SSH (port 22) from **My IP** only |
| Storage | 8 GB |

Click **Launch instance**. Wait until the status shows **Running** and **3/3 checks passed**. Copy the **Public IPv4 address**. It is used in later commands as `<SERVER_PUBLIC_IP>`.

> 💡 Download the `.pem` key only once. AWS does not let you download it again. Keep it out of Git.

**Screenshots** (the commands are highlighted)

<div align="center"><img src="assets/screenshots/s02-ec2-running.webp" alt="Instance running with all checks passed" width="92%"><br><sub>Instance running with all checks passed</sub></div>

**Errors and fixes**

| Problem | Fix |
|---|---|
| Public IP changes after stop and start | Use the new IP in `inventory.ini`. An Elastic IP keeps it fixed, but it is not needed for this project. |
| Cannot connect later from another network | The security group only allows My IP. Update the rule to your current IP. |

---

### Step 3: SSH with the .pem key

<div align="center"><img src="assets/diagrams/step-3.svg" alt="Step 3" width="100%"></div>

**Jira ticket:** ANS-4 &nbsp;·&nbsp; **Commit:** `No code change`

**Why:** Ansible logs in with SSH. First I prove that I can log in by hand using the AWS key. If SSH does not work by hand, Ansible will not work either.

**Keep the key in ~/.ssh and lock it**

```bash
mkdir -p ~/.ssh
cp /path/to/downloaded-key.pem ~/.ssh/ansible-key.pem
chmod 400 ~/.ssh/ansible-key.pem
```

**Log in to the server**

```bash
ssh -i ~/.ssh/ansible-key.pem ubuntu@<SERVER_PUBLIC_IP>
```

Type `yes` for the first-time question. You will see the Ubuntu welcome text and a prompt like `ubuntu@ip-…:~$`. Type `exit` to come back.

**Screenshots** (the commands are highlighted)

<div align="center"><img src="assets/screenshots/s03-ssh-with-pem.webp" alt="First login with the AWS key" width="92%"><br><sub>First login with the AWS key</sub></div>

**Errors and fixes**

| Problem | Fix |
|---|---|
| `cp: cannot create regular file … Permission denied` | An old read-only copy of the key already existed. Fix: `rm -f ~/.ssh/ansible-key.pem`, copy again, then `chmod 400`. |
| `WARNING: UNPROTECTED PRIVATE KEY FILE` | The key permission is too open. Run `chmod 400 ~/.ssh/ansible-key.pem`. |
| `Connection timed out` | Port 22 is blocked. Check the security group rule and the server IP. |
| `Permission denied (publickey)` | Wrong user or wrong key. On Ubuntu the user is `ubuntu`. |

---

### Step 4: My own SSH key

<div align="center"><img src="assets/diagrams/step-4.svg" alt="Step 4" width="100%"></div>

**Jira ticket:** ANS-5 &nbsp;·&nbsp; **Commit:** `No code change`

**Why:** Real teams do not share the cloud key. I make my own ed25519 key for Ansible, put its public half on the server, and keep the private half only on my machine.

**Create the key pair (press Enter for no passphrase in this lab)**

```bash
ssh-keygen -t ed25519 -f ~/.ssh/ansible_ed25519 -C "ansible-control"
```

**Show the public key and copy it**

```bash
cat ~/.ssh/ansible_ed25519.pub
```

**On the server (logged in with the .pem key): add the public key**

```bash
echo "<PASTE_PUBLIC_KEY_HERE>" >> ~/.ssh/authorized_keys
chmod 600 ~/.ssh/authorized_keys
exit
```

**Log in with my own key**

```bash
ssh -i ~/.ssh/ansible_ed25519 ubuntu@<SERVER_PUBLIC_IP>
```

> 💡 Only the `.pub` file goes to the server. The file without `.pub` is private and never leaves your machine.

**Screenshots** (the commands are highlighted)

<div align="center"><img src="assets/screenshots/s04-ssh-keygen.webp" alt="Create the ed25519 key" width="92%"><br><sub>Create the ed25519 key</sub></div>

<div align="center"><img src="assets/screenshots/s04-login-with-own-key.webp" alt="Login works with my own key" width="92%"><br><sub>Login works with my own key</sub></div>

**Errors and fixes**

| Problem | Fix |
|---|---|
| Still asked for a password or `Permission denied (publickey)` | `authorized_keys` must be mode 600 and the pasted key must be on one single line. |
| Pasted key broke into two lines | Paste it again as one line. One key = one line. |

---

### Step 5: Config files: ansible.cfg, inventory.ini, .gitignore

<div align="center"><img src="assets/diagrams/step-5.svg" alt="Step 5" width="100%"></div>

**Jira ticket:** ANS-6 &nbsp;·&nbsp; **Commit:** `ANS-6 Add Ansible config files`

**Why:** `ansible.cfg` sets defaults, `inventory.ini` lists my servers, and `.gitignore` makes sure keys are never committed. This is the first real code push, done on a branch with a pull request.

**Make a branch named after the Jira ticket**

```bash
git checkout -b ANS-6-config-files
```

📄 `ansible.cfg`

```ini
[defaults]
inventory = ./inventory.ini
host_key_checking = False
interpreter_python = auto_silent
retry_files_enabled = False
```

📄 `inventory.ini`

```ini
[build_servers]
build-server ansible_host=<SERVER_PUBLIC_IP> ansible_user=ubuntu ansible_ssh_private_key_file=~/.ssh/ansible_ed25519
```

📄 `.gitignore`

```text
*.pem
*.key
*ed25519*
id_rsa*
*.retry
.vault_pass
```

**Check before you commit. Every time.**

```bash
git status
```

**Commit with a short message and push**

```bash
git add ansible.cfg inventory.ini .gitignore
git commit -m "ANS-6 Add Ansible config files"
git push -u origin ANS-6-config-files
```

Open the pull request on GitHub, merge it, then update the local main branch:

**After the merge**

```bash
git checkout main
git pull
git branch -d ANS-6-config-files
```

> 💡 Run `git status` and check that no `.pem` or key file is listed before every commit.

**Screenshots** (the commands are highlighted)

<div align="center"><img src="assets/screenshots/s05-config-files-and-push.webp" alt="Files created and pushed" width="92%"><br><sub>Files created and pushed</sub></div>

<div align="center"><img src="assets/screenshots/s05-commit-and-push.webp" alt="Commit and push" width="92%"><br><sub>Commit and push</sub></div>

<div align="center"><img src="assets/screenshots/s05-amend-short-message.webp" alt="Short commit message after amend" width="92%"><br><sub>Short commit message after amend</sub></div>

<div align="center"><img src="assets/screenshots/s05-github-config-files.webp" alt="Files on GitHub" width="92%"><br><sub>Files on GitHub</sub></div>

**Errors and fixes**

| Problem | Fix |
|---|---|
| My first commit message was too long | Rewrite it: `git commit --amend -m "ANS-6 Add Ansible config files"`, then `git push --force-with-lease`. `--force-with-lease` is safer than `--force`. |
| Deleted the local branch before the PR was merged | Git refuses with `-d`. Merge the PR first, pull, then delete. |

---

### Step 6: Ping test

<div align="center"><img src="assets/diagrams/step-6.svg" alt="Step 6" width="100%"></div>

**Jira ticket:** ANS-7 &nbsp;·&nbsp; **Commit:** `No code change`

**Why:** Before writing any role, I check that Ansible can reach the server. The `ping` module is not a network ping. It logs in over SSH and checks that Python works.

**Ping the group**

```bash
ansible build_servers -m ping
```

Expected output:

```text
build-server | SUCCESS => {
    "changed": false,
    "ping": "pong"
}
```

**Screenshots** (the commands are highlighted)

<div align="center"><img src="assets/screenshots/s06-ansible-ping.webp" alt="SUCCESS and pong" width="92%"><br><sub>SUCCESS and pong</sub></div>

**Errors and fixes**

| Problem | Fix |
|---|---|
| `provided hosts list is empty` | Ansible cannot see the inventory. Run commands from inside the project folder, where `ansible.cfg` is. |
| `UNREACHABLE` / timeout | Wrong IP in `inventory.ini`, or the security group does not allow your current IP. |
| `Permission denied (publickey)` | Check `ansible_user=ubuntu` and the path of `ansible_ssh_private_key_file`. |

---

### Step 7: Java and Maven roles

<div align="center"><img src="assets/diagrams/step-7.svg" alt="Step 7" width="100%"></div>

**Jira ticket:** ANS-8 &nbsp;·&nbsp; **Commit:** `ANS-8 Add Java and Maven roles`

**Why:** A role is a clean folder for one job. Each role has `defaults` (variables), `tasks`, and `templates`. The playbook just lists the roles.

**Make the roles, then remove the extra folders I do not use**

```bash
ansible-galaxy init java_role
ansible-galaxy init maven_role
rm -rf java_role/README.md java_role/tests maven_role/README.md maven_role/tests
```

📄 `java_role/defaults/main.yml`

```yaml
java_version: 17
java_package: "openjdk-{{ java_version }}-jdk"
java_arch: "{{ 'arm64' if ansible_architecture == 'aarch64' else 'amd64' }}"
java_home: "/usr/lib/jvm/java-{{ java_version }}-openjdk-{{ java_arch }}"
```

📄 `java_role/tasks/main.yml`

```yaml
- name: Install Java
  apt:
    name: "{{ java_package }}"
    state: present
    update_cache: yes
    cache_valid_time: 3600
  tags: install

- name: Set JAVA_HOME
  template:
    src: java.sh.j2
    dest: /etc/profile.d/java.sh
    owner: root
    group: root
    mode: "0644"
  tags: configure

- name: Check Java version
  command: java -version
  register: java_check
  changed_when: false
  when: not ansible_check_mode
  tags: verify

- name: Show Java version
  debug:
    msg: "{{ java_check.stderr_lines }}"
  when: not ansible_check_mode
  tags: verify
```

📄 `java_role/templates/java.sh.j2`

```text
# Managed by Ansible - do not edit by hand
export JAVA_HOME={{ java_home }}
export PATH=$JAVA_HOME/bin:$PATH
```

📄 `maven_role/defaults/main.yml`

```yaml
maven_package: maven
```

📄 `maven_role/tasks/main.yml`

```yaml
- name: Install Maven
  apt:
    name: "{{ maven_package }}"
    state: present
    update_cache: yes
    cache_valid_time: 3600
  tags: install

- name: Check Maven version
  command: mvn -version
  register: maven_check
  changed_when: false
  when: not ansible_check_mode
  tags: verify

- name: Show Maven version
  debug:
    msg: "{{ maven_check.stdout_lines }}"
  when: not ansible_check_mode
  tags: verify
```

📄 `build_server.yml`

```yaml
---
- name: Set up build server (Java, Maven)
  hosts: build_servers
  become: yes
  roles:
    - { role: java_role, tags: java }
    - { role: maven_role, tags: maven }
```

**Check the syntax, then run**

```bash
ansible-playbook build_server.yml --syntax-check
ansible-playbook build_server.yml
```

Expected output:

```text
PLAY RECAP
build-server : ok=8  changed=3  unreachable=0  failed=0
```

**Run it again. Nothing should change (idempotent).**

```bash
ansible-playbook build_server.yml
```

Expected output:

```text
PLAY RECAP
build-server : ok=8  changed=0  unreachable=0  failed=0
```

**Push on a branch**

```bash
git checkout -b ANS-8-java-maven-roles
git status
git add .
git commit -m "ANS-8 Add Java and Maven roles"
git push -u origin ANS-8-java-maven-roles
```

`changed=0` on the second run is **idempotency**: Ansible only changes what is not already correct.

**Screenshots** (the commands are highlighted)

<div align="center"><img src="assets/screenshots/s07-create-java-role.webp" alt="Create the Java role" width="92%"><br><sub>Create the Java role</sub></div>

<div align="center"><img src="assets/screenshots/s07-java-role-files.webp" alt="Role files" width="92%"><br><sub>Role files</sub></div>

<div align="center"><img src="assets/screenshots/s07-maven-role.webp" alt="Maven role" width="92%"><br><sub>Maven role</sub></div>

<div align="center"><img src="assets/screenshots/s07-playbook-syntax-check.webp" alt="Syntax check passes" width="92%"><br><sub>Syntax check passes</sub></div>

<div align="center"><img src="assets/screenshots/s07-first-run-warning.webp" alt="First run with a harmless warning" width="92%"><br><sub>First run with a harmless warning</sub></div>

<div align="center"><img src="assets/screenshots/s07-maven-installed.webp" alt="Maven installed" width="92%"><br><sub>Maven installed</sub></div>

<div align="center"><img src="assets/screenshots/s07-first-run-recap.webp" alt="First run: changed=3" width="92%"><br><sub>First run: changed=3</sub></div>

<div align="center"><img src="assets/screenshots/s07-second-run-idempotent.webp" alt="Second run: changed=0" width="92%"><br><sub>Second run: changed=0</sub></div>

<div align="center"><img src="assets/screenshots/s07-verify-java-maven.webp" alt="Java and Maven versions on the server" width="92%"><br><sub>Java and Maven versions on the server</sub></div>

<div align="center"><img src="assets/screenshots/s07-git-status.webp" alt="git status before commit" width="92%"><br><sub>git status before commit</sub></div>

<div align="center"><img src="assets/screenshots/s07-push-java-maven.webp" alt="Push" width="92%"><br><sub>Push</sub></div>

<div align="center"><img src="assets/screenshots/s07-github-java-maven.webp" alt="Roles on GitHub" width="92%"><br><sub>Roles on GitHub</sub></div>

**Errors and fixes**

| Problem | Fix |
|---|---|
| Yellow DEPRECATION warning about `INJECT_FACTS_AS_VARS` | Harmless. It comes from using `ansible_architecture`. The run still works. |
| `Could not get lock /var/lib/dpkg/lock-frontend` | Another apt job is running on the server. Wait one minute and run again. |
| `ansible-galaxy init` created extra README and tests folders | I deleted them with `rm -rf`. One README for the whole repo is enough. One of my pushes still contained them. They were removed in the clean-up step. |
| Java check shows output on stderr | `java -version` prints to stderr. That is why the task prints `stderr_lines`. |

---

### Step 8: Docker role and handler

<div align="center"><img src="assets/diagrams/step-8.svg" alt="Step 8" width="100%"></div>

**Jira ticket:** ANS-9 &nbsp;·&nbsp; **Commit:** `ANS-9 Add Docker role`

**Why:** Docker adds two new ideas: a **template** for `daemon.json` and a **handler**. A handler is a task that runs only when another task reports a change. Docker restarts only when its config really changes.

**Create the role**

```bash
ansible-galaxy init docker_role
rm -rf docker_role/README.md docker_role/tests
```

📄 `docker_role/defaults/main.yml`

```yaml
docker_package: docker.io
docker_users:
  - ubuntu
docker_log_max_size: "10m"
docker_log_max_file: "3"
```

📄 `docker_role/tasks/main.yml`

```yaml
- name: Install Docker
  apt:
    name: "{{ docker_package }}"
    state: present
    update_cache: yes
    cache_valid_time: 3600
  tags: install

- name: Make sure /etc/docker exists
  file:
    path: /etc/docker
    state: directory
    mode: "0755"
  tags: configure

- name: Copy Docker daemon config
  template:
    src: daemon.json.j2
    dest: /etc/docker/daemon.json
    mode: "0644"
  notify: Restart Docker
  tags: configure

- name: Start and enable Docker
  systemd:
    name: docker
    state: started
    enabled: yes
  tags: service

- name: Add users to the docker group
  user:
    name: "{{ item }}"
    groups: docker
    append: yes
  loop: "{{ docker_users }}"
  tags: configure

- name: Check Docker version
  command: docker --version
  register: docker_check
  changed_when: false
  when: not ansible_check_mode
  tags: verify

- name: Show Docker version
  debug:
    msg: "{{ docker_check.stdout }}"
  when: not ansible_check_mode
  tags: verify
```

📄 `docker_role/handlers/main.yml`

```yaml
- name: Restart Docker
  systemd:
    name: docker
    state: restarted
```

📄 `docker_role/templates/daemon.json.j2`

```text
{
  "log-driver": "json-file",
  "log-opts": {
    "max-size": "{{ docker_log_max_size }}",
    "max-file": "{{ docker_log_max_file }}"
  }
}
```

📄 `build_server.yml`

```yaml
---
- name: Set up build server (Java, Maven, Docker)
  hosts: build_servers
  become: yes
  roles:
    - { role: java_role, tags: java }
    - { role: maven_role, tags: maven }
    - { role: docker_role, tags: docker }
```

**Check and run**

```bash
ansible-playbook build_server.yml --syntax-check
ansible-playbook build_server.yml
```

Expected output:

```text
PLAY RECAP
build-server : ok=16  changed=4  unreachable=0  failed=0
(handler 'Restart Docker' ran)
```

**Run again: nothing changes**

```bash
ansible-playbook build_server.yml
```

Expected output:

```text
PLAY RECAP
build-server : ok=15  changed=0  unreachable=0  failed=0
```

### Handler test
I changed one variable from the command line (`-e` has the highest priority). Docker restarted only when the file really changed.

**1) New value: config changes, handler runs**

```bash
ansible-playbook build_server.yml --tags docker -e "docker_log_max_size=20m"
```

**2) Same value again: no change, no handler**

```bash
ansible-playbook build_server.yml --tags docker -e "docker_log_max_size=20m"
```

**3) Back to the default 10m: handler runs again**

```bash
ansible-playbook build_server.yml --tags docker
```

| Run | Result | Handler |
|---|---|---|
| 20m (first time) | changed=2 | Ran |
| 20m (again) | changed=0 | Did not run |
| Back to 10m | changed=2 | Ran |

**Push on a branch**

```bash
git checkout -b ANS-9-docker-role
git status
git add .
git commit -m "ANS-9 Add Docker role"
git push -u origin ANS-9-docker-role
```

**Screenshots** (the commands are highlighted)

<div align="center"><img src="assets/screenshots/s08-create-docker-role.webp" alt="Create the Docker role" width="92%"><br><sub>Create the Docker role</sub></div>

<div align="center"><img src="assets/screenshots/s08-handler-and-template.webp" alt="Handler and template" width="92%"><br><sub>Handler and template</sub></div>

<div align="center"><img src="assets/screenshots/s08-playbook-three-roles.webp" alt="Playbook with three roles" width="92%"><br><sub>Playbook with three roles</sub></div>

<div align="center"><img src="assets/screenshots/s08-docker-first-run.webp" alt="First run" width="92%"><br><sub>First run</sub></div>

<div align="center"><img src="assets/screenshots/s08-docker-first-recap.webp" alt="First run: changed=4" width="92%"><br><sub>First run: changed=4</sub></div>

<div align="center"><img src="assets/screenshots/s08-docker-second-run.webp" alt="Second run: changed=0" width="92%"><br><sub>Second run: changed=0</sub></div>

<div align="center"><img src="assets/screenshots/s08-handler-test-20m-config.webp" alt="Handler test: config copied" width="92%"><br><sub>Handler test: config copied</sub></div>

<div align="center"><img src="assets/screenshots/s08-handler-test-20m-handler.webp" alt="Handler test: Docker restarted" width="92%"><br><sub>Handler test: Docker restarted</sub></div>

<div align="center"><img src="assets/screenshots/s08-handler-test-no-change.webp" alt="Handler test: no change, no restart" width="92%"><br><sub>Handler test: no change, no restart</sub></div>

<div align="center"><img src="assets/screenshots/s08-handler-back-to-10m.webp" alt="Back to 10m" width="92%"><br><sub>Back to 10m</sub></div>

<div align="center"><img src="assets/screenshots/s08-verify-docker.webp" alt="Docker version and daemon.json" width="92%"><br><sub>Docker version and daemon.json</sub></div>

<div align="center"><img src="assets/screenshots/s08-git-status.webp" alt="git status before commit" width="92%"><br><sub>git status before commit</sub></div>

<div align="center"><img src="assets/screenshots/s08-push-docker.webp" alt="Push" width="92%"><br><sub>Push</sub></div>

<div align="center"><img src="assets/screenshots/s08-github-docker.webp" alt="Docker role on GitHub" width="92%"><br><sub>Docker role on GitHub</sub></div>

**Errors and fixes**

| Problem | Fix |
|---|---|
| Docker command needs sudo after install | The user was added to the `docker` group. Log out and log in again so the group takes effect. |
| Handler did not run | A handler runs only when its `notify` task shows `changed`. If the file is the same, it correctly does not run. |
| Variable not changing | Priority: `-e` > role vars > defaults. Use `-e` to override a default. |

---

### Step 9: Test, README and merge

<div align="center"><img src="assets/diagrams/step-9.svg" alt="Step 9" width="100%"></div>

**Jira ticket:** ANS-10 &nbsp;·&nbsp; **Commit:** `ANS-10 Add README`

**Why:** Last, I test the server by hand, write the README, and merge through a pull request so `main` has the final clean code.

**Test on the server**

```bash
ssh -i ~/.ssh/ansible_ed25519 ubuntu@<SERVER_PUBLIC_IP>
java -version
mvn -version
docker --version
cat /etc/docker/daemon.json
docker run hello-world
```

Expected output:

```text
Hello from Docker!
This message shows that your installation appears to be working correctly.
```

**Branch, write README, push**

```bash
git checkout -b ANS-10-readme
git status
git add README.md
git commit -m "ANS-10 Add README"
git push -u origin ANS-10-readme
```

Create the pull request, merge it on GitHub, then:

**Update main and clean the branch**

```bash
git checkout main
git pull
git branch -d ANS-10-readme
```

**Screenshots** (the commands are highlighted)

<div align="center"><img src="assets/screenshots/s09-manual-tests.webp" alt="Manual tests on the server" width="92%"><br><sub>Manual tests on the server</sub></div>

<div align="center"><img src="assets/screenshots/s09-hello-world.webp" alt="docker run hello-world" width="92%"><br><sub>docker run hello-world</sub></div>

**Errors and fixes**

| Problem | Fix |
|---|---|
| `docker run hello-world` says permission denied | Log out and log in again, or run `sudo docker run hello-world` once. |
| `git branch -d` refuses | The PR is not merged yet. Merge on GitHub, `git pull`, then delete. |

---

### Step 10: Clean-up

<div align="center"><img src="assets/diagrams/step-10.svg" alt="Step 10" width="100%"></div>

**Jira ticket:** ANS-11 &nbsp;·&nbsp; **Commit:** `ANS-11 Clean up repo`

**Why:** A clean repo is part of the job. I removed everything that did not belong: reference code that was added by mistake, and the extra role READMEs and `tests/` folders made by `ansible-galaxy init`. Reference code from my course stays outside this repo.

**Branch and remove the extra files**

```bash
git checkout -b ANS-11-cleanup
git rm java_role/README.md maven_role/README.md docker_role/README.md
git rm -r java_role/tests maven_role/tests docker_role/tests
git status
```

I also removed one extra reference folder that had been added to the repo by mistake, with `git rm -r <folder>`.

**Commit, push, then merge the PR**

```bash
git commit -m "ANS-11 Clean up repo"
git push -u origin ANS-11-cleanup
```

**After the merge**

```bash
git checkout main
git pull
git branch -d ANS-11-cleanup
```

> 💡 Lesson: look at `git status` and `git ls-files` before pushing. Keep only code and one README.

**Errors and fixes**

| Problem | Fix |
|---|---|
| Extra files already pushed to GitHub | Delete them in a new branch with `git rm`, commit, and merge. Git keeps the history, but `main` becomes clean. |
| Reference code inside my repo | Keep it in a different folder outside the repo. Never `git add` it. |

---

## Final project structure

```text
ansible-automation/
├── README.md
├── ansible.cfg
├── inventory.ini
├── .gitignore
├── build_server.yml
├── java_role/
│   ├── defaults/main.yml
│   ├── tasks/main.yml
│   └── templates/java.sh.j2
├── maven_role/
│   ├── defaults/main.yml
│   └── tasks/main.yml
└── docker_role/
    ├── defaults/main.yml
    ├── tasks/main.yml
    ├── handlers/main.yml
    └── templates/daemon.json.j2
```

## Run it yourself in 5 minutes

1. Launch an Ubuntu 24.04 EC2 server and download its key (Steps 2 and 3).
2. Make your own SSH key and add it to the server (Step 4).
3. Clone this repo and put your server IP in `inventory.ini` in place of `<SERVER_PUBLIC_IP>`.
4. Run:

```bash
git clone https://github.com/Jhansi-112/ansible-automation.git
cd ansible-automation
ansible build_servers -m ping
ansible-playbook build_server.yml --syntax-check
ansible-playbook build_server.yml
ansible-playbook build_server.yml   # second run: changed=0
```

5. Log in and test: `java -version`, `mvn -version`, `docker run hello-world`.

**Result:** Java 17, Maven 3.8 and Docker are installed and set up by one playbook, and a second run changes nothing.

<div align="center"><sub>Built step by step with Ansible, AWS, Git and Jira.</sub></div>
