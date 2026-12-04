# School Classroom Management with Ansible
A Linux classroom management lab built to explore how low-spec school computers can be centrally configured, secured, updated, monitored, and reset using open-source tools.
The project uses **Linux Mint XFCE**, **Ansible**, **Semaphore UI**, **Veyon**, **Firefox Enterprise Policies**, and **Hyper-V** to provide a manageable classroom environment without requiring Active Directory or commercial endpoint-management software.
> **Project status:** Lab / Proof of Concept  
> The environment is currently tested with two student VMs representing a larger classroom deployment.
---
## Project Goals
The main goal is to create a classroom environment that is:
- simple for teachers to manage
- suitable for older / low-spec computers
- centrally managed
- easy to reset after student use
- reasonably restricted without preventing normal learning activities
- based primarily on free and open-source software
- scalable from a small lab to a real classroom
The teacher should not need Linux or terminal experience for normal classroom operations.
Instead, common administrative actions are exposed through a web interface using **Semaphore UI**.
---
# Architecture
The current lab contains four virtual machines running in Microsoft Hyper-V.
| Machine | IP | Role |
|---|---|---|
| `ansible-server` | `192.168.137.10` | Ansible + Semaphore automation server |
| `pc-01` | `192.168.137.101` | Student workstation |
| `pc-02` | `192.168.137.102` | Student workstation |
| `teacher-pc` | `192.168.137.110` | Teacher workstation + Veyon Master |
`pc-01` and `pc-02` have the **same role**.
They simulate multiple identical classroom computers.
The current environment uses:
```text
192.168.137.0/24
```
with the Hyper-V host providing NAT/gateway connectivity.
---
## Topology
```mermaid
flowchart TB
    Internet((Internet))
    Host["Windows 11 Hyper-V Host<br/>LabSwitch + NAT<br/>192.168.137.1"]
    Server["Ansible Server<br/>192.168.137.10<br/><br/>Ansible<br/>Semaphore UI"]
    Teacher["Teacher PC<br/>192.168.137.110<br/><br/>Veyon Master"]
    PC1["pc-01<br/>192.168.137.101<br/><br/>Linux Mint XFCE<br/>Student workstation"]
    PC2["pc-02<br/>192.168.137.102<br/><br/>Linux Mint XFCE<br/>Student workstation"]
    Internet --- Host
    Host --- Server
    Host --- Teacher
    Host --- PC1
    Host --- PC2
    Server -->|"SSH / Ansible"| PC1
    Server -->|"SSH / Ansible"| PC2
    Server -->|"SSH / Ansible"| Teacher
    Teacher -->|"Veyon"| PC1
    Teacher -->|"Veyon"| PC2
```
---
# Technology Stack
## Linux Mint XFCE
Linux Mint XFCE is used for the student and teacher workstations.
The environment is intended for relatively low-spec classroom computers, so a lightweight desktop environment is preferred.
---
## Ansible
Ansible is the main configuration-management platform.
It manages classroom computers through SSH and is responsible for:
- software installation
- user configuration
- Firefox policies
- student restrictions
- Veyon deployment
- OS/package updates
- classroom shutdown
- student profile reset
- full PC repair/reset operations
The playbooks are designed to be **idempotent**.
For example, after configuration is successfully applied, running the same playbook again should normally return:
```text
changed=0
failed=0
```
---
## Semaphore UI
Semaphore provides a web interface on top of Ansible.
This allows teachers to perform predefined operations without having to use SSH, Linux commands, or Ansible directly.
Examples include:
- Reset student PC
- Full reset PC
- Update classroom PCs
- Shut down classroom
- Block/unblock websites
Teachers are assigned a restricted Semaphore role so they can execute approved tasks without modifying inventories, SSH credentials, repositories, or automation settings.
---
## Veyon
Veyon provides classroom monitoring and remote-control functionality.
The teacher workstation runs:
```text
Veyon Master
```
Student PCs run:
```text
Veyon Service
```
Authentication uses a key pair.
The **private key remains only on the teacher workstation**.
Student PCs receive only the teacher's public authentication key through Ansible.
The teacher can monitor classroom computers and perform actions such as locking individual student PCs.
---
## Firefox Enterprise Policies
Firefox is centrally configured through:
```text
/etc/firefox/policies/policies.json
```
The configuration is generated using an Ansible Jinja2 template.
Policies currently manage settings such as:
- default homepage
- Office 365 bookmark
- password manager restrictions
- developer tool restrictions
- extension restrictions
- website filtering
---
# User Design
Each student PC has two main local accounts.
## `itadmin`
Administrative account used for:
- SSH
- Ansible
- maintenance
- sudo operations
Students should not use this account.
---
## `student`
Standard classroom user.
The student account:
- does not have sudo rights
- cannot open the XFCE terminal
- uses passwordless graphical login
- has its password locked
- receives managed Firefox settings
- can be reset from a clean template
The objective is not to completely disable Linux functionality, but to provide a predictable classroom workstation.
---
# Student Profile Reset
One of the main features of the project is the ability to restore a student workstation without reinstalling the operating system.
A known-good student profile is captured and stored as:
```text
student-template.tar.gz
```
The template is deployed to:
```text
/opt/student-template
```
on classroom PCs.
The reset system then restores the student home directory from this template.
---
## Individual Reset
A teacher can reset a single PC independently.
Example:
```bash
ansible-playbook reset.yml -e target=pc-02 -K
```
The reset:
1. terminates the active `student` session
2. restores the clean student profile
3. restores correct ownership
4. leaves other classroom computers unchanged
The classroom is **not automatically reset after every reboot**.
This was a deliberate design decision.
Teachers decide when a PC should be reset.
---
# Full Reset
`full-reset.yml` provides a stronger repair operation.
It combines:
```text
pcs.yml
+
reset.yml
```
The normal PC configuration is first reapplied and then the student profile is reset.
Example:
```bash
ansible-playbook full-reset.yml -e target=pc-02 -K
```
Safety checks prevent the full-reset operation from accidentally targeting:
```text
all
```
or:
```text
classroom
```
A specific target is required.
---
# Firefox Website Blocking
Teachers can block websites from Semaphore without manually editing Firefox configuration files.
The server maintains a central blocked-site list.
Example entries:
```text
facebook.com
tiktok.com
instagram.com
```
Ansible generates the Firefox `WebsiteFilter` policy from this list and distributes the complete policy to classroom computers.
Teachers can:
- add a website
- remove a website
- display the current blocked list
- apply the current list to classroom PCs
Example workflow:
```text
Semaphore
    ↓
Websites
    ↓
Block website
    ↓
facebook.com
    ↓
Whole classroom
```
This is designed for situations where a teacher notices that students are using a website unrelated to the lesson and needs a simple way to restrict it.
Website filtering currently applies to **Firefox**, not to the entire network.
---
# Classroom Software
The current workstation design includes:
- Firefox
- WordCraft
- GridCraft
- DeckCraft
- archive utilities
WordCraft, GridCraft, and DeckCraft are used as lightweight desktop productivity applications, while Microsoft 365 can also be accessed through Firefox.
Archive functionality remains available because extracting and working with archives can be part of classroom learning.
---
# Veyon Deployment
Veyon is deployed to student computers using Ansible.
The deployment performs:
1. Veyon repository configuration
2. package-list refresh
3. Veyon installation
4. creation of required configuration directories
5. deployment of the Veyon configuration
6. deployment of the teacher's public key
7. Veyon configuration import
8. Veyon service restart when required
The final playbook has been tested for idempotency.
Example result:
```text
pc-01 changed=0 failed=0
pc-02 changed=0 failed=0
```
The teacher's private Veyon authentication key is **never distributed to student PCs**.
---
# Package and OS Updates
A dedicated playbook is used for operating-system maintenance:
```text
update.yml
```
It handles:
- apt repository refresh
- package upgrades
- security updates
- dependency cleanup
- Flatpak updates where applicable
- reboot-required detection
Restarting after updates can be controlled separately so PCs are not unexpectedly restarted during a lesson.
---
# Power Management
Classroom computers can be shut down centrally through:
```text
shutdown.yml
```
The teacher can target:
- one PC
- multiple PCs
- the whole classroom
A warning is displayed before shutdown so students have time to save their work.
---
# Main Playbooks
| Playbook | Purpose |
|---|---|
| `pcs.yml` | Configure/repair classroom PCs |
| `capture-template.yml` | Capture the clean student profile |
| `reset.yml` | Reset one or more student profiles |
| `full-reset.yml` | Reapply configuration and reset student profile |
| `veyon.yml` | Install and configure Veyon |
| `websites.yml` | Manage Firefox blocked websites |
| `update.yml` | Update OS and installed packages |
| `shutdown.yml` | Shut down classroom computers |
---
# Ansible Project Structure
A simplified project structure is:
```text
School-classroom/
│
├── ansible.cfg
├── inventory.ini
│
├── group_vars/
│   ├── all.yml
│   └── classroom.yml
│
├── templates/
│   └── policies.json.j2
│
├── files/
│   ├── student-template.tar.gz
│   ├── teacher_public_key.pem
│   └── veyon-config.json
│
├── pcs.yml
├── capture-template.yml
├── reset.yml
├── full-reset.yml
├── veyon.yml
├── websites.yml
├── update.yml
└── shutdown.yml
```
Sensitive and environment-specific files should not be committed to the public repository.
---
# Example Inventory
The lab inventory follows this design:
```ini
[classroom]
pc-01 ansible_host=192.168.137.101
pc-02 ansible_host=192.168.137.102
[classroom:vars]
ansible_user=itadmin
[teacher]
teacher-pc ansible_host=192.168.137.110 ansible_user=itadmin
```
The teacher workstation is deliberately separated from the `classroom` group so student restrictions are not applied of it.
