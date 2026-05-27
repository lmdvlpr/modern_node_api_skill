---
name: modern-node-api-skill
description: Creates a modern Node.js REST API using Fastify, TypeScript, Zod, Drizzle ORM, PostgreSQL, and Biome.js with pragmatic architecture. Use when the user wants to create a scalable API/backend project without overengineering.
---

# Create Modern Node.js API Skill

This skill creates a production-oriented backend structure optimized for:

- Solo developers
- Medium-sized APIs
- Long-term maintainability
- Fast iteration
- Low cognitive overhead
- Pragmatic architecture

The goal is:

- Keep routes focused on HTTP concerns
- Keep business logic inside services
- Keep persistence isolated
- Avoid unnecessary enterprise abstractions
- Avoid Clean Architecture ceremony
- Avoid overengineering

---

# Core Philosophy

## What we optimize for

- Simplicity
- Readability
- Maintainability
- Scalability over time
- Fast onboarding
- Minimal abstraction

---

## What we avoid

Do NOT create:

- use-case classes
- controllers
- DTO layers
- factories
- dependency injection containers
- repository interfaces unless truly necessary
- domain-driven design ceremony
- enterprise-style architecture for simple CRUDs

This project uses:

- Route handlers for HTTP
- Services for business logic
- Drizzle for persistence
- Functional composition when useful
- Simple modules

---

# Tech Stack

Always use:

- Node.js 24
- TypeScript
- Fastify
- Zod v4
- Drizzle ORM
- PostgreSQL
- Better Auth
- Biome.js
- pnpm

---

# 1. Gather Requirements

Ask the user:

- Project/API name
- Main entities/resources
- Fields for each entity
- Required CRUD operations
- Authentication requirements
- External integrations
- Business rules if any

---

# 2. Project Structure

Always generate this structure:

```txt
<project-name>/
├── src/
│   ├── index.ts
│   ├── env.ts
│   ├── db/
│   │   ├── client.ts
│   │   ├── schema.ts
│   │   └── migrations/
│   ├── lib/
│   │   ├── errors.ts
│   │   ├── auth.ts
│   │   └── utils.ts
│   ├── routes/
│   │   └── <resource>.ts
│   ├── services/
│   │   └── <resource>/
│   │       ├── create-<resource>.ts
│   │       ├── list-<resource>.ts
│   │       ├── update-<resource>.ts
│   │       └── delete-<resource>.ts
│   ├── schemas/
│   │   └── index.ts
│   └── types/
│       └── fastify.d.ts
├── drizzle.config.ts
├── biome.json
├── package.json
├── tsconfig.json
├── .env
├── .env.example
├── .gitignore
├── .npmrc
└── .nvmrc
```

---

# 3. Architectural Rules

## Routes

Routes should:

- Validate HTTP input
- Call services
- Handle HTTP status codes
- Handle request/response concerns

Routes should NOT:

- Contain business rules
- Contain database queries
- Contain complex transformations

Example:

```ts
app.post("/users", async (request, reply) => {
  const result = await createUserService(request.body)

  return reply.status(201).send(result)
})
```

---

## Services

Services should:

- Contain business logic
- Coordinate database access
- Handle validation beyond HTTP
- Handle domain rules
- Be reusable

Services should NOT:

- Know about Fastify
- Use reply/request directly
- Handle HTTP concerns

Good:

```ts
export async function createUserService(data: CreateUserInput) {
  const existingUser = await db.query.users.findFirst({
    where: eq(users.email, data.email),
  })

  if (existingUser) {
    throw new AppError("Email already exists", 409)
  }

  const passwordHash = await hash(data.password, 10)

  const [user] = await db
    .insert(users)
    .values({
      ...data,
      passwordHash,
    })
    .returning()

  return user
}
```

---

## Database Layer

Use Drizzle directly.

Do NOT create:

- Repository interfaces
- Generic repositories
- ORM wrappers
- Abstract data layers

Unless the project genuinely needs them.

Drizzle already provides:

- typed queries
- composability
- good separation

Adding repository abstractions too early usually creates unnecessary complexity.

---

# 4. package.json

Always use this structure:

