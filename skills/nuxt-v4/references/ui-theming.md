# Nuxt UI v4 Theming

## Design System Foundation

Nuxt UI uses Tailwind CSS v4's CSS-first configuration. Define design tokens with the `@theme` directive in your CSS file.

```css
/* app/assets/css/main.css */
@import 'tailwindcss';
@import '@nuxt/ui';

@theme {
  --font-sans: 'Public Sans', system-ui, sans-serif;
  --font-mono: 'JetBrains Mono', monospace;
}
```

Fonts defined in `@theme` are automatically loaded by `@nuxt/fonts`.

## Semantic Colors

Nuxt UI uses 7 semantic color aliases that describe purpose, not specific values.

| Color | Default | Purpose |
|-------|---------|---------|
| `primary` | green | CTAs, active states, brand, links |
| `secondary` | blue | Secondary buttons, alternatives |
| `success` | green | Success messages, positive states |
| `info` | blue | Info alerts, help text |
| `warning` | yellow | Warnings, pending states |
| `error` | red | Errors, destructive actions |
| `neutral` | slate | Text, borders, disabled states |

Configure in `app.config.ts`:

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
  },
})
```

You can only assign colors that exist in your Tailwind theme (built-in or custom `@theme` colors).

New neutral options (Tailwind CSS v4.2+): `taupe`, `mauve`, `mist`, `olive` (in addition to `zinc`, `slate`, `gray`, `neutral`, `stone`).

## Adding Custom Colors

1. Define shades in CSS (`@theme static` -- the `static` keyword is required):

```css
/* app/assets/css/main.css */
@theme static {
  --color-brand-50: #f0f9ff;
  --color-brand-100: #e0f2fe;
  --color-brand-200: #bae6fd;
  --color-brand-300: #7dd3fc;
  --color-brand-400: #38bdf8;
  --color-brand-500: #3b82f6;
  --color-brand-600: #2563eb;
  --color-brand-700: #1d4ed8;
  --color-brand-800: #1e40af;
  --color-brand-900: #1e3a8a;
  --color-brand-950: #172554;
}
```

All 11 shades (50 through 950) must be defined.

2. Register the semantic color in `nuxt.config.ts`:

```ts
export default defineNuxtConfig({
  ui: {
    theme: {
      colors: ['primary', 'secondary', 'tertiary', 'success', 'info', 'warning', 'error'],
    },
  },
})
```

3. Assign in `app.config.ts`:

```ts
export default defineAppConfig({
  ui: {
    colors: {
      primary: 'brand',    // use custom color as primary
      tertiary: 'indigo',  // new semantic color
    },
  },
})
```

## CSS Variable Design Tokens

Nuxt UI generates CSS variables that adapt for light/dark mode automatically.

### Text Utilities

| Class | Light Shade | Dark Shade | Use |
|-------|-------------|------------|-----|
| `text-dimmed` | neutral-400 | neutral-500 | Placeholders, hints |
| `text-muted` | neutral-500 | neutral-400 | Secondary text |
| `text-toned` | neutral-600 | neutral-300 | Subtitles |
| `text-default` | neutral-700 | neutral-200 | Body text |
| `text-highlighted` | neutral-900 | neutral-100 | Headings, emphasis |
| `text-inverted` | neutral-50 | neutral-950 | On dark/light backgrounds |

### Background Utilities

| Class | Light | Dark | Use |
|-------|-------|------|-----|
| `bg-default` | white | neutral-900 | Page background |
| `bg-muted` | neutral-50 | neutral-800 | Subtle sections |
| `bg-elevated` | white | neutral-800 | Cards, modals |
| `bg-accented` | neutral-100 | neutral-700 | Hover states |
| `bg-inverted` | neutral-900 | neutral-100 | Inverted sections |

### Border Utilities

| Class | Light | Dark |
|-------|-------|------|
| `border-default` | neutral-200 | neutral-800 |
| `border-muted` | neutral-100 | neutral-800 |
| `border-accented` | neutral-200 | neutral-700 |
| `border-inverted` | neutral-900 | neutral-100 |

### Global Variables

```css
:root {
  --ui-radius: 0.25rem;       /* Base border radius */
  --ui-container: 80rem;       /* Container max-width */
  --ui-header-height: 4rem;    /* Header height */
}
```

### Overriding Primary Shade

```css
:root {
  --ui-primary: var(--ui-color-primary-700);
}
.dark {
  --ui-primary: var(--ui-color-primary-200);
}
```

### Solid Black/White Primary

```css
:root {
  --ui-primary: black;
}
.dark {
  --ui-primary: white;
}
```

## Tailwind Variants (Component Theming)

Components use the Tailwind Variants API with `slots`, `variants`, `compoundVariants`, and `defaultVariants`. Uses `tailwind-merge` internally to resolve class conflicts.

### Component Theme Structure

```ts
// Each component defines its theme like this:
export default {
  slots: {
    root: 'relative',
    base: 'px-4 py-2',
    icon: 'size-5',
  },
  variants: {
    color: {
      primary: { base: 'bg-primary text-inverted' },
      neutral: { base: 'bg-neutral text-default' },
    },
    size: {
      sm: { base: 'text-sm', icon: 'size-4' },
      md: { base: 'text-base', icon: 'size-5' },
      lg: { base: 'text-lg', icon: 'size-6' },
    },
  },
  defaultVariants: {
    color: 'primary',
    size: 'md',
  },
}
```

### Override Levels (lowest to highest priority)

**1. Global override via `app.config.ts`:**

```ts
export default defineAppConfig({
  ui: {
    button: {
      slots: {
        base: 'font-bold rounded-full',
      },
      variants: {
        size: {
          md: { base: 'px-6 py-3' },
        },
      },
      compoundVariants: [{
        color: 'neutral',
        variant: 'outline',
        class: { base: 'ring-2' },
      }],
      defaultVariants: {
        color: 'neutral',
        variant: 'outline',
      },
    },
  },
})
```

**2. Scoped override via `<UTheme>` component:**

```vue
<UTheme :ui="{
  button: { slots: { base: 'rounded-full' } },
  input: { slots: { root: 'w-full' } },
}">
  <UButton label="Rounded" />
  <UInput placeholder="Full width..." />
</UTheme>
```

Propagates through entire component tree. Nestable (innermost wins).

**3. Per-instance override via `ui` prop:**

```vue
<UButton
  icon="i-lucide-rocket"
  color="neutral"
  variant="outline"
  :ui="{ leadingIcon: 'text-primary' }"
/>
```

**4. `class` prop (overrides root/base slot):**

```vue
<UButton class="font-bold" label="Click" />
```

### Theme Structure Patterns

Components use one of two patterns. Your overrides must match.

**Pattern 1: Slots-based** (Button, Card, Input, Select, most components):

```ts
// ✅ Correct
ui: { button: { slots: { base: 'font-bold' } } }

// ❌ Wrong
ui: { button: { base: 'font-bold' } }
```

**Pattern 2: Flat base** (Container, Skeleton, Form, Main):

```ts
// ✅ Correct
ui: { container: { base: 'max-w-lg' } }

// ❌ Wrong
ui: { container: { slots: { base: 'max-w-lg' } } }
```

Check the component's Theme section in the docs to determine which pattern it uses.

## Runtime Theme Switching

```ts
const appConfig = useAppConfig()

function switchToPurple() {
  updateAppConfig({
    ui: {
      ...appConfig.ui,
      colors: {
        primary: 'purple',
      },
    },
  })
}
```
