[Fastify](https://fastify.dev/) is a modern web framework for Node.js designed for speed and low overhead. It is schema-driven, highly extensible, and built for performance, perfect for real-time or game-centric applications. This backend utilizes Fastify to power the website's API, manage persistent data with **Prisma**, and support **WebSocket communication** for real-time gameplay. The architecture emphasizes **modularity**, **type safety**, and **clean separation of concerns**, enabling both scalability and maintainability.

---

Our backend is organized into clear functional areas: API routes, controllers, services, validation, and WebSocket logic.

## Server Entry Point (`server.ts`)

Starts the Fastify instance and listens for incoming HTTP/WebSocket connections.

```ts
// --- File: src/server.ts ---

import { app } from './app';

app.listen({ port: 3000, host: '0.0.0.0' }, (err, address) => {
  if (err) {
    app.log.error(err);
    process.exit(1);
  }
  app.log.info(`Server listening at ${address}`);
});

```

## Fastify App Setup (app.ts)

Configures Fastify instance, registers routes, plugins, and hooks.

```ts
// --- File: src/app.ts ---

const app = fastify({
  logger: true,
  ajv: {
    customOptions: {
      removeAdditional: false,
    },
  },
});

app.register(multipart);
// ... register other plugins

app.addHook('onReady', updateSessionExpiration);
app.addHook('preHandler', setLastActiveAt);

app.register(userRoutes, { prefix: '/users' });
// ... register other routes

export default app;

```
## Prisma ORM integration 

Whenever the backend needs to communicate with the database, it uses a single [Prisma](https://www.prisma.io/docs) client instance (which was extended in this project to always hash user passwords before storing them).

```ts
// --- File: src/utils/prisma.ts ---

export const prisma = new PrismaClient().$extends(userExtension);

```

```ts
// --- File: src/utils/prismaExtensions.ts ---

export const userExtension = Prisma.defineExtension({
  query: {
    user: {
      create: async ({ args, query }) => {
        const { hash, salt } = hashPassword(args.data.hashedPassword);
        args.data.hashedPassword = hash;
        args.data.salt = salt;
        args.data.leaderboard = { create: {} };
        return query(args);
      },
    },
  },
});

```

Prisma’s API design makes it easy to include or exclude fields explicitly. Moreover, it protects against SQL injections by parameterizing all queries.

```ts
// --- File: src/api/controllers/user.controller.ts ---

const user = await prisma.user.findUniqueOrThrow({
    where: { id: request.params.id },
    select: { username: true, lastActiveAt: true, avatarUrl: true, sessionExpiresAt: true },
  });
```

# API Request Lifecycle (User Example)

Let’s trace a `POST /users` call from route to database:

## 1. Route Definition
This function registers a `POST /` route (relative to its prefix, e.g., `/users`) on the Fastify instance. It connects three key pieces:
- schema: Used by Fastify for automatic validation and serialization of incoming requests (from `createUserSchema`).
- preValidation: A hook that runs before the main handler, used for custom checks like verifying if a password is valid (`userCreateValidation`).
- handler: The controller function that handles the request (`createUser`).

```ts
// --- File: src/api/routes/user.routes.ts ---
export async function userRoutes(fastify: FastifyInstance) {
  fastify.post('/', { schema: createUserSchema, preValidation: userCreateValidation }, createUser);
}

```

## 2. Schema & Validation

This schema ensures all required fields are present and properly formatted, with length constraints and no additional properties allowed.

```ts
// --- File: src/api/schemas/user.schema.ts ---

export const createUserSchema = {
  body: {
    type: 'object',
    required: ['email', 'username', 'password', 'repeatPassword'],
    properties: {
      email: { type: 'string', format: 'email', maxLength: LEN_EMAIL },
      username: { type: 'string', minLength: 3, maxLength: LEN_USERNAME },
      password: { type: 'string', minLength: 6, maxLength: LEN_PASSWORD },
      repeatPassword: { type: 'string', minLength: 6, maxLength: LEN_PASSWORD },
    },
    additionalProperties: false,
  },
};

```
The `userCreateValidation` function performs additional validation on the user creation request, checking for invalid characters in the username, proper email format, strong password rules, and matching passwords.

```ts
// --- File: src/api/validation/users.validation.ts ---

export async function userCreateValidation(
  request: FastifyRequest<{ Body: UserCreate }>,
  reply: FastifyReply,
) {
  const { password, repeatPassword, username, email } = request.body;
  if (hasInvalidChars(username))
    return reply.code(400).send({ message: `username cannot have invalid characters` });
  if (!isValidEmail(email)) return reply.code(400).send({ message: `Invalid email format` });
  if (!isPasswordValid(password))
    return reply.code(400).send({
      message: `Password must include an uppercase letter, a lowercase letter, and a number`,
    });
  if (password !== repeatPassword) reply.code(400).send({ message: 'Passwords do not match' });
}

```

## 3. Controller
If the request passes the validation phase, it gets handled by the controller function.

```ts
// --- File: src/api/controllers/user.controller.ts ---

export async function createUser(
  request: FastifyRequest<{ Body: UserCreate }>,
  reply: FastifyReply,
) {
  const user = await prisma.user.create({
    data: {
      username: request.body.username,
      email: request.body.email,
      hashedPassword: request.body.password,
    },
    select: { username: true, email: true },
  });
  reply.send(user);
}

```

**NOTE**: To keep controller functions small and focused, some of them delegate complex logic to **service functions**. This separation is not applied universally, only when the logic warrants reuse or abstraction.
**Example**:
The `getUserStats` controller calls a service `getUserGlobalStats` to retrieve the user's stats from the database:

```ts
// --- File: src/api/controllers/user.controler.ts ---

export async function getUserStats(
  request: FastifyRequest<{ Params: IParams }>,
  reply: FastifyReply,
) {
  const userMatches = await prisma.match.findMany({
    where: { OR: [{ user1Id: request.params.id }, { user2Id: request.params.id }] },
  });

  reply.send({ stats: await getUserGlobalStats(userMatches, request.params.id) });
}

```
```ts
// --- File: src/api/services/user.services.ts ---

export async function getUserGlobalStats(matches: Match[], userId: string) {
  const totalMatches = matches.length;
  const wins = matches.filter((match) => match.winnerId === userId).length;
  const losses = totalMatches - wins;

  return {
    totalMatches,
    wins,
    losses,
    winRate: parseFloat(((wins / totalMatches) * 100).toFixed(2)) || 0,
    points: await getUserScore(userId),
    rank: await getUserRank(userId),
    tournaments: await getWonTournaments(userId),
  };
}

```

# Authentication

All protected routes use a Fastify [plugin](https://github.com/fastify/fastify-jwt) that parses and validates a JWT.

```ts
// --- File: src/api/middlewares/auth.ts ---

fastify.decorate(
    'jwtAuth',
    async function (request: FastifyRequest, reply: FastifyReply): Promise<void> {
      try {
        const token = request.cookies.access_token;
        if (!token) return reply.status(401).send({ message: 'Authentication required' });
        await request.jwtVerify();
        const { id, sessionId } = request.user;
        const user = await prisma.user.findUnique({
          where: { id: id },
        });
        if (
          !user ||
          user.sessionToken !== sessionId ||
          !user.sessionExpiresAt ||
          user.sessionExpiresAt < new Date()
        ) {
          reply.clearCookie('access_token');
          return reply.status(401).send({ message: 'Session invalid or expired' });
        }
      } catch (err) {
        reply.send(err);
      }
    },
  );

```

# Error handling

A **central error handler** is registered in `app.ts` to ensure consistent API responses.

```ts
// --- File: src/app.ts ---

app.setErrorHandler((error, request, reply) => {
  handleError(error, request, reply);
});

```

```ts
// --- File: src/utils/errorHandler.ts ---

export function handleError(error: unknown, request: FastifyRequest, reply: FastifyReply) {
  reply.log.error(error);
  if (error instanceof Prisma.PrismaClientKnownRequestError) {
    error.message = error.message.split('\n').pop()?.trim() || 'An unexpected error occurred';
    if (error.code === 'P2025') {
      return reply.status(404).send(error);
    }
    return reply.status(400).send(error);
  }
  if (error instanceof Prisma.PrismaClientValidationError) {
    error.message = error.message.split('\n').pop()?.trim() || 'An unexpected error occurred';
    return reply.status(400).send(error);
  }
  if (error instanceof TypeError) return reply.status(400).send(error);
  if (error instanceof Prisma.PrismaClientUnknownRequestError) {
    error.message = 'There was an unexpected problem with the database';
    return reply.status(500).send(error);
  }
  return reply.status(500).send(error);
}

```

# WebSocket Real-Time Logic

This WebSocket system powers **real-time communication for remote multiplayer games**. All related logic lives in `src/ws/`, fully decoupled from HTTP routes. This modular design separates real-time gameplay interactions (e.g., movement, joining, power-ups) from traditional RESTful APIs.

## 1. Route Definition

WebSocket endpoints are defined in `src/ws/websocket.routes.ts`. Each route represents a communication channel for either single matches or tournaments.

```ts
// --- File: src/ws/websocket.routes.ts ---

export async function WSRoutes(fastify: FastifyInstance) {
  fastify.get('/ws', { websocket: true, onRequest: [fastify.jwtAuth] }, handleSocketConnection);
  fastify.get('/ws/tournament', { websocket: true, onRequest: [fastify.jwtAuth] }, handleSocketConnectionTournament);
}

```
- The `onRequest` hook enforces authentication before establishing a socket connection.
- Single-match and tournament logic are handled by separate handlers to isolate gameplay types.

## 2. Socket Event Handling

The connection handler sets up listeners for incoming messages and disconnections. It also includes a basic keep-alive mechanism to close inactive sockets.

```ts
// --- File: src/ws/handlers/remoteGameRouter.ts ---

export async function handleSocketConnection(socket: WebSocket, request: FastifyRequest) {
  let clientLastActive = Date.now() / 1000;
  const keepAlive = setInterval(() => {
    const currentTime = Date.now() / 1000;
    if (currentTime - clientLastActive > 30) closeSocket(socket);
  }, 15000); // every 15 seconds

  socket.on('message', async (message) => {
    clientLastActive = Date.now() / 1000;
    try {
      await messageTypeHandler(JSON.parse(message.toString()), socket, request.user.id);
    } catch (err) {
      console.error('Error handling message:', err);
    }
  });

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
}

```
> **Keep-alive** logic ensures inactive clients are disconnected after 30 seconds of silence.

## 3. Message Routing

Incoming messages are parsed and routed based on their `type` field using the `messageTypeHandler` function. This acts as a dispatcher that maps message types to their corresponding handlers.

```ts
// --- File: src/ws/handlers/remoteGameRouter.ts ---

async function messageTypeHandler(message: ClientMessage, socket: WebSocket, userId: string) {
  switch (message.type) {
    case 'join_game': {
      await joinGameHandler(socket, userId, message.playerSettings);
      break;
    }
    case 'movement': {
      movementHandler(socket, message.direction);
      break;
    }
    case 'power_up': {
      await powerUpHandler(socket);
      break;
    }
  }
}

```
