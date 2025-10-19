# 🚀 Automated Full Stack Deployment with Ansible, Docker, and React + Flask + PostgreSQL

This project demonstrates how to **automate the deployment of a full stack web application** using **Ansible** and **Docker Compose**.  
It provisions a remote Ubuntu server (DigitalOcean droplet) with a complete stack:
- **Frontend:** React (TypeScript)
- **Backend:** Flask (Python)
- **Database:** PostgreSQL
- **Infrastructure:** Docker + Ansible automation

---

## 🧱 Features

✅ Automated provisioning with **Ansible**  
✅ Full stack app deployed via **Docker Compose**  
✅ Persistent PostgreSQL database with volume storage  
✅ Easy redeploys with one command  
✅ Modular project structure for future CI/CD or SSL integration  

---

## 🧩 Tech Stack

| Layer | Technology |
|-------|-------------|
| Frontend | React (TypeScript) |
| Backend | Flask (Python) |
| Database | PostgreSQL |
| Automation | Ansible |
| Orchestration | Docker Compose |
| Cloud | DigitalOcean (Ubuntu 22.04) |

---

## 🗂️ Project Structure
ansible-fullstack/
├── ansible.cfg
├── inventory.ini
├── playbooks/
│ └── main.yml
├── app/
│ ├── docker-compose.yml
│ ├── backend/
│ │ ├── Dockerfile
│ │ └── app.py
│ ├── frontend/
│ │ ├── Dockerfile
│ │ └── package.json
│ └── db/
│ └── (optional)
└── README.md
