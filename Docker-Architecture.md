This page provides an overview of the **Dockerized architecture** of ft_transcendence. Our infrastructure consists of multiple containers, each serving a distinct role within the application. Below is a diagram representing the architecture:

![Docker Infrastructure](https://github.com/miguelsrmv/42Porto-Transcendence/blob/main/docs/architecture/Docker_infrastructure.png?raw=true)

# Network Infrastructure

The infrastructure is divided into two main networks:

1. **Internal Transcendence Network**  
   - Contains the **Backend**, **Database**, and **Frontend** containers.  
   - Ensures **secure communication** between internal services, with no ports open to the outside.

2. **Public Transcendence Network**  
   - Exposes the **Server (Frontend)** to the **Internet**.  
   - Handles **user interactions** and forwards requests to the Backend.  

---

# Container Breakdown

## 1. **Server Container (Frontend)**

- **Tech Stack:** Nginx, TypeScript, Tailwind  
- **Network:** Public Transcendence Network  & Internal Transcendence Network
- **Responsibilities:**
  - Serves the **Single Page Application (SPA)**.
  - Handles **static assets** and frontend routing.
  - Connects to the **Backend** for API requests.
  - Acts as a reverse proxy to route traffic properly.
  - Ensures SSL/TLS protocols, as well as XSS/SSL injection defenses.

---

## 2. **Backend Container**

- **Tech Stack:** Node.js, Fastify  
- **Network:** Internal Transcendence Network  
- **Responsibilities:**
  - Manages **user authentication** (2FA, JWT).
  - Handles **remote game logic** and matchmaking.
  - Communicates with **Database** for storing user data.
  - Interfaces with the **Avalanche Network** for on-chain data storage.

---

## 3. **Blockchain Container**

- **Tech Stack:** Avalanche, Solidity   
- **Responsibilities:**
  - Manages **smart contracts** for secure, tamper-proof game records.
  - Ensures **transparency** in game results and rewards.

---

# Volumes for Data Persistence

- **DB Volume** → Stores SQLite database files.
- **Avatar Volume** → Stores user avatars.

---

# Summary

The **Dockerized infrastructure** ensures:

- **Scalability**: Each component is in an isolated container.  
- **Security**: Internal communication is protected.  
- **Persistence**: Data is stored in mounted volumes.  

This structure allows the application to handle authentication, gameplay, and blockchain interactions efficiently.
