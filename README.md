# Temporary User Disable Playbook

This repository includes a playbook that **temporarily disables a Linux user account for 2 minutes**.

The playbook locks the user account immediately and schedules an automatic unlock using the **`at` scheduler**.  
This allows administrators to temporarily block access without manually re-enabling the account later.

The playbook works across common Linux distributions by ensuring the required scheduler service is installed and running.

---

## Tasks:

- Lock the target user account  
- Install the `at` scheduling package  
- Ensure the `atd` service is enabled and running  
- Schedule a job to unlock the user after 2 minutes  

---

## Supported Operating Systems

This playbook supports common Linux distributions that use the standard `usermod` utility and `at` scheduler.

### Supported:
- RHEL / CentOS / Rocky / AlmaLinux  
- Fedora  
- Debian ≥ 9  
- Ubuntu  

### Not Supported (Playbook may fail):
- Minimal systems without the `usermod` utility  
- Systems where the `at` scheduler is unavailable or disabled  

---

## Using in AAP

### General Config :

1. **Inventory:** create from file or manually  
2. **Credential:** SSH username/password + sudo  
3. **survey:** create a survey for the user to disable with target variable : "target_user"
---

## Variables

### Playbook Variables (defined inside the playbook)

```yaml
target_user: testuser
disable_duration: 2 minutes