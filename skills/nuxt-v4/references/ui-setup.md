# Nuxt UI v4 Setup

## What is Nuxt UI v4

Nuxt UI v4 unifies Nuxt UI and Nuxt UI Pro into a single, fully open-source library with 125+ production-ready components. Built on Reka UI (headless primitives), Tailwind CSS v4, and Tailwind Variants.

## Installation

```bash
# Add the module
npx nuxi module add ui

# Or install manually
pnpm add @nuxt/ui
```

### pnpm Gotcha

If using pnpm, either:
1. Add `shamefully-hoist=true` to `.npmrc`, OR
2. Install tailwindcss explicitly: `pnpm add tailwindcss`

## Configuration

### nuxt.config.ts

```ts
export default defineNuxtConfig({
  modules: ['@nuxt/ui'],
  css: ['~/assets/css/main.css'],
})
```

### CSS Entry Point

```css
/* app/assets/css/main.css */
@import 'tailwindcss';
@import '@nuxt/ui';
```

### App Root Component

The `<UApp>` wrapper is **required** for Toast, Tooltip, and overlay components to work.

```vue
<!-- app/app.vue -->
<template>
  <UApp>
    <NuxtPage />
  </UApp>
</template>
```

## Module Options

```ts
// nuxt.config.ts
export default defineNuxtConfig({
  modules: ['@nuxt/ui'],
  ui: {
    prefix: 'U',             // Component prefix (default 'U')
    fonts: true,              // Enable @nuxt/fonts (auto font hosting)
    colorMode: true,          // Enable @nuxtjs/color-mode

    theme: {
      // Semantic colors to generate (add custom ones here)
      colors: ['primary', 'secondary', 'success', 'info', 'warning', 'error'],

      // Enable transition-colors on components
      transitions: true,

      // Global default variants for all components
      defaultVariants: {
        color: 'primary',
        size: 'md',
      },

      // Tailwind CSS prefix to avoid conflicts (v4.2+)
      prefix: '',
    },

    // Force Prose components (for @nuxt/content MDC)
    mdc: false,

    // Force Content components (ContentNavigation, ContentSearch, etc.)
    content: false,

    // Experimental features
    experimental: {
      // Tree-shake CSS for unused components (v4.1+)
      componentDetection: false,
    },
  },
})
```

## Auto-Installed Modules

Nuxt UI automatically installs and configures:

| Module | Purpose | Config |
|--------|---------|--------|
| `@nuxt/icon` | 200,000+ Iconify icons | Always installed |
| `@nuxt/fonts` | Auto font hosting | `fonts: true` (default) |
| `@nuxtjs/color-mode` | Dark/light mode | `colorMode: true` (default) |

## Icons

Default icon set is **Lucide**. Install locally for best performance:

```bash
pnpm add @iconify-json/lucide
```

Icon format uses `i-` prefix:

```vue
<UButton icon="i-lucide-plus" />
<UButton leading-icon="i-lucide-search" trailing-icon="i-lucide-arrow-right" />
<UIcon name="i-lucide-sun" />
```

Configure default icons in `app.config.ts`:

```ts
export default defineAppConfig({
  ui: {
    icons: {
      loading: 'i-lucide-loader-circle',
      search: 'i-lucide-search',
      check: 'i-lucide-check',
      close: 'i-lucide-x',
      chevronRight: 'i-lucide-chevron-right',
      chevronDown: 'i-lucide-chevron-down',
      chevronLeft: 'i-lucide-chevron-left',
      arrowLeft: 'i-lucide-arrow-left',
      arrowRight: 'i-lucide-arrow-right',
      menu: 'i-lucide-menu',
      external: 'i-lucide-arrow-up-right',
      file: 'i-lucide-file',
      folder: 'i-lucide-folder',
    },
  },
})
```

## Color Mode

Nuxt UI includes color mode support out of the box.

```vue
<template>
  <!-- Toggle button -->
  <UColorModeButton />

  <!-- Or a switch -->
  <UColorModeSwitch />

  <!-- Or a select (system, light, dark) -->
  <UColorModeSelect />
</template>
```

Programmatic access:

```ts
const colorMode = useColorMode()
colorMode.preference = 'dark' // 'light' | 'dark' | 'system'
```

## Common Setup Issues

| Issue | Solution |
|-------|----------|
| Tailwind not found (pnpm) | Add `shamefully-hoist=true` to `.npmrc` or `pnpm add tailwindcss` |
| Overlays not showing | Wrap app in `<UApp>` |
| Icons not loading | Install icon set: `pnpm add @iconify-json/lucide` |
| Dark mode not working | Ensure `colorMode: true` in module options |
| Component detection breaking | Disable `experimental.componentDetection` |

## Vue (non-Nuxt) Installation

Nuxt UI also works in plain Vue projects via Vite plugin:

```ts
// vite.config.ts
import ui from '@nuxt/ui/vite'
import vue from '@vitejs/plugin-vue'
import { defineConfig } from 'vite'

export default defineConfig({
  plugins: [vue(), ui()],
})
```

```ts
// main.ts
import ui from '@nuxt/ui/vue-plugin'
import { createApp } from 'vue'
import App from './App.vue'
import './assets/main.css'

const app = createApp(App)
app.use(ui)
app.mount('#app')
```

For Vue, add `isolate` class to root element for proper overlay stacking:

```vue
<template>
  <div class="isolate">
    <UApp>
      <RouterView />
    </UApp>
  </div>
</template>
```
