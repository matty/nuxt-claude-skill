# Configuration

## nuxt.config.ts

The central configuration file at the project root. Uses `defineNuxtConfig()`.

```ts
// nuxt.config.ts
export default defineNuxtConfig({
  // Modules to load
  modules: ['@nuxt/ui', '@nuxt/eslint', '@nuxt/image'],

  // Global CSS
  css: ['~/assets/css/main.css'],

  // Runtime config (env variables)
  runtimeConfig: {
    secretKey: '',           // Server-only (NUXT_SECRET_KEY)
    public: {
      apiBase: '/api',       // Client + server (NUXT_PUBLIC_API_BASE)
    },
  },

  // Route rules for hybrid rendering
  routeRules: {
    '/': { prerender: true },
    '/products/**': { swr: 3600 },
    '/blog/**': { isr: 3600 },
    '/admin/**': { ssr: false },
    '/api/**': { cors: true },
  },

  // Nuxt UI module options
  ui: {
    prefix: 'U',
    fonts: true,
    colorMode: true,
    theme: {
      colors: ['primary', 'secondary', 'success', 'info', 'warning', 'error'],
      transitions: true,
    },
  },

  // TypeScript overrides
  typescript: {
    strict: true,
    tsConfig: {
      compilerOptions: {
        noUncheckedIndexedAccess: true, // default in Nuxt 4
      },
    },
  },

  // Dev tools
  devtools: { enabled: true },

  // Forward-compatibility testing
  future: {
    compatibilityVersion: 5, // opt-in to Nuxt 5 behaviors
  },
})
```

## app.config.ts

Runtime app configuration, editable at runtime. Lives in `app/app.config.ts`. Primarily used for Nuxt UI theming and non-sensitive public config.

```ts
// app/app.config.ts
export default defineAppConfig({
  ui: {
    colors: {
      primary: 'indigo',
      secondary: 'violet',
      success: 'emerald',
      info: 'sky',
      warning: 'amber',
      error: 'rose',
      neutral: 'zinc',
    },
    icons: {
      loading: 'i-lucide-loader-circle',
      search: 'i-lucide-search',
      check: 'i-lucide-check',
      close: 'i-lucide-x',
    },
    // Component theme overrides
    button: {
      defaultVariants: {
        color: 'primary',
        variant: 'solid',
        size: 'md',
      },
    },
  },
})
```

Access at runtime:
```ts
const appConfig = useAppConfig()
// appConfig.ui.colors.primary → 'indigo'
```

Update at runtime:
```ts
const appConfig = useAppConfig()
updateAppConfig({
  ui: {
    ...appConfig.ui,
    colors: { primary: 'red' },
  },
})
```

## Runtime Config vs App Config

| Feature | `runtimeConfig` | `appConfig` |
|---------|-----------------|-------------|
| Access | `useRuntimeConfig()` | `useAppConfig()` |
| Env override | Yes (`NUXT_` prefix) | No |
| Server-only values | Yes (`runtimeConfig.secretKey`) | No |
| HMR in dev | Yes | Yes |
| Reactive at runtime | No (set at build/start) | Yes (`updateAppConfig()`) |
| Use case | API keys, URLs, feature flags | UI theme, non-sensitive settings |

## Route Rules

Define per-route rendering and caching strategies:

```ts
routeRules: {
  // Pre-render at build time
  '/': { prerender: true },
  '/about': { prerender: true },

  // Stale-while-revalidate (cached, revalidated in background)
  '/products/**': { swr: 3600 },

  // Incremental static regeneration
  '/blog/**': { isr: 3600 },

  // Client-side only (SPA mode for this route)
  '/admin/**': { ssr: false },

  // Set layout from config (Nuxt 4.3+)
  '/admin/**': { ssr: false, appLayout: 'admin' },
  '/auth/**': { appLayout: 'minimal' },

  // API settings
  '/api/**': { cors: true },

  // Redirect
  '/old-page': { redirect: '/new-page' },

  // Custom headers
  '/assets/**': {
    headers: { 'cache-control': 'public, max-age=31536000' },
  },
}
```

## Environment Variables

Runtime config values are automatically overridden by matching environment variables with `NUXT_` prefix:

```ts
// nuxt.config.ts
runtimeConfig: {
  dbUrl: '',              // NUXT_DB_URL
  apiSecret: '',          // NUXT_API_SECRET
  public: {
    apiBase: '/api',      // NUXT_PUBLIC_API_BASE
  },
}
```

Access in server code:
```ts
const config = useRuntimeConfig()
config.dbUrl  // server-only
```

Access in app code:
```ts
const config = useRuntimeConfig()
config.public.apiBase  // client + server
```

## Common Module Configuration

```ts
modules: [
  '@nuxt/ui',          // UI components + Tailwind CSS v4
  '@nuxt/eslint',      // ESLint integration
  '@nuxt/image',       // Image optimization
  '@nuxt/content',     // Content-driven sites
  '@nuxt/test-utils',  // Testing utilities
  '@pinia/nuxt',       // Pinia state management
  '@vueuse/nuxt',      // VueUse composables
],
```
