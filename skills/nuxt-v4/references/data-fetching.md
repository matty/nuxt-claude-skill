# Data Fetching

## Overview

Nuxt 4 provides three primary data fetching methods. All run on both server (SSR) and client, with automatic payload transfer to avoid duplicate requests.

| Method | Use Case |
|--------|----------|
| `useFetch` | Fetch from API routes or external URLs in components |
| `useAsyncData` | Custom async logic (database, SDK calls, transformations) |
| `$fetch` | Client-only calls (event handlers, non-SSR contexts) |

## Nuxt 4 Breaking Changes

- `useFetch` and `useAsyncData` return **`shallowRef`** by default (better performance)
- Data is cleared to `null` while `pending` is `true` on refetch
- Duplicate requests to the same endpoint are automatically deduplicated

## useFetch

Wraps `useAsyncData` + `$fetch`. The recommended approach for API calls in components.

```vue
<script setup lang="ts">
// Basic usage
const { data: posts, status, error, refresh } = await useFetch('/api/posts')

// With query params (reactive)
const page = ref(1)
const { data: posts } = await useFetch('/api/posts', {
  query: { page, limit: 10 },
})

// POST request
const { data } = await useFetch('/api/posts', {
  method: 'POST',
  body: { title: 'Hello', content: 'World' },
})

// With type safety
interface Post { id: number; title: string; body: string }
const { data: posts } = await useFetch<Post[]>('/api/posts')

// Transform response
const { data: titles } = await useFetch('/api/posts', {
  transform: (posts) => posts.map(p => p.title),
})

// Pick specific fields (reduces payload)
const { data: posts } = await useFetch('/api/posts', {
  pick: ['id', 'title'],
})

// Deep reactivity (for forms/editable data)
const { data: post } = await useFetch(`/api/posts/${id}`, {
  deep: true,
})

// Custom cache key
const { data } = await useFetch('/api/posts', {
  key: `posts-page-${page.value}`,
})

// Lazy loading (don't block navigation)
const { data, status } = useLazyFetch('/api/posts')
// status: 'idle' | 'pending' | 'success' | 'error'
</script>
```

## useAsyncData

For custom async operations beyond simple HTTP fetches.

```vue
<script setup lang="ts">
// Basic usage
const { data: count } = await useAsyncData('post-count', () => {
  return $fetch('/api/posts/count')
})

// With cache key and dependencies
const route = useRoute()
const { data: post } = await useAsyncData(
  `post-${route.params.id}`,
  () => $fetch(`/api/posts/${route.params.id}`),
)

// Multiple parallel requests
const { data } = await useAsyncData('dashboard', async () => {
  const [users, posts, stats] = await Promise.all([
    $fetch('/api/users'),
    $fetch('/api/posts'),
    $fetch('/api/stats'),
  ])
  return { users, posts, stats }
})

// Lazy loading
const { data, status } = useLazyAsyncData('posts', () => $fetch('/api/posts'))

// Watch for changes and re-fetch
const category = ref('all')
const { data } = await useAsyncData(
  'filtered-posts',
  () => $fetch(`/api/posts?category=${category.value}`),
  { watch: [category] },
)
</script>
```

## $fetch

Direct HTTP client (based on ofetch). Use in event handlers and non-SSR contexts only.

```vue
<script setup lang="ts">
// In event handlers
async function createPost() {
  const post = await $fetch('/api/posts', {
    method: 'POST',
    body: { title: 'New Post' },
  })
  // Refresh useFetch data after mutation
  await refreshNuxtData('posts')
}

// With error handling
async function deletePost(id: number) {
  try {
    await $fetch(`/api/posts/${id}`, { method: 'DELETE' })
  }
  catch (error) {
    console.error('Failed to delete:', error)
  }
}
</script>
```

**Do not use `$fetch` in `<script setup>` top-level** (outside event handlers). It causes double fetching -- once on server, once on client. Use `useFetch` or `useAsyncData` instead.

## Status and Error Handling

```vue
<script setup lang="ts">
const { data, status, error, refresh, clear } = await useFetch('/api/posts')
// status: 'idle' | 'pending' | 'success' | 'error'
</script>

<template>
  <div>
    <div v-if="status === 'pending'">Loading...</div>
    <div v-else-if="error">Error: {{ error.message }}</div>
    <div v-else-if="data">
      <div v-for="post in data" :key="post.id">
        {{ post.title }}
      </div>
    </div>
  </div>
</template>
```

## Refreshing Data

```ts
// Refresh specific data
const { refresh } = await useFetch('/api/posts')
await refresh()

// Refresh all data on the page
await refreshNuxtData()

// Refresh specific key
await refreshNuxtData('posts')

// Clear cached data
const { clear } = await useFetch('/api/posts')
clear()
clearNuxtData('posts')
```

## Shared Prerender Data

Enabled by default for statically generated sites. Allows pages with the same data requirements to share fetched data during prerendering, reducing build time.

## Common Patterns

### Pagination
```vue
<script setup lang="ts">
const page = ref(1)
const { data: posts } = await useFetch('/api/posts', {
  query: { page, limit: 10 },
  watch: [page],
})
</script>
```

### Dependent Fetches
```vue
<script setup lang="ts">
const { data: user } = await useFetch('/api/user')
const { data: posts } = await useFetch(() => `/api/users/${user.value!.id}/posts`)
// Second fetch runs only when user.value is available
</script>
```

### Server-Only Fetch
```vue
<script setup lang="ts">
const { data } = await useFetch('/api/sensitive', {
  server: true,
  client: false, // never re-fetch on client
})
</script>
```

## Anti-Patterns

```ts
// ❌ Don't use $fetch at top-level in setup (causes double fetch)
const data = await $fetch('/api/posts')

// ✅ Use useFetch instead
const { data } = await useFetch('/api/posts')

// ❌ Don't use reactive keys without watch
const id = ref(1)
const { data } = await useFetch(`/api/posts/${id.value}`)

// ✅ Use computed URL or watch option
const { data } = await useFetch(() => `/api/posts/${id.value}`)
```
