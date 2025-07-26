A central architectural decision in any multiplayer game is determining **where the "truth" of the game state lives**. Does the client's machine run the simulation, or does a central server dictate what happens? Our project implements both models, each tailored to a specific use case: a client-side simulation for **Local Play** and a server-authoritative model for **Remote Play**.

This page explores the design, benefits, and drawbacks of each approach.

## 1. Local Play: The Client as the Single Source of Truth

For a "couch co-op" experience where two players use the same machine, running the entire game simulation in the browser is the most efficient and responsive solution.

### How It Works

In our local game mode, the client's browser is fully in charge. It handles:
*   **The Game Loop**: A `requestAnimationFrame` loop continuously updates and renders the game.
*   **Physics and Collision**: Calculates ball movement, wall bounces, and paddle collisions.
*   **Input Handling**: Directly translates keyboard presses into paddle movement.
*   **Game Rules**: Manages scoring, power-ups, and win/loss conditions.

The main game loop, located in `features/game/localGameApp/game.ts`, is the heart of this model. It's a classic example of a self-contained game engine running entirely client-side.

```typescript
// --- File: features/game/localGameApp/game.ts ---

async function updateGameArea(currentTime: number) {
  // ... calculates delta time ...

  // Handle player input
  handleInput(leftPlayer, rightPlayer, myGameArea.state);

  // Update object positions
  leftPaddle.update(dt);
  rightPaddle.update(dt);
  ball.move(dt);

  // Check for game events
  checkWallCollision(ball, myGameArea);
  checkPaddleCollision(ball, leftPaddle, rightPaddle);
  await checkGoal(leftPlayer, rightPlayer, myGameArea, ...);

  // Render everything to the canvas
  if (myGameArea.context) {
    leftPaddle.draw(myGameArea.context);
    rightPaddle.draw(myGameArea.context);
    ball.draw(myGameArea.context);
  }

  requestAnimationFrame(updateGameArea);
}
```

The collision logic is also handled entirely on the client.

```typescript
// --- File: features/game/localGameApp/collisions.ts ---

export function checkPaddleCollision(ball: Ball, leftPaddle: Paddle, rightPaddle: Paddle): void {
  if (
    // Left paddle collision
    crossedPaddleHorizontally(ball, leftPaddle) &&
    isWithinPaddleHeight(ball, leftPaddle)
  ) {
    // Adjustment to prevent sticking to paddle
    ball.bounceHorizontal(leftPaddle);
    // ...
  }
  // ... right paddle collision logic ...
}
```

### Benefits of the Client-Side Model
-   **Zero Latency**: Since there is no network communication, player input is registered and rendered instantly. This provides the most responsive and satisfying gameplay experience possible.
-   **Simplicity**: The entire game logic is self-contained within the browser. There is no need for a complex real-time server backend for this mode.
-   **Offline Capability**: Local games can be played without an internet connection.

### The Major Drawback: Susceptibility to Cheating
The client has complete control over the game's code and memory. A technically savvy user can open the browser's developer tools and manipulate the game state at will. For example, they could execute `leftPlayer.increaseScore();` in the console to give themselves a point.

For local play, this is an acceptable risk. The players are in the same room, and social rules prevent cheating. However, this model is completely unsuitable for competitive remote play.

---

## 2. Remote Play: The Server as the Authoritative Source of Truth

When players are competing over the internet, we cannot trust the client. To ensure a fair and secure game, the **server must be the ultimate authority**.

### How It Works

In our remote game mode, the client's role is drastically reduced. It becomes a "dumb terminal" that only performs two tasks:
1.  **Sending User Input**: It captures keyboard events and sends simple, abstract messages to the server via WebSocket (e.g., `{ "type": "movement", "direction": "up" }`).
2.  **Rendering Server State**: It listens for `game_state` messages from the server and draws the game exactly as described, without running any of its own simulation.

The client **does not** calculate physics, collisions, or score. It simply renders what the server tells it to.

```typescript
// --- File: features/game/remoteGameApp/remoteGame.ts ---

function addKeyEventListeners(gameType: gameType): void {
  const keyDownHandler = (e: KeyboardEvent) => {
    // ...
    if (e.key == 'ArrowUp') {
      // DON'T move the paddle directly.
      // DO send a message to the server about the player's intent.
      webSocket.send(JSON.stringify({ type: 'movement', direction: 'up' }));
    }
    // ...
  };
  window.addEventListener('keydown', keyDownHandler);
}

// Listen for messages from the server
webSocket.onmessage = (event) => {
  const messageData = JSON.parse(event.data);
  
  if (messageData.type === 'game_state' && gameIsRunning) {
    // When a state update arrives, render it.
    renderGame(messageData);
  }
  // ...
};
```

The rendering logic in `renderGame.ts` is passive. It takes the coordinates and properties from the server's message and draws them directly to the canvas.

```typescript
// --- File: features/game/remoteGameApp/renderGame.ts ---

export function renderGame(messageData: any): void {
  myGameArea.clear();
  // The 'state' object comes directly from the server's WebSocket message.
  drawBoard(myGameArea.context as CanvasRenderingContext2D, messageData.state as GameState);
  // ... draw power bars, trigger animations, etc. based on server data
}

function drawPaddle(ctx: CanvasRenderingContext2D, paddle: Paddle) {
  // Simply draw the paddle at the x/y coordinates given by the server.
  if (paddle.isVisible) {
    ctx.fillStyle = paddle.color;
    ctx.fillRect(paddle.x, paddle.y, paddle.width, paddle.height);
  }
}
```

### Benefits of the Server-Authoritative Model
-   **Cheat Prevention**: This is the primary reason for this model. Since the server runs the simulation, a player cannot manipulate their local game files to change the score, ball speed, or paddle size. All ranked and competitive play **must** use this model.
-   **Consistency**: All players see the same game state as determined by the server, preventing desynchronization issues where one player sees a different outcome than another.

### The Major Drawback: Network Latency
Every action—from moving a paddle to the ball bouncing—must make a round trip to the server.
1.  Player A presses 'W'.
2.  Message sent to the server.
3.  Server updates the game state.
4.  Server broadcasts the new state to Player A and Player B.
5.  Player A sees their paddle move.

This delay, known as latency or "ping," can make the game feel less responsive. Advanced techniques like **client-side prediction** and **server reconciliation** (which are outside the scope of this project) can mitigate this, but the fundamental trade-off remains.

## Conclusion

Our project strategically employs two different state management models, demonstrating a key principle of game development: **choose the right architecture for the job**.

-   For **Local Play**, we prioritize **instantaneous responsiveness** by making the client authoritative, accepting the risk of cheating in a non-competitive environment.
-   For **Remote Play**, we prioritize **fairness and security** by making the server authoritative, ensuring the integrity of the game at the cost of being subject to network latency.