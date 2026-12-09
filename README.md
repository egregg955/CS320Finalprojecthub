# Enterprise Cross-Platform Automation & Configuration Management

## Project Overview
This repository contains Ansible automation playbooks, custom roles, and configuration management workflows for managing **Windows 11** and **AlmaLinux** systems. It demonstrates automated software deployment, security hardening, drive encryption, system resource monitoring, operating system patching, and secure secrets management using **Ansible Vault** and **Git**.

---

## Repository Structure

```text
Final Project/
├── .gitignore                 # Excludes vault password files, recovery keys, and local secrets
├── ansible.cfg                # Configures default inventory, roles path, and SSH settings
├── README.md                  # Project documentation, setup instructions, and security practices
├── docs/                      # Supporting documentation and tribal community impact analysis
├── inventory/
│   └── hosts.ini              # Managed Windows 11 and AlmaLinux hosts with Vault-encrypted credentials
├── playbooks/
│   ├── windows/
│   │   ├── install_software_windows.yml
│   │   ├── configure_security_windows.yml
│   │   ├── enable_bitlocker.yml
│   │   ├── system_monitoring_windows.yml
│   │   └── windows_updates_reboot.yml
│   └── linux/                 # AlmaLinux automation playbooks
└── roles/                     # Reusable Ansible roles
```

---

## Prerequisites & Control Node Setup

1. **Install Required Ansible Collections:**
   ```bash
   ansible-galaxy collection install ansible.windows community.windows chocolatey.chocolatey
   ```

2. **Target System Requirements:**
   * **Windows 11 (Pro/Enterprise/Education):** WinRM enabled (`Enable-PSRemoting -Force`) and accessible over port `5985` or `5986`.
   * **AlmaLinux:** OpenSSH server active with key-based authentication and `sudo` privileges configured.

---

## Secrets Management & Security Practices

No plain-text passwords, API tokens, or encryption recovery keys are stored in this repository:
* **Ansible Vault:** All administrative and `sudo` passwords in `inventory/hosts.ini` are encrypted using `ansible-vault encrypt_string`.
* **Git Exclusions (`.gitignore`):** Local vault password files (`vault_pass.txt`), BitLocker recovery files (`*.bek`, `*.key`), and secret variable files (`*.secret.yml`) are explicitly ignored by Git.
* **BitLocker Recovery Key Protection:**
  * In `playbooks/windows/enable_bitlocker.yml`, tasks handling key protectors use `no_log: true` so the 48-digit BitLocker recovery password is never printed to terminal output or CI/CD logs.
  * In production environments (such as tribal government offices, clinics, and colleges), recovery keys must be escrowed automatically to **Active Directory Domain Services (AD DS)**, **Microsoft Entra ID**, or a dedicated secrets manager (such as HashiCorp Vault) protected by Role-Based Access Control (RBAC). Actual recovery keys are never committed to Git or included in screenshots.

---

## Part 1: Windows Automation Playbooks

Run any Windows playbook from the project root using:
```bash
ansible-playbook playbooks/windows/<playbook_name>.yml --ask-vault-pass
```

| Playbook | Description |
| :--- | :--- |
| `install_software_windows.yml` | Silently installs **Google Chrome**, **Mozilla Firefox**, **Microsoft 365**, and **VLC Media Player** via Chocolatey without user interaction, rebooting automatically if required. |
| `configure_security_windows.yml` | Configures an inbound Windows Firewall rule for required management traffic, enables **Microsoft Defender Real-Time Protection**, and outputs a verification report. |
| `enable_bitlocker.yml` | Checks volume status on `C:\`, enables **BitLocker (XTS-AES 256)** with a recovery password protector, suppresses key output (`no_log: true`), and reports encryption status. |
| `system_monitoring_windows.yml` | Collects **CPU load**, **Memory utilization**, and **Disk utilization** via CIM/PowerShell and displays a formatted administrator report. |
| `windows_updates_reboot.yml` | Scans for and installs critical/security Windows updates, reboots the host when required, waits for WinRM recovery, and verifies post-reboot availability. |

---

## Tribal Community & Organizational Impact

Standardized automation and configuration management directly strengthen IT operations across **tribal colleges, tribal governments, health clinics, K–12 schools, and community service departments**:
* **Supporting Lean IT Teams:** Tribal IT departments frequently support multiple facilities across wide geographic areas with small staffs. Automated software deployment and patching eliminate repetitive manual workstation setup and free technicians for higher-priority community support.
* **Protecting Sensitive Community & Patient Data:** Tribal health centers (managing HIPAA-regulated records) and tribal government agencies (managing enrollment, housing, and social services) require strong security baselines. Enforcing BitLocker encryption, host firewalls, and real-time antivirus across every endpoint reduces ransomware and data-breach risks.
* **Reliable Access to Education & Essential Services:** Proactive resource monitoring and consistent configuration prevent unexpected classroom lab outages and service interruptions, ensuring students and community members maintain dependable access to digital resources.


