# Server Routes

Nuxt 4 uses Nitro as its server engine with h3 for HTTP handling. Server code lives in the `server/` directory.

## File Conventions

```
server/
├── api/                    # API routes (prefixed with /api)
│   ├── hello.get.ts        # GET /api/hello
│   ├── hello.post.ts       # POST /api/hello
│   ├── users/
│   │   ├── index.get.ts    # GET /api/users
│   │   ├── index.post.ts   # POST /api/users
│   │   └── [id].get.ts     # GET /api/users/:id
│   └── [...slug].ts        # Catch-all /api/*
├── routes/                 # Non-API routes
│   └── sitemap.xml.ts      # GET /sitemap.xml
├── middleware/              # Server middleware (runs on every request)
│   └── log.ts
├── plugins/                # Nitro lifecycle plugins
│   └── db.ts
└── utils/                  # Server-only utilities (auto-imported)
    └── db.ts
```

Method suffixes: `.get.ts`, `.post.ts`, `.put.ts`, `.patch.ts`, `.delete.ts`. Without a suffix, the handler matches all methods.

## Basic API Routes

```ts
// server/api/hello.get.ts
export default defineEventHandler((event) => {
  return { message: 'Hello from Nuxt 4!' }
})
```

```ts
// server/api/users/index.post.ts
export default defineEventHandler(async (event) => {
  const body = await readBody(event)
  // create user...
  return { id: 1, ...body }
})
```

```ts
// server/api/users/[id].get.ts
export default defineEventHandler((event) => {
  const id = getRouterParam(event, 'id')
  // fetch user by id...
  return { id, name: 'John' }
})
```

## Request Validation with Zod

```ts
// server/api/posts.post.ts
import { z } from 'zod'

const PostSchema = z.object({
  title: z.string().min(1).max(200),
  content: z.string().min(1),
  published: z.boolean().default(false),
})

export default defineEventHandler(async (event) => {
  const body = await readValidatedBody(event, PostSchema.parse)
  // body is typed as { title: string; content: string; published: boolean }
  return { id: 1, ...body }
})
```

```ts
// server/api/posts.get.ts
import { z } from 'zod'

const QuerySchema = z.object({
  page: z.coerce.number().default(1),
  limit: z.coerce.number().default(10),
  search: z.string().optional(),
})

export default defineEventHandler(async (event) => {
  const { page, limit, search } = await getValidatedQuery(event, QuerySchema.parse)
  // fetch posts with pagination...
  return { posts: [], total: 0 }
})
```

## Route Parameters

```ts
// server/api/users/[id]/posts/[postId].get.ts
export default defineEventHandler((event) => {
  const userId = getRouterParam(event, 'id')
  const postId = getRouterParam(event, 'postId')
  return { userId, postId }
})
```

```ts
// server/api/files/[...path].get.ts  (catch-all)
export default defineEventHandler((event) => {
  const path = getRouterParam(event, 'path') // e.g., "docs/intro/getting-started"
  return { path }
})
```

## Error Handling

```ts
// server/api/users/[id].get.ts
export default defineEventHandler((event) => {
  const id = getRouterParam(event, 'id')
  const user = findUser(id)

  if (!user) {
    throw createError({
      statusCode: 404,
      statusMessage: 'User not found',
    })
  }

  return user
})
```

## Request Helpers

```ts
export default defineEventHandler(async (event) => {
  // Body
  const body = await readBody(event)
  const validBody = await readValidatedBody(event, schema.parse)

  // Query params
  const query = getQuery(event)
  const validQuery = await getValidatedQuery(event, schema.parse)

  // Route params
  const id = getRouterParam(event, 'id')

  // Headers
  const auth = getHeader(event, 'authorization')
  const cookies = parseCookies(event)

  // Set response
  setResponseStatus(event, 201)
  setResponseHeader(event, 'x-custom', 'value')
  setCookie(event, 'token', 'abc', { httpOnly: true })

  return { ok: true }
})
```

## Server Middleware

Runs on every request before route handlers. No file suffix needed.

```ts
// server/middleware/log.ts
export default defineEventHandler((event) => {
  console.log(`${event.method} ${getRequestURL(event)}`)
  // Don't return anything -- middleware passes through
})
```

```ts
// server/middleware/auth.ts
export default defineEventHandler((event) => {
  const url = getRequestURL(event)

  // Skip non-API routes
  if (!url.pathname.startsWith('/api/admin')) return

  const token = getHeader(event, 'authorization')
  if (!token) {
    throw createError({ statusCode: 401, statusMessage: 'Unauthorized' })
  }

  // Attach data to event context
  event.context.user = verifyToken(token)
})
```

## Server Utils

Auto-imported within server code. Place in `server/utils/`.

```ts
// server/utils/db.ts
import { drizzle } from 'drizzle-orm/...'

export const db = drizzle(/* connection */)

export function findUser(id: string) {
  return db.select().from(users).where(eq(users.id, id))
}
```

```ts
// server/api/users.get.ts
export default defineEventHandler(() => {
  return findUser('123') // auto-imported from server/utils/
})
```

## Cached Event Handlers

Cache expensive server operations.

```ts
// server/api/stats.get.ts
export default defineCachedEventHandler(async () => {
  const stats = await computeExpensiveStats()
  return stats
}, {
  maxAge: 3600, // cache for 1 hour
  swr: true,    // serve stale while revalidating
})
```

## Nitro Plugins

Run lifecycle hooks on server start/close.

```ts
// server/plugins/db.ts
export default defineNitroPlugin((nitro) => {
  // Initialize on server start
  console.log('Server starting...')

  nitro.hooks.hook('close', () => {
    // Cleanup on shutdown
    console.log('Server shutting down...')
  })
})
```

## WebSocket (h3)

```ts
// server/api/ws.ts
export default defineWebSocketHandler({
  open(peer) {
    peer.send(JSON.stringify({ type: 'connected' }))
  },
  message(peer, message) {
    const data = JSON.parse(message.text())
    peer.send(JSON.stringify({ echo: data }))
  },
  close(peer) {
    console.log('Client disconnected')
  },
})
```

## Server-Sent Events

```ts
// server/api/events.get.ts
export default defineEventHandler((event) => {
  const stream = createEventStream(event)

  const interval = setInterval(async () => {
    await stream.push({ data: JSON.stringify({ time: Date.now() }) })
  }, 1000)

  stream.onClosed(() => clearInterval(interval))

  return stream.send()
})
```
