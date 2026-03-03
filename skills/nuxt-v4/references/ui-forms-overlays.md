# Forms, Validation & Overlays

## Form Component

`UForm` integrates with Zod, Valibot, Yup, or Joi for validation.

### Basic Form with Zod

```vue
<script setup lang="ts">
import { z } from 'zod'

const schema = z.object({
  name: z.string().min(2, 'Name must be at least 2 characters'),
  email: z.string().email('Invalid email address'),
  age: z.number().min(18, 'Must be 18 or older'),
})

type Schema = z.infer<typeof schema>

const state = reactive<Partial<Schema>>({
  name: '',
  email: '',
  age: undefined,
})

async function onSubmit() {
  // state is validated before this runs
  console.log('Submitted:', state)
}
</script>

<template>
  <UForm :schema="schema" :state="state" @submit="onSubmit">
    <UFormField label="Name" name="name">
      <UInput v-model="state.name" placeholder="Enter name" />
    </UFormField>

    <UFormField label="Email" name="email">
      <UInput v-model="state.email" type="email" placeholder="Enter email" />
    </UFormField>

    <UFormField label="Age" name="age">
      <UInputNumber v-model="state.age" placeholder="Enter age" />
    </UFormField>

    <UButton type="submit" label="Submit" />
  </UForm>
</template>
```

### Form with Valibot

```vue
<script setup lang="ts">
import * as v from 'valibot'

const schema = v.object({
  email: v.pipe(v.string(), v.email('Invalid email')),
  password: v.pipe(v.string(), v.minLength(8, 'Min 8 characters')),
})

type Schema = v.InferOutput<typeof schema>

const state = reactive<Partial<Schema>>({
  email: '',
  password: '',
})
</script>

<template>
  <UForm :schema="schema" :state="state" @submit="onSubmit">
    <UFormField label="Email" name="email">
      <UInput v-model="state.email" type="email" />
    </UFormField>
    <UFormField label="Password" name="password">
      <UInput v-model="state.password" type="password" />
    </UFormField>
    <UButton type="submit" label="Log in" />
  </UForm>
</template>
```

### FormField

Wraps form inputs to display labels, help text, hints, and validation errors.

```vue
<UFormField
  label="Username"
  name="username"
  description="Choose a unique username"
  hint="Required"
  help="3-20 characters, letters and numbers only"
>
  <UInput v-model="state.username" />
</UFormField>
```

### Programmatic Validation

```vue
<script setup lang="ts">
const form = useTemplateRef('form')

async function validateAndSubmit() {
  // Validate all fields
  await form.value?.validate()

  // Validate specific fields
  await form.value?.validate({ name: true, email: true })

  // Clear errors
  form.value?.clear()

  // Clear specific field
  form.value?.clear('email')
}
</script>

<template>
  <UForm ref="form" :schema="schema" :state="state">
    <!-- fields -->
  </UForm>
</template>
```

## Common Form Patterns

### Select with Options

```vue
<script setup lang="ts">
const options = [
  { label: 'Admin', value: 'admin' },
  { label: 'User', value: 'user' },
  { label: 'Guest', value: 'guest' },
]
</script>

<UFormField label="Role" name="role">
  <USelect v-model="state.role" :options="options" placeholder="Select a role" />
</UFormField>
```

### Searchable Select

```vue
<UFormField label="Country" name="country">
  <USelectMenu
    v-model="state.country"
    :options="countries"
    searchable
    placeholder="Search countries..."
  />
</UFormField>
```

### File Upload

```vue
<UFormField label="Avatar" name="avatar">
  <UFileUpload v-model="state.avatar" accept="image/*" />
</UFormField>
```

### Checkbox Group

```vue
<UFormField label="Permissions" name="permissions">
  <UCheckboxGroup
    v-model="state.permissions"
    :options="[
      { label: 'Read', value: 'read' },
      { label: 'Write', value: 'write' },
      { label: 'Delete', value: 'delete' },
    ]"
  />
</UFormField>
```

## Overlays

### Modal

```vue
<script setup lang="ts">
const open = ref(false)
</script>

<template>
  <UButton label="Open" @click="open = true" />

  <UModal v-model:open="open" title="Confirm Action" description="Are you sure?">
    <template #body>
      <p>This action cannot be undone.</p>
    </template>
    <template #footer>
      <UButton label="Cancel" variant="ghost" @click="open = false" />
      <UButton label="Confirm" color="error" @click="confirm" />
    </template>
  </UModal>
</template>
```

