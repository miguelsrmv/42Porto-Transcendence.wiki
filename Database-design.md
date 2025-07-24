This page provides an overview of the database design used in `ft_transcendence`. The database is implemented using **SQLite** and managed through **Prisma ORM**. It handles user authentication, friendships, matches, leaderboard tracking, and tournament participation.

> **Note:** Tournament metadata and scores are stored on the **blockchain**. The local database only tracks which users have joined which tournaments.

---

## Schema Diagram

Below is the current structure of the relational database:

<div class="container">
  <img width="577" height="549" alt="Database Schema" src="https://github.com/user-attachments/assets/b04f0291-60e6-4024-bf77-11c970923ef7" />  
</div>

---

## User Management

- **USER**  
  Stores user authentication and profile information. This includes login credentials, session state, 2FA configuration, and avatar customization.

  **Key fields:**
  - `email`, `username`, `hashedPassword`, `salt`
  - `avatarUrl`, `createdAt`, `lastActiveAt`
  - `sessionToken`, `sessionExpiresAt`
  - `secret2FA`, `enabled2FA`
  - Relations to friends, matches, leaderboard, and tournaments

- **FRIENDSHIP**  
  Manages user-to-user friend requests and relationships.

  **Key fields:**
  - `initiatorId`: user who sends the request
  - `recipientId`: user who receives the request
  - `status`: current state of the friendship (either `PENDING` or `ACCEPTED`)
  - `createdAt`, `updatedAt`
  
  Friendships are bidirectional and uniquely enforced via composite constraints.

---

## Tournaments & Matches

- **TOURNAMENT_PARTICIPANT**  
  Tracks user participation in blockchain-based remote tournaments. Only participation metadata is stored locally.

  **Key fields:**
  - `userId`, `tournamentId`
  - `tournamentType`: game mode selected
  - `createdAt`
  
  Uniqueness is enforced per `(tournamentId, userId)` pair.

- **MATCH**  
  Records each remote 1v1 match between two users.

  **Key fields:**
  - `user1Id`, `user2Id`: participating players
  - `user1Score`, `user2Score`
  - `user1Character`, `user2Character`
  - `user1Alias`, `user2Alias`
  - `winnerId`: optional link to the winner
  - `mode`: game mode (e.g., `CLASSIC`, `CRAZY`)
  - `createdAt`, `stats`

  Character fields use an enum (e.g., `MARIO`, `LINK`, `SONIC`).

---

## Rankings

- **LEADERBOARD**  
  Maintains user ranking and score data for performance tracking.

  **Key fields:**
  - `userId`: references `USER`, unique
  - `score`: current total points

  Each user has exactly one leaderboard entry.

---

## Enums Used

- **FriendshipStatus**
  - `PENDING`
  - `ACCEPTED`

- **GameMode**
  - `CLASSIC`
  - `CRAZY`

- **Character**
  - `NONE`, `MARIO`, `LINK`, `PIKACHU`, `SONIC`, `KIRBY`, `YOSHI`, `DK`, `MEWTWO`, `BOWSER`, `SAMUS`, `CAPFALCON`, `SNAKE`
