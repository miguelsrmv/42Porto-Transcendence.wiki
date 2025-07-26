**ft_transcendence** is a full-stack web application that allows users to play Pong online against each other. It features authentication and Two-Factor Authentication (2FA), a matchmaking system, and a blockchain-based score storage using Avalanche and Solidity.

# Goals & Features

- **Multiplayer Pong Game**: Real-time gameplay with matchmaking.
- **User Authentication**: With 2FA as an option.
- **Secure Session Management**: JWT-based authentication.
- **Blockchain Integration**: Storing game-related data using Avalanche & Solidity.
- **Containerized Deployment**: Docker-based infrastructure for easy deployment.
- **Scalable & Modular Architecture**: Designed to be extendable and easy to maintain.
- **Local and Remote Gameplay**: Client-authorative for local, non-ranked games, Server-authorative for remote games.

# Tech Stack

- **Frontend**: TypeScript, TailwindCSS, Nginx (serving SPA).
- **Backend**: Node.js, Fastify.
- **Database**: SQLite.
- **Blockchain**: Avalanche, Solidity.
- **Containerization**: Docker & Docker Compose.

# Repository Structure

## Root Directory

- `Makefile`: Contains build automation rules and commands for the project
- `en.subject.pdf`: Project requirements and specifications document
- `srcs/`: Source code and infrastructure configurations
- `docs/`: Comprehensive project documentation

## Documentation Structure (`docs/`)

### API Documentation (`docs/api/`)
- API specifications
- Endpoint documentation
- Request/response examples
- Authentication details

### Architecture (`docs/architecture/`)
- System design documents
- Infrastructure diagrams

### Assets (`docs/assets/`)
- Images used in documentation
- Videos used in README file

### Scripts (`docs/scripts/`)
- Scripts for testing

## Source Code Structure (`srcs/`)

### Requirements (`srcs/requirements/`)
Contains Dockerfiles and configurations for different services

#### Backend (`backend/`)
- Backend service Dockerfile
- Application server configuration

#### Blockchain (`blockchain/`)
- Blockchain service Dockerfile
- Blockchain node configuration

#### Database (`database/`)
- Database service Dockerfile
- Database initialization scripts

#### Frontend (`frontend/`)
- Compilation container
- Web server Dockerfile
- Server configuration files

#### Root Level (`srcs/requirements/`)
- `docker-compose.yml`: Defines and configures all services


# How It Works

1. **Users sign in** using Google authentication and optionally enable 2FA, or as guests.
2. **Matchmaking pairs players** for a Pong game.
3. **Game results are stored** in a database and optionally recorded on the blockchain.
4. **Users can track their stats** and view leaderboards.
Note: Games can be played locally, remotely, as single games or as parts of tournaments.

For detailed documentation, refer to individual sections in this wiki!
