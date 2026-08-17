# 🐳 Containerizing WordPress Application Using Docker-compose

A practical DevOps project that containerizes a **WordPress application with MySQL** using **Docker and Docker Compose**.

---

## 📌 Project Overview

In this project, WordPress and MySQL are deployed as separate Docker containers.

Docker Compose is used to:

* Create and manage the WordPress container
* Create and manage the MySQL container
* Connect WordPress with MySQL
* Create a persistent Docker volume for MySQL
* Expose WordPress on port `80`

---

# 🏗️ Architecture

The application follows a simple multi-container architecture.

![WordPress Docker Architecture](images/architecture.png)

### Architecture Flow
![alt text](images/image.png)
---

# 🛠️ Technologies Used

| Technology     | Purpose                    |
| -------------- | -------------------------- |
| Docker         | Containerization           |
| Docker Compose | Multi-container management |
| WordPress      | Web Application            |
| MySQL          | Database                   |
| Linux          | Docker Host                |

---

# 📂 Project Structure

```text
containerizing-wordpress-docker/
│
├── docker-compose.yml
├── README.md
│
└── images/
    ├── architecture.png
    ├── docker-compose-config.png
    ├── docker-compose-up.png
    └── wordpress-installation.png
```

---

# 🚀 Project Implementation

## Step 1: Create Project Directory

Create a directory for the WordPress project:

```bash
mkdir wordpress
cd wordpress
```

---

## Step 2: Create Docker Compose File

Create the Docker Compose file:

```bash
vim docker-compose.yml
```

Add the following configuration:

```yaml
services:

  myweb:
    image: wordpress
    ports:
      - "80:80"

    environment:
      WORDPRESS_DB_HOST: db
      WORDPRESS_DB_USER: root
      WORDPRESS_DB_PASSWORD: root
      WORDPRESS_DB_NAME: wordpressdb

    depends_on:
      - db

  db:
    image: mysql

    environment:
      MYSQL_ROOT_PASSWORD: root
      MYSQL_DATABASE: wordpressdb

    volumes:
      - myvol:/var/lib/mysql

volumes:
  myvol:
```

---

# ⚙️ Docker Compose Configuration

The Docker Compose file contains two services.

### WordPress Container

```text
Service Name : myweb
Image        : wordpress
Port         : 80
```

### MySQL Container

```text
Service Name : db
Image        : mysql
Database     : wordpressdb
```

### Persistent Volume

```text
Volume       : myvol
Mount Point  : /var/lib/mysql
```

### 📸 Docker Compose Configuration

![Docker Compose Configuration](images/Screenshot%20(681).png)

---

# 🚀 Step 3: Start the Containers

Run:

```bash
docker-compose up -d
```

or:

```bash
docker compose up -d
```

The `-d` option runs the containers in detached mode.

Expected output:

```text
[+] Running 4/4
 ✔ Network wordpress_default       Created
 ✔ Volume "wordpress_myvol"        Created
 ✔ Container wordpress-db-1        Started
 ✔ Container wordpress-myweb-1     Started
```

### 📸 Docker Compose Containers Started

![Docker Compose Up](images/docker-compose-up.png)

---

# 🔍 Step 4: Verify Running Containers

Check the running containers:

```bash
docker ps
```

You should see two containers:

```text
wordpress-myweb-1
wordpress-db-1
```

You can also check the Compose services:

```bash
docker compose ps
```

---

# 🌐 Step 5: Check Docker Network

Docker Compose automatically creates a network for the application.

Run:

```bash
docker network ls
```

You should see something similar to:

```text
wordpress_default
```

The WordPress container communicates with the MySQL container using the service name:

```text
db
```

This is because the MySQL service is defined as:

```yaml
db:
```

And WordPress uses:

```yaml
WORDPRESS_DB_HOST: db
```

---

# 🌍 Step 6: Access WordPress

Open your browser and enter:

```text
http://<SERVER-IP>
```

For example:

```text
http://3.91.219.168
```

You should see the WordPress installation page.

### 📸 WordPress Installation

![WordPress Installation](images/wordpress-installation.png)

---

# 🗄️ Step 7: WordPress Database Configuration

WordPress connects to MySQL using the following configuration:

```text
Database Name     : wordpressdb
Database User     : root
Database Password : root
Database Host     : db
```

The important configuration is:

```yaml
WORDPRESS_DB_HOST: db
```