### Slideover

```vue
<UButton label="Settings" @click="open = true" />

<USlideover v-model:open="open" title="Settings" side="right">
  <template #body>
    <SettingsForm />
  </template>
</USlideover>
```

### Drawer

```vue
<UDrawer v-model:open="open" title="Filters">
  <template #body>
    <FilterForm />
  </template>
</UDrawer>
```

### Dropdown Menu

```vue
<UDropdownMenu
  :items="[
    [
      { label: 'Edit', icon: 'i-lucide-pencil', onClick: () => edit() },
      { label: 'Duplicate', icon: 'i-lucide-copy' },
    ],
    [
      { label: 'Delete', icon: 'i-lucide-trash', color: 'error', onClick: () => remove() },
    ],
  ]"
>
  <UButton icon="i-lucide-ellipsis-vertical" variant="ghost" />
</UDropdownMenu>
```

### Context Menu

```vue
<UContextMenu
  :items="[
    [{ label: 'Copy', icon: 'i-lucide-copy' }],
    [{ label: 'Delete', icon: 'i-lucide-trash', color: 'error' }],
  ]"
>
  <div class="p-4 border border-default rounded">
    Right-click here
  </div>
</UContextMenu>
```

### Tooltip

```vue
<UTooltip text="Edit this item">
  <UButton icon="i-lucide-pencil" variant="ghost" />
</UTooltip>
```

### Popover

```vue
<UPopover>
  <UButton label="Details" />

  <template #content>
    <div class="p-4">
      <p>Popover content here</p>
    </div>
  </template>
</UPopover>
```

## Composables

### useToast

```ts
const toast = useToast()

// Success toast
toast.add({
  title: 'Success',
  description: 'Item created successfully.',
  color: 'success',
  icon: 'i-lucide-check-circle',
})

// Error toast
toast.add({
  title: 'Error',
  description: 'Something went wrong.',
  color: 'error',
  icon: 'i-lucide-alert-circle',
})

// With action
toast.add({
  title: 'Item deleted',
  actions: [{
    label: 'Undo',
    onClick: () => undoDelete(),
  }],
})

// Remove all toasts
toast.clear()
```

### useOverlay (Programmatic Overlays)

Open modals, slidevers, and drawers programmatically without template refs.

```ts
const overlay = useOverlay()

// Open a modal with a component
const modal = overlay.create(ConfirmDialog, {
  props: {
    title: 'Delete Item',
    description: 'This cannot be undone.',
  },
})

const result = await modal.open()
// result is whatever the component emits via close()
```

```vue
<!-- ConfirmDialog.vue -->
<script setup lang="ts">
const props = defineProps<{
  title: string
  description: string
}>()

const emit = defineEmits<{
  close: [confirmed: boolean]
}>()
</script>

<template>
  <UModal :title="title" :description="description">
    <template #footer>
      <UButton label="Cancel" variant="ghost" @click="emit('close', false)" />
      <UButton label="Confirm" color="error" @click="emit('close', true)" />
    </template>
  </UModal>
</template>
```

### defineShortcuts

Register keyboard shortcuts:

```ts
defineShortcuts({
  // Simple shortcut
  '?': () => openHelp(),

  // With meta key (Cmd on Mac, Ctrl on Windows/Linux)
  'meta_k': () => openSearch(),

  // With modifiers
  'ctrl_shift_p': () => openCommandPalette(),

  // Escape key
  'escape': () => closeModal(),
})
```

### useScrollspy

Track active section during scrolling (for table of contents):

```ts
const { activeId } = useScrollspy({
  rootMargin: '-64px 0px 0px 0px',
})
```

## Command Palette

```vue
<script setup lang="ts">
const open = ref(false)
const groups = [
  {
    id: 'actions',
    label: 'Actions',
    items: [
      { id: 'new', label: 'New File', icon: 'i-lucide-file-plus', onClick: () => newFile() },
      { id: 'search', label: 'Search', icon: 'i-lucide-search', onClick: () => search() },
    ],
  },
  {
    id: 'navigation',
    label: 'Navigation',
    items: [
      { id: 'home', label: 'Home', icon: 'i-lucide-home', to: '/' },
      { id: 'about', label: 'About', icon: 'i-lucide-info', to: '/about' },
    ],
  },
]

defineShortcuts({ 'meta_k': () => { open.value = true } })
</script>

<template>
  <UModal v-model:open="open">
    <UCommandPalette :groups="groups" placeholder="Type a command..." />
  </UModal>
</template>
```
