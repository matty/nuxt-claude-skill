# Routing

## File-Based Routing

Pages in `app/pages/` automatically generate routes.

```
app/pages/
├── index.vue              → /
├── about.vue              → /about
├── users/
│   ├── index.vue          → /users
│   └── [id].vue           → /users/:id
├── posts/
│   ├── [...slug].vue      → /posts/* (catch-all)
│   └── [[optional]].vue   → /posts/:optional? (optional param)
├── (auth)/                → Route group (no URL segment)
│   ├── login.vue          → /login
│   └── register.vue       → /register
└── settings.vue           → /settings
```

## Dynamic Routes

```vue
<!-- app/pages/users/[id].vue -->
<script setup lang="ts">
const route = useRoute()
const id = route.params.id // typed as string

const { data: user } = await useFetch(`/api/users/${id}`)
</script>
```

## Route Groups

Parenthesized directories group pages without affecting the URL path. Useful for shared layouts.

```
app/pages/
├── (marketing)/
│   ├── index.vue          → /
│   └── about.vue          → /about
├── (dashboard)/
│   ├── admin.vue          → /admin
│   └── settings.vue       → /settings
```

## Layouts

Layouts wrap pages with shared UI (nav, footer, sidebar).

```vue
<!-- app/layouts/default.vue -->
<template>
  <div>
    <AppHeader />
    <main>
      <slot />
    </main>
    <AppFooter />
  </div>
</template>
```

```vue
<!-- app/layouts/admin.vue -->
<template>
  <div class="flex">
    <AdminSidebar />
    <main class="flex-1">
      <slot />
    </main>
  </div>
</template>
```

Set layout per page:

```vue
<!-- app/pages/admin.vue -->
<script setup lang="ts">
definePageMeta({
  layout: 'admin',
})
</script>
```

Disable layout:

```vue
<script setup lang="ts">
definePageMeta({
  layout: false,
})
</script>
```

Set layout from route rules (Nuxt 4.3+):

```ts
// nuxt.config.ts
routeRules: {
  '/admin/**': { appLayout: 'admin' },
}
```

## Route Middleware

Runs before navigating to a route. Placed in `app/middleware/`.

### Named Middleware

```ts
// app/middleware/auth.ts
export default defineNuxtRouteMiddleware((to, from) => {
  const { loggedIn } = useUserSession()

  if (!loggedIn.value) {
    return navigateTo('/login')
  }
})
```

Apply to a page:

```vue
<script setup lang="ts">
definePageMeta({
  middleware: 'auth',
  // or multiple:
  // middleware: ['auth', 'admin'],
})
</script>
```

### Global Middleware

Suffix with `.global` to run on every route change:

```ts
// app/middleware/analytics.global.ts
export default defineNuxtRouteMiddleware((to) => {
  trackPageView(to.fullPath)
})
```

### Inline Middleware

```vue
<script setup lang="ts">
definePageMeta({
  middleware: [
    (to, from) => {
      if (to.params.id === '0') {
        return abortNavigation()
      }
    },
  ],
})
</script>
```

## Navigation

```vue
<template>
  <!-- Declarative -->
  <NuxtLink to="/about">About</NuxtLink>
  <NuxtLink :to="{ name: 'users-id', params: { id: 1 } }">User</NuxtLink>

  <!-- External link -->
  <NuxtLink to="https://nuxt.com" external>Nuxt</NuxtLink>
</template>

<script setup lang="ts">
// Programmatic
const router = useRouter()
router.push('/about')

// With Nuxt helpers
await navigateTo('/login')
await navigateTo('/login', { replace: true })
await navigateTo('https://nuxt.com', { external: true })
</script>
```

## Page Meta

```vue
<script setup lang="ts">
definePageMeta({
  title: 'My Page',
  layout: 'admin',
  middleware: ['auth'],
  keepalive: true,
  pageTransition: { name: 'fade' },
  layoutTransition: { name: 'slide' },
})
</script>
```

## SEO and Head

```vue
<script setup lang="ts">
// Page title and meta
useHead({
  title: 'My Page',
  meta: [
    { name: 'description', content: 'Page description' },
  ],
})

// SEO meta (recommended for SEO tags)
useSeoMeta({
  title: 'My Page',
  ogTitle: 'My Page',
  description: 'Page description',
  ogDescription: 'Page description',
  ogImage: '/og-image.png',
})
</script>
```

**Nuxt 4 change**: `useServerSeoMeta()` is removed. Use `useSeoMeta()` instead.

## Typed Router

Nuxt auto-generates route types. Import `useRoute()` from Nuxt (auto-imported), not from `vue-router`.

```vue
<script setup lang="ts">
const route = useRoute()
// route.params and route.name are fully typed

// Type-safe navigation
const router = useRouter()
router.push({ name: 'users-id', params: { id: '1' } })
</script>
```

## NuxtPage Component

```vue
<!-- app/app.vue -->
<template>
  <UApp>
    <NuxtPage />
  </UApp>
</template>
```

With transitions:
```vue
<template>
  <NuxtPage :transition="{ name: 'page', mode: 'out-in' }" />
</template>
```

With keep-alive:
```vue
<template>
  <NuxtPage keepalive />
</template>
```

## Error Page

```vue
<!-- app/error.vue -->
<script setup lang="ts">
const props = defineProps<{ error: { statusCode: number; message: string } }>()

function handleError() {
  clearError({ redirect: '/' })
}
</script>

<template>
  <div>
    <h1>{{ error.statusCode }}</h1>
    <p>{{ error.message }}</p>
    <UButton @click="handleError">Go Home</UButton>
  </div>
</template>
```
