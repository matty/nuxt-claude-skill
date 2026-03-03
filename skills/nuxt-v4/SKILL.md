---
name: nuxt-v4
description: Build modern Nuxt 4 applications with Nuxt UI v4 components. Covers the app/ directory structure, server routes, data fetching (useFetch, useAsyncData), composables, hybrid rendering, and the full Nuxt UI component library with Tailwind CSS v4 theming. Use this skill whenever the user is working on a Nuxt 4 project, creating Vue components in a Nuxt app, writing server API routes, configuring nuxt.config.ts, using Nuxt UI components, customizing themes with Tailwind Variants, building forms with validation, or when they mention Nuxt, Nuxt 4, Nuxt UI, Nitro, useFetch, useAsyncData, server/api, app directory, SSR, or hydration.
allowed-tools: Read, Write, Edit, Grep, Glob, Bash
---

# Nuxt 4 + Nuxt UI v4

Build production-ready Nuxt 4 applications with the full Nuxt UI v4 component library (125+ components, Tailwind CSS v4, Reka UI).

## When to Use

- Creating or modifying a Nuxt 4 project
- Writing Vue components, pages, layouts, or composables in a Nuxt app
- Building server API routes or server middleware
- Configuring `nuxt.config.ts` or `app.config.ts`
- Using Nuxt UI components (Button, Card, Table, Form, Modal, etc.)
- Customizing themes (colors, design tokens, Tailwind Variants)
- Building forms with validation (Zod/Valibot)
- Working with overlays (Toast, Modal, Drawer, CommandPalette)
- Setting up data fetching, caching, or hybrid rendering
- Debugging hydration or SSR issues

## Available Guidance

Load specific reference files based on the current task. **Do not load all files at once.**

### Nuxt 4 Core

| File | Topics |
|------|--------|
| [references/project-structure.md](references/project-structure.md) | `app/` directory, file organization, `shared/` directory, aliases |
| [references/configuration.md](references/configuration.md) | `nuxt.config.ts`, `app.config.ts`, runtime config, route rules |
| [references/data-fetching.md](references/data-fetching.md) | `useFetch`, `useAsyncData`, `$fetch`, caching, shallow refs |
| [references/server-routes.md](references/server-routes.md) | API routes, server middleware, validation, WebSocket, SSE |
| [references/routing.md](references/routing.md) | File-based routing, layouts, middleware, route groups, typed router |

### Nuxt UI v4

| File | Topics |
|------|--------|
| [references/ui-setup.md](references/ui-setup.md) | Installation, module options, UApp wrapper, auto-installed modules |
| [references/ui-theming.md](references/ui-theming.md) | Design system, semantic colors, CSS variables, Tailwind Variants, `app.config.ts` |
| [references/ui-components.md](references/ui-components.md) | 125+ component index by category with descriptions |
| [references/ui-forms-overlays.md](references/ui-forms-overlays.md) | Form validation (Zod/Valibot), overlays, composables (useToast, useOverlay) |

## Quick Start

```bash
npx nuxi init my-app
cd my-app && npx nuxi module add ui
```

```ts
// nuxt.config.ts
export default defineNuxtConfig({
  modules: ['@nuxt/ui'],
  css: ['~/assets/css/main.css'],
})
```

```css
/* app/assets/css/main.css */
@import 'tailwindcss';
@import '@nuxt/ui';
```

```vue
<!-- app/app.vue -->
<template>
  <UApp>
    <NuxtPage />
  </UApp>
</template>
```

## Key Conventions

| Convention | Details |
|-----------|---------|
| App code in `app/` | Pages, components, composables, layouts, plugins |
| Server code in `server/` | API routes, server middleware, server utils |
| Shared code in `shared/` | Types and utils available in both app and server |
| Config at root | `nuxt.config.ts`, `tsconfig.json`, `package.json` |
| UApp wrapper | Required for Toast, Tooltip, and overlay components |
| Semantic colors | primary, secondary, success, info, warning, error, neutral |
| Icons | Lucide via `@nuxt/icon`, format: `i-lucide-{name}` |

## Nuxt 4 vs Nuxt 3

| Nuxt 3 | Nuxt 4 |
|--------|--------|
| Root-level `pages/`, `components/` | `app/` directory (default `srcDir`) |
| Deep reactive `ref` from data fetching | `shallowRef` by default (use `{ deep: true }` for forms) |
| `useServerSeoMeta()` | `useSeoMeta()` (Unhead v2) |
| Single tsconfig | Separate TypeScript projects per context |
| Stale data shown during refetch | Data cleared to `null` while pending |

## Resources

- [Nuxt 4 Docs](https://nuxt.com/docs/4.x)
- [Nuxt UI Docs](https://ui.nuxt.com)
- [Nuxt UI Components](https://ui.nuxt.com/components)
- [Tailwind CSS v4](https://tailwindcss.com/docs)
