Our application implements a robust real-time multiplayer gaming system using WebSockets, supporting both individual matches and tournament-style gameplay. The architecture is built around three core management systems that provide scalability, reliability, and clean separation of concerns.

## Core Architecture Components

### 1. Player Management System

The `PlayerManager` provides a centralized mapping system between players and their WebSocket connections, enabling efficient message routing and connection tracking.

```ts
// --- File: src/ws/managers/playerManager.ts ---

class PlayerManager {
  private playerToSocket: Map<string, WebSocket> = new Map();
  private socketToPlayer: Map<WebSocket, string> = new Map();

  register(playerId: string, socket: WebSocket) {
    this.playerToSocket.set(playerId, socket);
    this.socketToPlayer.set(socket, playerId);
  }
}
```

**Key Benefits:**
- **Bidirectional Lookup**: Fast O(1) lookups from player ID to socket and vice versa
- **Connection State Management**: Centralized tracking of player connectivity
- **Clean Abstractions**: Decouples player identity from WebSocket implementation details

### 2. Game Session Management

The `GameSessionManager` handles the lifecycle of individual game matches with matchmaking and session isolation.

```ts
// --- File: src/ws/managers/gameSessionManager.ts ---

public async attributePlayerToSession(ws: WebSocket, settings: leanGameSettings) {
  const { playerID } = settings;
  if (!(await this.foundSession(ws, settings))) {
    await this.createSession(ws, settings);
  }
  const session = this.getSessionByPlayerId(playerID)!;
  if (session.isFull()) await session.startGame();
}
```

**Key Benefits:**
- **Automatic Matchmaking**: Players are automatically matched to available sessions or new ones are created
- **Game Type Segregation**: Separate session pools for different game modes (`Classic Pong`, `Crazy Pong`)
- **Alias Conflict Resolution**: Automatic handling of duplicate player names
- **Resource Management**: Automatic cleanup of empty sessions

### 3. Tournament Management System

The `TournamentManager` orchestrates complex multi-round tournaments with bracket progression and state management.

```ts
// --- File: src/ws/managers/tournamentManager.ts ---

private async createTournament(ws: WebSocket, settings: leanGameSettings) {
  const newTournament = new Tournament(settings.gameType);
  await newTournament.setPlayer(ws, settings);
  this.getTournaments(settings.gameType).push(newTournament);
  this.playerTournaments.set(settings.playerID, newTournament);
}
```

```ts
// --- File: src/ws/tournament.ts ---

private async checkIfAllWinnersReady() {
  const availableWinners = this.roundWinners.filter((p) => !p.isDisconnected);
  const allReady = availableWinners.every((winner) => {
    const player = this.players.find((p) => p.id === winner.id);
    return player?.readyForNextRound;
  });

  if (allReady && !this.roundStarting) {
    await this.startRound();
  }
}
```

**Key Benefits:**
- **Tournament Progression**: Automatic advancement through quarter-finals, semi-finals, and finals
- **Disconnection Handling**: Graceful handling of player dropouts with automatic forfeits
- **Blockchain Integration**: Secure score recording and tournament validation
- **Synchronization**: Ensures all players are ready before advancing rounds

## Routing Architecture

The WebSocket system uses dedicated routes for different game modes, ensuring proper separation and validation:

```ts
// --- File: src/ws/websocket.routes.ts ---

export async function WSRoutes(fastify: FastifyInstance) {
  fastify.get('/ws', { websocket: true, onRequest: [fastify.jwtAuth] }, handleSocketConnection);
  fastify.get('/ws/tournament', { websocket: true, onRequest: [fastify.jwtAuth] }, handleSocketConnectionTournament);
}
```

**Security Features:**
- **JWT Authentication**: All WebSocket connections require valid JWT tokens
- **Route Validation**: Players cannot join tournaments through regular game routes and vice versa
- **Settings Validation**: Comprehensive validation of game settings and player data

## Message Handling System

The architecture implements a clean message routing system with type-safe message handling:

```ts
// --- File: src/ws/handlers/remoteGameRouter.ts ---

async function messageTypeHandler(message: ClientMessage, socket: WebSocket, userId: string) {
  switch (message.type) {
    case 'join_game':
      await joinGameHandler(socket, userId, message.playerSettings);
      break;
    case 'movement':
      movementHandler(socket, message.direction);
      break;
    case 'power_up':
      await powerUpHandler(socket);
      break;
  }
}
```

**Message Types Supported:**
- `join_game`: Player session initialization
- `movement`: Real-time player input
- `power_up`: Special ability activation
- `ready_for_next_game`: Tournament round progression

## Connection Management

### Heartbeat System
The application implements a robust heartbeat mechanism to handle inactive connections:

```ts
// --- File: src/ws/handlers/remoteGameRouter.ts ---

let clientLastActive = Date.now() / 1000;
const keepAlive = setInterval(() => {
  const currentTime = Date.now() / 1000;
  if (currentTime - clientLastActive > 30) {
    console.log('Client inactive for too long. Disconnecting...');
    closeSocket(socket);
  }
}, 15000);
```

### Graceful Disconnection Handling
The system provides comprehensive cleanup when players disconnect:

```ts
// --- File: src/ws/handlers/remoteGameRouter.ts ---

socket.on('close', async () => {
  try {
    const playerId = playerManager.getPlayerId(socket);
    if (!playerId) return;
    await sessionManager.removePlayerSessionManager(playerId);
    playerManager.unregister(socket);
  } catch (err) {
    console.error('Error closing socket:', err);
  }
  clearInterval(keepAlive);
});
```

## Advanced Features

### 1. Blockchain Integration
Tournament scores are automatically recorded on the blockchain for transparency:

```ts
// --- File: src/ws/tournament.ts ---

public async updateSessionScore(round: number, winner: string, data: BlockchainScoreData) {
  await this.addWinnerScore(winner, round);
  // Blockchain transaction with mutex for thread safety
  const release = await blockchainMutex.acquire();
  try {
    const tx = await contractSigner.saveScoreAndAddWinner(/* ... */);
    await tx.wait();
  } finally {
    release();
  }
}
```

### 2. Real-time Game State Broadcasting
All players receive synchronized game updates:

```ts
// --- File: src/ws/gameSession.ts ---

broadcastMessage(message: string) {
  this.players.forEach((player) => {
    if (player.socket.readyState === WebSocket.OPEN) {
      player.socket.send(message);
    }
  });
}
```

## Design Advantages

### Scalability
- **Modular Architecture**: Clear separation between player management, sessions, and tournaments
- **Efficient Data Structures**: Maps and Sets for O(1) lookups
- **Resource Cleanup**: Automatic cleanup of ended games and tournaments

### Reliability
- **Error Handling**: Comprehensive try-catch blocks and graceful error recovery
- **Connection Resilience**: Heartbeat monitoring and reconnection support
- **State Consistency**: Mutex locks for blockchain operations and tournament state changes

### Maintainability
- **Type Safety**: Full TypeScript implementation with strict typing
- **Single Responsibility**: Each manager class handles one specific concern
- **Clean APIs**: Well-defined interfaces between components

### User Experience
- **Real-time Interaction**: Sub-20ms game loop for smooth gameplay
- **Automatic Matchmaking**: Players are matched instantly without manual intervention
- **Tournament Progression**: Seamless advancement through tournament rounds
- **Disconnection Tolerance**: Games continue even if players temporarily disconnect

This WebSocket architecture provides a robust foundation for real-time multiplayer gaming with excellent scalability and user experience characteristics.