```json
{
  "name": "<project-name>",
  "version": "1.0.0",
  "private": true,
  "type": "module",
  "scripts": {
    "dev": "tsx watch src/index.ts",
    "build": "tsc",
    "start": "node dist/index.js",
    "check": "biome check .",
    "lint": "biome lint .",
    "format": "biome format --write .",
    "db:generate": "drizzle-kit generate",
    "db:migrate": "drizzle-kit migrate",
    "db:studio": "drizzle-kit studio"
  },
  "engines": {
    "node": "24.x"
  },
  "packageManager": "pnpm@10.30.0",
  "dependencies": {
    "@fastify/helmet": "latest",
    "@fastify/rate-limit": "latest",
    "@fastify/cors": "11.2.0",
    "@fastify/swagger": "9.7.0",
    "@scalar/fastify-api-reference": "1.44.20",
    "dotenv": "17.3.1",
    "better-auth": "latest",
    "drizzle-orm": "latest",
    "fastify": "5.7.4",
    "fastify-type-provider-zod": "6.1.0",
    "pg": "latest",
    "zod": "4.3.6"
  },
  "devDependencies": {
    "@biomejs/biome": "latest",
    "@types/node": "24",
    "drizzle-kit": "latest",
    "pino-pretty": "13.0.0",
    "tsx": "4.21.0",
    "typescript": "5.9.3"
  }
}
```

---

# 5. tsconfig.json

```json
{
  "$schema": "https://json.schemastore.org/tsconfig",
  "compilerOptions": {
    "target": "ES2024",
    "module": "NodeNext",
    "moduleResolution": "NodeNext",
    "strict": true,
    "skipLibCheck": true,
    "outDir": "dist",
    "baseUrl": "."
  },
  "include": ["src"]
}
```

---

# 6. biome.json

```json
{
  "$schema": "https://biomejs.dev/schemas/2.4.4/schema.json",
  "vcs": {
    "enabled": false,
    "clientKind": "git",
    "useIgnoreFile": false
  },
  "files": {
    "ignoreUnknown": false
  },
  "formatter": {
    "enabled": true,
    "indentStyle": "space",
    "indentWidth": 2,
    "lineWidth": 80
  },
  "linter": {
    "enabled": true,
    "rules": {
      "recommended": true
    }
  },
  "javascript": {
    "formatter": {
      "quoteStyle": "single",
      "semicolons": "asNeeded"
    }
  },
  "assist": {
    "enabled": true,
    "actions": {
      "source": {
        "organizeImports": "on"
      }
    }
  }
}
```

---

# 7. .gitignore

```txt
node_modules
.env
.dist
coverage
.drizzle
```

---

# 8. .npmrc

```txt
engine-strict=true
```

---

# 9. .nvmrc

```txt
24
```

---

# 10. Environment Variables

## .env.example

```env
PORT=3333
DATABASE_URL=postgresql://postgres:postgres@localhost:5432/app
CORS_ORIGIN=http://localhost:3000
BETTER_AUTH_SECRET=super-secret-key-with-at-least-32-characters
BETTER_AUTH_URL=http://localhost:3333
NODE_ENV=development
```

---

# 11. src/env.ts

Always validate environment variables using Zod.

```ts
import "dotenv/config"

import z from "zod"

const envSchema = z.object({
  PORT: z.coerce.number().default(3333),
  DATABASE_URL: z.string().min(1),
  CORS_ORIGIN: z.string().url(),
  BETTER_AUTH_SECRET: z.string().min(32),
  BETTER_AUTH_URL: z.string().url(),
  NODE_ENV: z.enum(["development", "test", "production"]),
})

export const env = envSchema.parse(process.env)
```

---

# 12. Database Configuration

## drizzle.config.ts

```ts
import "dotenv/config"

import { defineConfig } from "drizzle-kit"

export default defineConfig({
  schema: "./src/db/schema.ts",
  out: "./src/db/migrations",
  dialect: "postgresql",
  dbCredentials: {
    url: process.env.DATABASE_URL!,
  },
})
```

---

## src/db/client.ts

```ts
import { drizzle } from "drizzle-orm/node-postgres"
import pg from "pg"

import { env } from "../env.js"

const client = new pg.Pool({
  connectionString: env.DATABASE_URL,
})

export const db = drizzle(client)
```

---

## src/db/schema.ts

