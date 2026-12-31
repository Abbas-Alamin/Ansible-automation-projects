# Multi-Node Environment Setup & SecOps Automation (Ansible)

## Project Description
This repository showcases an end-to-end enterprise infrastructure automation and Security Operations (SecOps) workflow using **Ansible** and **`ansible-navigator`**. It spans from initial environment setup, dynamic facts discovery, and local repository configuration, to encrypted package management via **Ansible Vault** and automated system security hardening (firewall rules, SELinux policy adjustments, non-root user creation with custom sudo privilege isolation, custom SSH port enforcement, and automated patch management).

---

## 🗺️ Network & Inventory Architecture
The managed infrastructure mimics a real-world multi-tier application environment:
- **Control Node:** Orchestrates all tasks via secure Execution Environments.
- **`[web]` Group (`node1`, `node2`):** Dedicated web application servers.
- **`[db]` Group (`node3`):** Dedicated backend database infrastructure.

---

## Environment Prerequisites & Manual Preparation

1. **SSH Key Generation:** Generate a secure SSH key pair on the Control Node:
   ```bash
   ssh-keygen -t rsa
   ```
2. **Passwordless Authentication:** Distribute the public key to all target managed nodes to enable secure, passwordless SSH access:
   ```bash
   ssh-copy-id devops@node1
   ssh-copy-id devops@node2
   ssh-copy-id devops@node3
   ```

---

## Repository Structure & Core Files
- **`inventory.ini`:** Lists the managed hosts (`node1`, `node2`, `node3`) utilizing local hostname resolution.
- **`ansible.cfg`:** Sets the default inventory paths, defines the non-root remote user (`devops`), and configures secure privilege escalation (`become=true`).
  > **Note on SSH Port Change:** Following the execution of the Security Hardening playbook, all target managed nodes switch their SSH listening port to `8991`. To maintain seamless execution for subsequent automation runs, `ansible.cfg` is pre-configured with `remote_port = 8991`.
- **`ansible-navigator.yml`:** Defines the containerized Execution Environment (EE) images to maintain standard Red Hat compliance.
- **`setup-local-repo.yml`:** Automatically mounts the RHEL ISO media image to `/mnt` and configures local `AppStream` and `BaseOS` yum repositories using `ansible.builtin.mount` and `ansible.builtin.yum_repository`.
- **`install-httpd.yml`:** Utilizes `ansible.builtin.dnf` to install and verify the latest Apache HTTP package across all nodes, testing the health of local repositories.
- **`FINAL-PROJECT/`:** Directory containing the enterprise server hardening playbook and configs.
  - **`first-5-minute-security.yml`:** Main playbook executing end-to-end security hardening.

---

## How to Run the Portfolio

### Using standard `ansible-playbook`:
```bash
ansible-playbook setup-local-repo.yml
ansible-playbook install-httpd.yml
```

### Using `ansible-navigator`:
```bash
ansible-navigator run setup-local-repo.yml -m stdout
ansible-navigator run install-httpd.yml -m stdout
```

---

## ⚡ Advanced Enterprise Automation & SecOps

### 1️⃣ Secured Service Deployment (Ansible Vault)
- **Main Playbook:** `package.yml`
- **Encrypted Variables:** `vars/input.yml`
- **What it does:** Implements SecOps best practices by isolating sensitive metadata from execution logic. Core cluster packages (defined via `lin_srv`) are protected using AES-256 encryption via Ansible Vault. The playbook decrypts values on-the-fly, deploys core packages (`httpd`, `mariadb-server`, `vsftpd`) using Fully Qualified Collection Names (FQCN), ensures services are active, and configures permanent inbound rules on `firewalld`.

### 2️⃣ Automated Custom & Native Fact Pipelines
- **Target Directory:** `Ansible_local_facts/`
- **What it does:** Maximizes local machine intelligence and dynamic environment scanning.
  - `local_facts.yml`: Automates deployment of static, site-specific metadata (`custom.fact`) to `/etc/ansible/facts.d`.
  - `Fact.yml`: Refreshes runtime facts using the `setup` module to force-load newly deployed facts and dynamically determine package tasks without hardcoded parameters.
  - `Test-clusters-facts.yml`: Diagnostic playbook logging core target variables (Default IPv4, Hostname, OS Distribution).

### 3️⃣ System Auditing & Idempotency Management
- **Main Playbook:** `register.yml`
- **What it does:** Uses `ansible.builtin.stat` to capture file system properties into a runtime variable (`register: sym`). Conditionally triggers `ansible.builtin.file` actions (`when: sym.stat.exists == false`) to prevent unintended overwrites or configuration drifts.

### 4️⃣ Dynamic Conditioning (Magic Variables)
- **Main Playbook:** `Magic.yml`
- **What it does:** Uses conditional logic based on Ansible magic variables (`when: inventory_hostname in groups["db"]`) so group-specific playbooks execute only on eligible nodes.

### 5️⃣ Security Hardening & Infrastructure Protection (`FINAL-PROJECT/`)
- **Main Playbook:** `first-5-minute-security.yml`
- **What it does:** Enforces a strict, enterprise-level security baseline across target nodes:
  - **Firewall Management:** Ensures `firewalld` is installed and active, configuring persistent inbound rules for custom SSH (`8991/TCP`) and NTP (`123/UDP`).
  - **SELinux Policy:** Allows the non-standard SSH port (`ssh_port_t`) via the `seport` module to prevent policy blocks.
  - **SSH Hardening:** Modifies `/etc/ssh/sshd_config` to disable root login, remove password authentication, and set port `8991`. Enforces strict permissions (`0600`) and validates syntax (`sshd -T`) before reloading via handlers.
  - **Access & Privilege Management:** Creates a dedicated admin user (`abbas`) and provisions passwordless sudo privileges using an isolated file at `/etc/sudoers.d/abbas` (`0440`) validated via `visudo`.
  - **Automated Patch Management:** Deploys and enables `dnf-automatic-install.timer` to automatically fetch and apply security patches.

---

## 🚀 How to Execute Advanced SecOps Workflows

### Running Secured Vault Playbooks:
```bash
# Using standard Ansible core
ansible-playbook package.yml --ask-vault-pass

# Using Ansible Navigator interface
ansible-navigator run package.yml -m stdout --ask-vault-pass --enable-prompts
```

### Execute Server Hardening via Ansible Navigator:
```bash
ansible-navigator run FINAL-PROJECT/first-5-minute-security.yml -m stdout
```
