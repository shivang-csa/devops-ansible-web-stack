# AWS Multi-Tier Web Stack with Ansible
A fully automated 3-tier architecture deployed on AWS EC2 using Ansible.

## Architecture
- **Load Balancer:** HAProxy (Layer 7 Load Balancing)
- **Web Tier:** Nginx 
- **Database Tier:** MariaDB

## Features
- **Infrastructure as Code:** Automated setup of 3 nodes simultaneously.
- **Modularity:** Organized using Ansible Roles.
- **Environment Handling:** Configured for Ubuntu 22.04 with Python 3.12 compatibility.