```ts
import { pgTable, text, timestamp, uuid } from "drizzle-orm/pg-core"

export const users = pgTable("users", {
  id: uuid().primaryKey().defaultRandom(),
  name: text().notNull(),
  email: text().notNull().unique(),
  createdAt: timestamp().defaultNow().notNull(),
})
```

---

# 13. Security Rules

This architecture must be secure by default.

Always implement:

- rate limiting
- security headers
- global error handling
- logger redaction
- body size limits
- strict CORS
- secure authentication
- database constraints
- transactional consistency

Avoid relying only on frontend validation.

The backend must always enforce security rules.

---

## Mandatory Security Stack

Always include:

- @fastify/helmet
- @fastify/rate-limit
- Better Auth
- Zod validation
- PostgreSQL constraints
- Environment validation
- Secure logging

---

# 14. Fastify Server

## src/index.ts

```ts
import fastifyCors from "@fastify/cors"
import fastifySwagger from "@fastify/swagger"
import fastifyApiReference from "@scalar/fastify-api-reference"
import Fastify from "fastify"
import {
  jsonSchemaTransform,
  serializerCompiler,
  validatorCompiler,
  ZodTypeProvider,
} from "fastify-type-provider-zod"
import z from "zod"

import { env } from "./env.js"
import { userRoutes } from "./routes/users.js"

const app = Fastify({
  bodyLimit: 1048576,
  logger: {
    transport: {
      target: "pino-pretty",
      options: {
        translateTime: "HH:MM:ss Z",
        ignore: "pid,hostname",
        redact: [
          "req.headers.authorization",
          "req.headers.cookie",
          "req.body.password",
          "req.body.token",
        ],
      },
    },
  },
})

app.setValidatorCompiler(validatorCompiler)
app.setSerializerCompiler(serializerCompiler)

await app.register(import("@fastify/helmet"))

await app.register(import("@fastify/rate-limit"), {
  global: true,
  max: 100,
  timeWindow: "1 minute",
})

await app.register(fastifySwagger, {
  openapi: {
    info: {
      title: "API",
      version: "1.0.0",
    },
  },
  transform: jsonSchemaTransform,
})

await app.register(fastifyCors, {
  origin: [env.CORS_ORIGIN],
  credentials: true,
})

await app.register(fastifyApiReference, {
  routePrefix: "/docs",
  configuration: {
    sources: [
      {
        title: "API",
        slug: "api",
        url: "/swagger.json",
      },
    ],
  },
})

await app.register(userRoutes, {
  prefix: "/users",
})

app.withTypeProvider<ZodTypeProvider>().route({
  method: "GET",
  url: "/swagger.json",
  schema: {
    hide: true,
  },
  handler: async () => {
    return app.swagger()
  },
})

app.withTypeProvider<ZodTypeProvider>().route({
  method: "GET",
  url: "/health",
  schema: {
    tags: ["Health"],
    response: {
      200: z.object({
        status: z.literal("ok"),
      }),
    },
  },
  handler: async () => {
    return {
      status: "ok",
    }
  },
})

app.setErrorHandler((error, request, reply) => {
  if ("statusCode" in error && typeof error.statusCode === "number") {
    return reply.status(error.statusCode).send({
      message: error.message,
    })
  }

  request.log.error(error)

  return reply.status(500).send({
    message: "Internal server error",
  })
})

try {
  await app.listen({
    port: env.PORT,
    host: "0.0.0.0",
  })

  console.log(`🚀 HTTP server running at: http://localhost:${env.PORT}`)
  console.log(`📚 API docs available at: http://localhost:${env.PORT}/docs`)
} catch (error) {
  app.log.error(error)
  process.exit(1)
}
```

---

# 14. Schema Organization

## src/schemas/index.ts

Centralize all Zod schemas.

```ts
import z from "zod"

export const errorSchema = z.object({
  message: z.string(),
})

export const userSchema = z.object({
  id: z.string().uuid(),
  name: z.string(),
  email: z.email(),
  createdAt: z.date(),
})

export const createUserBodySchema = z.object({
  name: z.string().min(2),
  email: z.email(),
  password: z.string().min(6),
})

