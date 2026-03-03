# Nuxt 4 Project Structure

## The `app/` Directory

Nuxt 4 moves all application code into an `app/` directory by default. The `srcDir` changed from `.` (project root) to `app/`. This separates app code from root config files, `node_modules/`, `.git/`, and `server/`.

Benefits:
- Faster file watchers (avoids scanning `.git/` and `node_modules/`)
- Clear separation between client and server code
- Better IDE type-safety with separate TypeScript contexts

Migration is not required -- Nuxt auto-detects root-level `pages/` etc. and works with the legacy flat structure.

## Standard Directory Layout

```
my-nuxt-app/
├── app/                          # Application source (srcDir)
│   ├── assets/                   # Uncompiled assets (CSS, images, fonts)
│   │   └── css/
│   │       └── main.css          # Tailwind CSS entry point
│   ├── components/               # Auto-imported Vue components
│   │   ├── AppHeader.vue
│   │   └── ui/                   # Nested = prefix: <UiCard />
│   │       └── Card.vue
│   ├── composables/              # Auto-imported composables
│   │   └── useAuth.ts
│   ├── layouts/                  # Layout components
│   │   ├── default.vue
│   │   └── admin.vue
│   ├── middleware/                # Route middleware
│   │   └── auth.ts
│   ├── pages/                    # File-based routing
│   │   ├── index.vue             # /
│   │   ├── about.vue             # /about
│   │   └── users/
│   │       ├── index.vue         # /users
│   │       └── [id].vue          # /users/:id
│   ├── plugins/                  # Nuxt plugins
│   │   └── analytics.ts
│   ├── utils/                    # Auto-imported utility functions
│   │   └── format.ts
│   ├── app.vue                   # Root component
│   ├── app.config.ts             # Runtime app config (theme, UI)
│   └── error.vue                 # Error page
├── content/                      # Nuxt Content files (if using @nuxt/content)
├── public/                       # Static files served at /
│   └── favicon.ico
├── shared/                       # Code shared between app and server
│   ├── types/                    # Auto-imported in both contexts
│   │   └── index.ts
│   └── utils/                    # Auto-imported in both contexts
│       └── capitalize.ts
├── server/                       # Server-side code (Nitro)
│   ├── api/                      # API routes (/api/*)
│   │   └── hello.get.ts
│   ├── middleware/                # Server middleware
│   │   └── log.ts
│   ├── plugins/                  # Nitro plugins
│   │   └── db.ts
│   ├── routes/                   # Server routes (non-API)
│   │   └── sitemap.xml.ts
│   └── utils/                    # Server-only utilities
│       └── db.ts
├── .nuxt/                        # Build output (gitignored)
├── nuxt.config.ts                # Nuxt configuration
├── package.json
└── tsconfig.json
```

## Auto-Import Directories

| Directory | Auto-imported In | Alias |
|-----------|-----------------|-------|
| `app/components/` | App (Vue) | - |
| `app/composables/` | App (Vue) | - |
| `app/utils/` | App (Vue) | - |
| `server/utils/` | Server only | `#server` |
| `shared/utils/` | Both app and server | `#shared` |
| `shared/types/` | Both app and server | `#shared` |

Only files directly inside `shared/utils/` and `shared/types/` are auto-imported. Deeper nesting requires explicit imports using the `#shared` alias.

## Path Aliases

| Alias | Points to | Example |
|-------|-----------|---------|
| `~/` | `app/` (srcDir) | `~/components/MyButton.vue` |
| `@/` | `app/` (srcDir) | `@/assets/css/main.css` |
| `#shared` | `shared/` | `import { capitalize } from '#shared/capitalize'` |
| `#server` | `server/` | Available in server context only |
| `#imports` | Auto-imports | `import { ref, useFetch } from '#imports'` |

## Component Auto-Import Naming

Components are named based on their file path relative to `components/`:

```
components/
├── AppHeader.vue          → <AppHeader />
├── ui/
│   └── Card.vue           → <UiCard />
├── base/
│   └── button/
│       └── Icon.vue       → <BaseButtonIcon />
```

Use `defineOptions({ name: 'MyName' })` to override the auto-generated name.

## TypeScript Configuration

Nuxt 4 generates separate TypeScript configs per context:

- `.nuxt/tsconfig.json` -- Main config
- `.nuxt/tsconfig.app.json` -- App context
- `.nuxt/tsconfig.server.json` -- Server context
- `.nuxt/tsconfig.shared.json` -- Shared context

Your root `tsconfig.json` extends from `.nuxt/tsconfig.json`:

```json
{
  "extends": "./.nuxt/tsconfig.json"
}
```

`noUncheckedIndexedAccess` is `true` by default in Nuxt 4 (arrays and objects need explicit undefined checks).

## Creating a Fresh Nuxt 4 Project

```bash
npx nuxi init my-app
cd my-app
pnpm install
pnpm dev
```

This scaffolds a Nuxt 4 project with the `app/` directory structure by default.
