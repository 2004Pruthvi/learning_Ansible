# Ansible Infrastructure Automation Lab

<p align="center">
  <img src="https://img.shields.io/badge/Ansible-Automation-EE0000?style=for-the-badge&logo=ansible&logoColor=white" alt="Ansible" />
  <img src="https://img.shields.io/badge/AWS-Dynamic_Inventory-232F3E?style=for-the-badge&logo=amazon-aws&logoColor=white" alt="AWS" />
  <img src="https://img.shields.io/badge/Linux-System_Configuration-FCC624?style=for-the-badge&logo=linux&logoColor=black" alt="Linux" />
  <img src="https://img.shields.io/badge/Jinja2-Templating-B41717?style=for-the-badge&logo=jinja&logoColor=white" alt="Jinja2" />
</p>

---

## 📌 Overview

This repository contains hands-on **Ansible playbooks, roles, and configuration management labs** designed to automate server provisioning, application deployment, user configuration, and cloud infrastructure bootstrapping across Linux and AWS environments.

The modules demonstrate idempotent configuration management, reusable role architecture, Jinja2 templating, and inventory structuring.

---

## 📂 Laboratory Architecture

```text
.
├── Ansible_Practice_Lab/       # Foundations: Ad-hoc commands, ping tests, basic playbooks
├── ansible_Beginner/           # Core modules: apt/yum package management, systemd services
├── ansible-with-aws/           # Cloud integrations: EC2 provisioning & configuration
├── roles_practice/             # Reusable Ansible role architecture (tasks, vars, handlers)
└── .gitignore                  # Exclusion rules for local SSH keys, retry files, cache
```

---

## ⚙️ Core Ansible Capabilities Demonstrated

* **Idempotent Playbooks:** Ensuring tasks only alter system state if the target configuration has drifted.
* **Role Reusability:** Modular directory hierarchies separating tasks, handlers, variables, defaults, and templates for clean enterprise maintainability.
* **Dynamic & Static Inventories:** Managing host groups (webservers, databases, loadbalancers) with environment-specific variables.
* **Jinja2 Templating:** Dynamically rendering configuration files (Nginx/Apache vhosts, application properties) based on runtime host variables.

---

## 🔒 Security Best Practices Note

> [!IMPORTANT]
> **SSH Key & Credential Safety:**
> Never commit private SSH keys (`.pem`, `.id_rsa`) or plaintext cloud credentials to version control. Keys must reside locally with restricted permissions (`chmod 400`) or be managed via Ansible Vault (`ansible-vault encrypt`) and AWS Systems Manager Parameter Store.