export const updateUserBodySchema = z.object({
  name: z.string().min(2).optional(),
})
```

---

# 15. Route Example

## src/routes/users.ts

```ts
import { FastifyInstance } from "fastify"
import { ZodTypeProvider } from "fastify-type-provider-zod"
import z from "zod"

import {
  createUserBodySchema,
  errorSchema,
  userSchema,
} from "../schemas/index.js"
import { createUserService } from "../services/users/create-user.js"

export async function userRoutes(app: FastifyInstance) {
  app.withTypeProvider<ZodTypeProvider>().route({
    method: "POST",
    url: "/",
    schema: {
      tags: ["Users"],
      summary: "Create user",
      body: createUserBodySchema,
      response: {
        201: userSchema,
        409: errorSchema,
      },
    },
    handler: async (request, reply) => {
      const user = await createUserService(request.body)

      return reply.status(201).send(user)
    },
  })
}
```

---

# 16. Service Example

## src/services/users/create-user.ts

```ts
import { eq } from "drizzle-orm"

import { db } from "../../db/client.js"
import { users } from "../../db/schema.js"
import { AppError } from "../../lib/errors.js"
import { createUserBodySchema } from "../../schemas/index.js"

export async function createUserService(
  data: typeof createUserBodySchema._type,
) {
  const existingUser = await db.query.users.findFirst({
    where: eq(users.email, data.email),
  })

  if (existingUser) {
    throw new AppError("Email already exists", 409)
  }

  const [user] = await db
    .insert(users)
    .values({
      name: data.name,
      email: data.email,
    })
    .returning()

  return user
}
```

---

# 17. Authentication

Always use Better Auth for authentication.

Preferred strategies:

- email/password authentication
- username/password authentication
- secure session handling
- httpOnly cookies
- PostgreSQL session persistence
- Better Auth plugins
- secure session handling
- httpOnly cookies
- PostgreSQL session persistence
- Better Auth plugins

Avoid building custom authentication systems.

---

## Better Auth Rules

Always:

- use secure cookies
- use trusted origins
- validate sessions server-side
- store sessions in PostgreSQL
- use HTTPS in production
- use strong BETTER_AUTH_SECRET values

Never:

- store passwords manually
- implement homemade crypto
- expose tokens to frontend unnecessarily
- use localStorage for sensitive session tokens

---

## Username and Password Authentication

When the project requires username/password login instead of email/password only, ALWAYS use the Better Auth username plugin.

Do NOT implement custom username authentication manually.

Always:

- enforce unique usernames at database level
- validate usernames with Zod
- normalize usernames when appropriate
- avoid exposing whether username/email exists during authentication flows

Recommended username rules:

- minimum 3 characters
- maximum 20~30 characters
- lowercase normalization
- allow only letters, numbers, underscore, and hyphen

Example:

```ts
import { username } from "better-auth/plugins"

export const auth = betterAuth({
  plugins: [
    username(),
  ],
})
```

---

## Better Auth Example

### src/lib/auth.ts

```ts
import { betterAuth } from "better-auth"
import { username } from "better-auth/plugins"
import { drizzleAdapter } from "better-auth/adapters/drizzle"

import { db } from "../db/client.js"

