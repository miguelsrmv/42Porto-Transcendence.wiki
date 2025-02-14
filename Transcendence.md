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
- The repository structure can be read at the repos' home README.md file.

## How It Works
1. **Users sign in** using Google authentication and optionally enable 2FA, or as guests.
2. **Matchmaking pairs players** for a Pong game.
3. **Game results are stored** in a database and optionally recorded on the blockchain.
4. **Users can track their stats** and view leaderboards.
Note: Games can be played locally, remotely, as single games or as parts of tournaments.

## Other plans:
- JWT for user authentication.
- Enhancing matchmaking with ranking/elo system.
- Displaying user stats.
- Solidity smart contracts for storing game results, player rankings, etc.
- Improving game customization (skins, themes, power-ups, etc.).

For detailed documentation, refer to individual sections in this wiki!
