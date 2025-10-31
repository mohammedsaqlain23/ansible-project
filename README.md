# 🚀 Ansible: Nginx + MySQL Automation

This project automates installation and configuration of **Nginx** (on port 8080) and **MySQL** using **Ansible**.

---

## ✅ Features

- Install Nginx
- Change Nginx port to 8080
- Stop Apache if running (avoid port conflict)
- Install MySQL server
- Set MySQL root password 'tutor@9090'
- Start & enable both services

---

## 📂 Directory Structure

```
ansible-project/
│── ansible.cfg
│── hosts.ini
│── nginx_mysql_setup.yml
└── README.md
```

---

## 🖥️ Inventory File (hosts.ini)

```ini
[myservers]
10.4.4.56 ansible_user=user ansible_ssh_pass='tutor@9090' ansible_become_pass='tutor@9090'
```

---

## ▶️ Run the Playbook

```bash
ansible-playbook -i hosts.ini nginx_mysql_setup.yml --ask-become-pass
```

---

## ✅ Verify Installation

### Check Nginx status:

```bash
systemctl status nginx
```

Open Nginx in browser:



### Login to MySQL:

```bash
mysql -u root -p
```

Password: 

---

## 🧾 Author

**Mohammed Saqlain**  
GitHub: https://github.com/mohammedsaqlain23

---

## ⭐ Support

If this helped you, please ⭐ star the repository and share!
