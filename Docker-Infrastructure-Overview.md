This page provides an overview of the **Dockerized architecture** of ft_transcendence. Our infrastructure consists of multiple containers, each serving a distinct role within the application. Below is a diagram representing the architecture:

![Docker Infrastructure](https://github.com/miguelsrmv/42Porto-Transcendence/blob/main/docs/architecture/Docker_infrastructure.png?raw=true)

# Architecture Overview

The infrastructure is divided into two main networks:

1. **Internal Transcendence Network**  
   - Contains the **Backend**, **Database**, and **Blockchain** containers.  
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

---

## 2. **Backend Container**
   - **Tech Stack:** Node.js, Fastify  
   - **Network:** Internal Transcendence Network  
   - **Responsibilities:**
     - Manages **user authentication** (Google Sign-In, 2FA, JWT).
     - Handles **game logic** and matchmaking.
     - Communicates with **Database** for storing user data.
     - Interfaces with the **Blockchain Container** for on-chain data storage.

---

## 3. **Database Container**
   - **Tech Stack:** SQLite  
   - **Network:** Internal Transcendence Network  
   - **Storage:** Mounted **DB Volume** for persistent data.  
   - **Responsibilities:**
     - Stores **user accounts, game history, and settings**.
     - Manages **secure access** to player data.
     - Ensures **fast retrieval** of necessary records.

---

## 4. **Blockchain Container**
   - **Tech Stack:** Avalanche, Solidity  
   - **Network:** Internal Transcendence Network  
   - **Storage:** Mounted **BC Volume** for blockchain data.  
   - **Responsibilities:**
     - Handles **decentralized game-related data** storage.
     - Manages **smart contracts** for secure, tamper-proof game records.
     - Ensures **transparency** in game results and rewards.

---

# Volumes for Data Persistence
- **DB Volume** → Stores SQLite database files.  
- **BC Volume** → Stores blockchain-related data.  

---

# Summary
The **Dockerized infrastructure** ensures:
- **Scalability**: Each component is in an isolated container.  
- **Security**: Internal communication is protected.  
- **Persistence**: Data is stored in mounted volumes.  

This structure allows the application to handle authentication, gameplay, and blockchain interactions efficiently.