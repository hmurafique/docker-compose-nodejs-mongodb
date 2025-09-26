# 🚀 Node.js + MongoDB with Docker Compose

This project demonstrates how to set up a **Node.js application** connected to a **MongoDB database** using **Docker Compose**. With this setup, you can easily build, run, and manage both the Node.js app and MongoDB database in containers.

---

## 📁 Project Structure
```bash
node-app/
├── Dockerfile
├── docker-compose.yml
├── server.js
├── package.json
└── README.md
```

---

## 💡 Features

- **Node.js application** running on **Express**
- **MongoDB** database container
- **Docker Compose** to manage both containers
- Ports exposed:  
  - **Node.js app** on port `3000`
  - MongoDB service runs internally, accessible by the app

---

## 🛠️ Getting Started

### 1. Clone the Repository
```bash

git clone https://github.com/your-username/your-repo.git

cd your-repo

### 2. Build and Run the Containers
Build and start both the Node.js app and MongoDB:

docker-compose up --build

This will build the Docker images and start both containers: Node.js and MongoDB.

### 3. Access the Application
Once the containers are up and running, you can access your Node.js app by visiting the following URL:

Local: http://localhost:3000

AWS EC2 (Remote): http://<your-ec2-ip>:3000

You should see the message:

Hello from Node.js and MongoDB with Docker Compose!

🔧 MongoDB Setup
The MongoDB service runs inside a container named mongo. The Node.js app connects to the MongoDB service using the following connection string:

mongodb://mongo:27017/mydb

This means the Node.js app connects to a MongoDB container named mongo on the default port (27017).

🧪 Testing MongoDB Connectivity
You can test the MongoDB shell by running:

docker-compose exec mongo mongo

This will launch the MongoDB shell inside the container. You can use this to interact with the database if needed.