export const auth = betterAuth({
  database: drizzleAdapter(db, {
    provider: "pg",
  }),

  emailAndPassword: {
    enabled: true,
  },

  plugins: [
    username(),
  ],

  trustedOrigins: [process.env.CORS_ORIGIN!],

  secret: process.env.BETTER_AUTH_SECRET!,

  baseURL: process.env.BETTER_AUTH_URL!,
})
```

---

# 18. Error Handling

## src/lib/errors.ts

```ts
export class AppError extends Error {
  constructor(
    message: string,
    public statusCode = 400,
  ) {
    super(message)
  }
}
```

---

# 19. Database Safety Rules

Always:

- use database unique constraints
- use transactions for multi-step operations
- validate business rules at database level when possible
- prefer Drizzle typed queries

Use transactions for:

- account creation flows
- financial operations
- inventory updates
- multi-table writes
- critical consistency operations

Example:

```ts
await db.transaction(async (tx) => {
  await tx.insert(users).values(data)
  await tx.insert(profiles).values(profile)
})
```

---

## SQL Safety

Avoid:

- raw SQL unless necessary
- string interpolation in queries
- unsafe dynamic SQL

Prefer Drizzle typed APIs.

---

# 20. Recommended Patterns

## Good Patterns

- Small route handlers
- Small services
- Pure functions when useful
- Drizzle directly in services
- Zod validation
- Explicit code
- Composition over abstraction

---

## Bad Patterns

Avoid:

- Generic repositories
- Abstract classes everywhere
- Service classes for no reason
- Dependency injection containers early
- Overuse of OOP
- Controller layers
- Deep architecture nesting
- Premature abstractions

---

# 21. Operational Hardening

Always implement:

- request limits
- payload limits
- secure headers
- sanitized logs
- proper HTTP status codes
- centralized error handling
- environment validation

Recommended for production:

- OpenTelemetry
- Prometheus metrics
- health checks for database
- correlation IDs
- structured logging
- Docker healthcheck

---

# 22. Functional Programming Guidance

Use pragmatic functional programming.

Good:

- Pure utility functions
- Stateless services
- Small composable functions
- Immutability when reasonable

Avoid:

- FP ceremony
- Overengineered pipelines
- Excessive functional libraries
- Complex monadic abstractions

The codebase should optimize for:

- readability
- debugging
- onboarding
- maintenance

---

# 23. Final Setup Steps

After generating the project:

1. Initialize git repository

```bash
git init
```

2. Activate Node version

```bash
nvm use
```

3. Install dependencies

```bash
pnpm install
```

4. Generate database migrations

```bash
pnpm db:generate
```

5. Run migrations

```bash
pnpm db:migrate
```

6. Start development server

```bash
pnpm dev
```

---

# 24. Documentation Rules

Always:

- Use Swagger/OpenAPI
- Define response schemas
- Define tags
- Define request schemas
- Use Zod for all validation

---

# 25. Key Rules

- ALWAYS use Node.js 24
- ALWAYS use pnpm
- ALWAYS use Zod v4
- ALWAYS use Drizzle ORM
- ALWAYS use PostgreSQL
- ALWAYS use Biome.js
- ALWAYS use Fastify Type Provider Zod
- ALWAYS use the Context7 MCP before generating code
- ALWAYS resolve the library ID and query the latest documentation for every major dependency
- ALWAYS use the latest stable versions of packages unless the user explicitly requests a specific version
- ALWAYS verify the latest APIs and breaking changes before generating code
- ALWAYS separate route concerns from business logic
- ALWAYS keep services focused and small
- ALWAYS avoid enterprise architecture ceremony
- ALWAYS prefer explicit code over abstractions
- ALWAYS use ESM imports with .js extensions
- ALWAYS validate environment variables with Zod
- ALWAYS keep architecture pragmatic

---

# 26. Context7 MCP Rules

Before generating any code, ALWAYS use Context7 MCP tools.

Mandatory workflow:

1. Resolve the library ID
2. Query the latest documentation
3. Verify:
   - current APIs
   - breaking changes
   - latest stable versions
   - recommended patterns
   - deprecations

Always verify documentation for:

- Fastify
- Zod
- Drizzle ORM
- drizzle-kit
- PostgreSQL driver
- fastify-type-provider-zod
- @fastify/swagger
- @scalar/fastify-api-reference
- Biome.js
- Any additional library introduced in the project

The goal is:

- avoid outdated APIs
- avoid hallucinated APIs
- avoid deprecated patterns
- ensure generated code matches the latest ecosystem standards
- ensure compatibility between package versions

Never assume package APIs from memory alone when Context7 MCP is available.

---

# 27. Dependency Versioning Rules

Always prefer:

- latest stable releases
- actively maintained packages
- ecosystem-standard libraries

Avoid:

- deprecated packages
- abandoned libraries
- outdated tutorials
- old Fastify patterns
- obsolete Zod APIs

When generating package.json:

- Prefer stable versions over pinned old versions
- Keep ecosystem compatibility in mind
- Verify peer dependency compatibility
- Use versions compatible with Node.js 24

---

# 28. Philosophy Summary

This architecture is designed for:

- real-world maintainability
- solo developers
- fast iteration
- scalable growth
- low cognitive overhead

The goal is:

- enough structure to scale
- not enough abstraction to become enterprise ceremony

Pragmatism over dogma.