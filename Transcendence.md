# Project Overview

## Introduction
**ft_transcendence** is a full-stack web application that allows users to play Pong online against each other. It features authentication via Google Sign-In and Two-Factor Authentication (2FA), a matchmaking system, and a blockchain-based score storage using Avalanche and Solidity.

## Goals & Features
- **Multiplayer Pong Game**: Real-time gameplay with matchmaking.
- **User Authentication**: Google Sign-In and 2FA.
- **Secure Session Management**: JWT-based authentication.
- **Blockchain Integration**: Storing game-related data using Avalanche & Solidity.
- **Containerized Deployment**: Docker-based infrastructure for easy deployment.
- **Scalable & Modular Architecture**: Designed to be extendable and easy to maintain.

## Tech Stack
- **Frontend**: TypeScript, TailwindCSS, Nginx (serving SPA).
- **Backend**: Node.js, Fastify.
- **Database**: SQLite.
- **Blockchain**: Avalanche, Solidity.
- **Containerization**: Docker & Docker Compose.

## Repository Structure
### Root Directory

- `Makefile`: Contains build automation rules and commands for the project
- `en.subject.pdf`: Project requirements and specifications document
- `srcs/`: Source code and infrastructure configurations
- `assets/`: Static resources, media files, and other project assets
- `docs/`: Comprehensive project documentation

### Documentation Structure (`docs/`)

#### API Documentation (`docs/api/`)
- API specifications
- Endpoint documentation
- Request/response examples
- Authentication details

#### Architecture (`docs/architecture/`)
- System design documents
- Infrastructure diagrams

#### Contributing Guidelines (`docs/contributing/`)
- Development workflow
- Code style guides
- Pull request procedures
- Best practices

#### Documentation Assets (`docs/images/`)
- Images used in documentation
- Diagrams
- Screenshots

#### Logs (`docs/logs/`)
- Team meeting minutes
- Decision records
- Issue tracking logs
- Important discussions and decisions

### Source Code Structure (`srcs/`)

#### Requirements (`srcs/requirements/`)
Contains Dockerfiles and configurations for different services

##### Backend (`backend/`)
- Backend service Dockerfile
- Application server configuration

##### Blockchain (`blockchain/`)
- Blockchain service Dockerfile
- Blockchain node configuration

##### Database (`database/`)
- Database service Dockerfile
- Database initialization scripts

##### Server (`server/`)
- Web server Dockerfile
- Server configuration files

##### Root Level (`srcs/requirements/`)
- `docker-compose.yml`: Defines and configures all services