Here, `db` refers to the MySQL service defined in Docker Compose.

---

# 💾 Persistent Storage

MySQL uses a Docker named volume:

```yaml
volumes:
  - myvol:/var/lib/mysql
```

The volume name is:

```text
myvol
```

The mount location inside the MySQL container is:

```text
/var/lib/mysql
```

This allows MySQL database data to persist independently of the container lifecycle.

---

# 🔍 Check Docker Volume

List Docker volumes:

```bash
docker volume ls
```

Example:

```text
DRIVER    VOLUME NAME
local     wordpress_myvol
```

Inspect the volume:

```bash
docker volume inspect wordpress_myvol
```

---

# 📋 Useful Docker Commands

### Check running containers

```bash
docker ps
```

### Check all containers

```bash
docker ps -a
```

### Check Compose services

```bash
docker compose ps
```

### Start application

```bash
docker compose up -d
```

### Stop application

```bash
docker compose stop
```

### Start stopped containers

```bash
docker compose start
```

### Stop and remove containers

```bash
docker compose down
```

### View logs

```bash
docker compose logs
```

### View WordPress logs

```bash
docker compose logs myweb
```

### View MySQL logs

```bash
docker compose logs db
```

### Follow logs

```bash
docker compose logs -f
```

---

# 🔧 Troubleshooting

## Error: Missing Mount Target

Initially, I encountered this error:

```text
service volume services.db.volumes.[0] is missing a mount target
```

### ❌ Incorrect Configuration

```yaml
volumes:
  - myvol
```

### ✅ Correct Configuration

```yaml
volumes:
  - myvol:/var/lib/mysql
```

The correct format is:

```text
volume-name:container-path
```

After correcting the volume configuration, the Docker Compose services started successfully.

---

# 🔧 WordPress Cannot Connect to MySQL

First check:

```bash
docker compose ps
```

Make sure both containers are running.

Check MySQL logs:

```bash
docker compose logs db
```

Check WordPress logs:

```bash
docker compose logs myweb
```

Make sure WordPress uses:

```yaml
WORDPRESS_DB_HOST: db
```

And the MySQL service is:

```yaml
db:
```

---

# 🔐 Security Note

This project uses a simple password for learning purposes:

```text
MYSQL_ROOT_PASSWORD: root
```

and:

```text
WORDPRESS_DB_PASSWORD: root
```

For production environments, use:

* Strong passwords
* Docker Secrets
* Environment variables
* AWS Secrets Manager
* Kubernetes Secrets

Never use simple credentials like `root` in production.

---

# 🎯 Project Outcome

Successfully containerized a WordPress application using Docker and Docker Compose.

The final architecture consists of:

```text
                  ┌─────────────────┐
                  │      User       │
                  │    Browser      │
                  └────────┬────────┘
                           │
                       HTTP :80
                           │
                           ▼
                ┌─────────────────────┐
                │ WordPress Container │
                │                     │
                │ Image: wordpress    │
                │ Port: 80            │
                └──────────┬──────────┘
                           │
                     MySQL Connection
                           │
                           ▼
                ┌─────────────────────┐
                │   MySQL Container   │
                │                     │
                │ Image: mysql        │
                │ DB: wordpressdb     │
                └──────────┬──────────┘
                           │
                           ▼
                ┌─────────────────────┐
                │   Docker Volume     │
                │      myvol          │
                │   /var/lib/mysql    │
                └─────────────────────┘
```

---

# 📚 What I Learned

Through this project, I learned:

* Docker containerization
* Docker images
* Docker containers
* Docker Compose
* Multi-container applications
* WordPress deployment
* MySQL container deployment
* Docker networking
* Docker named volumes
* Persistent database storage
* Port mapping
* Environment variables
* Container troubleshooting

---

# 📸 Project Screenshots

## 1. Docker Compose Configuration

![Docker Compose Configuration](images/Screenshot%20(681).png)

---

## 2. Docker Compose Containers Running

![Docker Compose Up](images/Screenshot%20(682).png)

## Output
![](./images/Screenshot%20(683).png)
---

# 👨‍💻 Author

**Sanket Gadade**

Cloud & DevOps Engineering

---

## ⭐ Project

**Containerizing WordPress Application Using Docker**

### Technologies

```text
Docker
Docker Compose
WordPress
MySQL
Linux
```
