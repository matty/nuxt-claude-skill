# Nuxt UI v4 Component Reference

125+ production-ready components organized by category. All components use the `U` prefix by default.

## Layout

| Component | Description |
|-----------|-------------|
| `UApp` | **Required** wrapper for Toast, Tooltip, overlays |
| `UContainer` | Center and constrain content width |
| `UError` | Pre-built error page with NuxtError support |
| `UFooter` | Responsive footer |
| `UHeader` | Responsive header |
| `UMain` | Main element filling viewport height |
| `UTheme` | Scoped component theme override |

## Element

| Component | Description |
|-----------|-------------|
| `UAlert` | Callout to draw attention |
| `UAvatar` | Image with fallback and Nuxt Image support |
| `UAvatarGroup` | Stack multiple avatars |
| `UBadge` | Status or category label |
| `UBanner` | Top-of-page information banner |
| `UButton` | Button, link, or action trigger |
| `UCalendar` | Date picker (single, multiple, range) |
| `UCard` | Content container with header, body, footer |
| `UChip` | Numeric indicator or state badge |
| `UCollapsible` | Toggle content visibility |
| `UFieldGroup` | Group button-like elements together |
| `UIcon` | Iconify or custom component icon |
| `UKbd` | Keyboard key display |
| `UProgress` | Task progress indicator |
| `USeparator` | Horizontal or vertical divider |
| `USkeleton` | Loading placeholder |

## Form

| Component | Description |
|-----------|-------------|
| `UCheckbox` | Toggle checked/unchecked |
| `UCheckboxGroup` | Multi-select checklist |
| `UColorPicker` | Color selection |
| `UFileUpload` | File upload input |
| `UForm` | Form with built-in validation |
| `UFormField` | Validation wrapper for form elements |
| `UInput` | Text input |
| `UInputDate` | Date input (v4.2+) |
| `UInputMenu` | Autocomplete with suggestions |
| `UInputNumber` | Numeric input with range |
| `UInputTags` | Tag input |
| `UInputTime` | Time input (v4.2+) |
| `UPinInput` | PIN code input |
| `URadioGroup` | Single-select radio buttons |
| `USelect` | Dropdown select |
| `USelectMenu` | Advanced searchable select |
| `USlider` | Numeric range slider |
| `USwitch` | On/off toggle |
| `UTextarea` | Multi-line text input |

## Navigation

| Component | Description |
|-----------|-------------|
| `UBreadcrumb` | Navigation hierarchy |
| `UCommandPalette` | Full-text search command palette (Fuse.js) |
| `UFooterColumns` | Footer link columns |
| `ULink` | Enhanced `<NuxtLink>` wrapper |
| `UNavigationMenu` | Horizontal or vertical nav menu |
| `UPagination` | Page navigation |
| `UStepper` | Multi-step progress indicator |
| `UTabs` | Tab panels |

## Overlay

| Component | Description |
|-----------|-------------|
| `UContextMenu` | Right-click action menu |
| `UDrawer` | Sliding drawer panel |
| `UDropdownMenu` | Click-triggered action menu |
| `UModal` | Dialog window |
| `UPopover` | Non-modal floating dialog |
| `USlideover` | Side panel overlay |
| `UToast` | Feedback notification |
| `UTooltip` | Hover information popup |

## Data Display

| Component | Description |
|-----------|-------------|
| `UAccordion` | Collapsible content panels |
| `UCarousel` | Embla-powered carousel |
| `UEmpty` | Empty state display (v4.1+) |
| `UMarquee` | Infinite scrolling content |
| `UScrollArea` | Scroll container with virtualization (v4.3+) |
| `UTable` | Data table with sorting and selection |
| `UTimeline` | Event sequence timeline |
| `UTree` | Hierarchical tree view |
| `UUser` | User info (name, description, avatar) |

## Color Mode

| Component | Description |
|-----------|-------------|
| `UColorModeAvatar` | Light/dark mode avatar |
| `UColorModeButton` | Toggle light/dark mode |
| `UColorModeImage` | Light/dark mode image |
| `UColorModeSelect` | System/light/dark select |
| `UColorModeSwitch` | Light/dark mode switch |

## Content (requires @nuxt/content)

| Component | Description |
|-----------|-------------|
| `UContentNavigation` | Accordion-style page navigation |
| `UContentSearch` | Command palette for docs |
| `UContentSearchButton` | Button to open content search |
| `UContentSurround` | Prev/next page links |
| `UContentToc` | Sticky table of contents |

## Dashboard

| Component | Description |
|-----------|-------------|
| `UDashboardGroup` | Dashboard layout container |
| `UDashboardNavbar` | Dashboard responsive navbar |
| `UDashboardPanel` | Resizable dashboard panel |
| `UDashboardResizeHandle` | Panel resize handle |
| `UDashboardSearch` | Dashboard command palette |
| `UDashboardSearchButton` | Dashboard search trigger |
| `UDashboardSidebar` | Resizable/collapsible sidebar |
| `UDashboardSidebarCollapse` | Sidebar collapse button |
| `UDashboardSidebarToggle` | Mobile sidebar toggle |
| `UDashboardToolbar` | Toolbar under navbar |

## Page Building

| Component | Description |
|-----------|-------------|
| `UPage` | Grid layout with left/right columns |
| `UPageAnchors` | Anchor list |
| `UPageAside` | Sticky side navigation |
| `UPageBody` | Main page content |
| `UPageCard` | Styled card with title and link |
| `UPageColumns` | Responsive multi-column layout |
| `UPageCta` | Call to action section |
| `UPageFeature` | Feature showcase |
| `UPageGrid` | Responsive grid |
| `UPageHeader` | Page header |
| `UPageHero` | Hero section |
| `UPageLinks` | Link list |
| `UPageList` | Vertical content list |
| `UPageLogos` | Logo display |
| `UPageSection` | Content section |

## Blog & Marketing

| Component | Description |
|-----------|-------------|
| `UAuthForm` | Login/register/reset form |
| `UBlogPost` | Blog article card |
| `UBlogPosts` | Blog post grid |
| `UChangelogVersion` | Changelog entry |
| `UChangelogVersions` | Changelog timeline |
| `UPricingPlan` | Pricing plan card |
| `UPricingPlans` | Pricing plan grid |
| `UPricingTable` | Feature comparison table |

## Chat / AI

| Component | Description |
|-----------|-------------|
| `UChatMessage` | Chat message with avatar and actions |
| `UChatMessages` | Message list (works with Vercel AI SDK) |
| `UChatPalette` | Chatbot overlay interface |
| `UChatPrompt` | Enhanced textarea for AI prompts |
| `UChatPromptSubmit` | Submit button with status handling |

## Editor (v4.3+)

| Component | Description |
|-----------|-------------|
| `UEditor` | TipTap rich text editor (markdown, HTML, JSON) |
| `UEditorDragHandle` | Block drag-and-drop handle |
| `UEditorEmojiMenu` | Emoji picker (`:` trigger) |
| `UEditorMentionMenu` | Mention menu (`@` trigger) |
| `UEditorSuggestionMenu` | Command menu (`/` trigger) |
| `UEditorToolbar` | Fixed, bubble, or floating toolbar |

## Other

| Component | Description |
|-----------|-------------|
| `ULocaleSelect` | Locale switcher select |

## Common Component Patterns

### Button

```vue
<UButton label="Click me" />
<UButton icon="i-lucide-plus" label="Add" color="primary" variant="solid" />
<UButton icon="i-lucide-trash" color="error" variant="ghost" />
<UButton to="/about" label="About" variant="link" />
<UButton loading label="Saving..." />
```

### Card

```vue
<UCard>
  <template #header>
    <h3 class="text-highlighted font-semibold">Title</h3>
  </template>
  <p class="text-muted">Card content</p>
  <template #footer>
    <UButton label="Action" />
  </template>
</UCard>
```

### Table

```vue
<script setup lang="ts">
const columns = [
  { key: 'name', label: 'Name', sortable: true },
  { key: 'email', label: 'Email' },
  { key: 'actions', label: '' },
]
const rows = [
  { name: 'Alice', email: 'alice@example.com' },
  { name: 'Bob', email: 'bob@example.com' },
]
</script>

<template>
  <UTable :columns="columns" :rows="rows">
    <template #actions-cell="{ row }">
      <UButton icon="i-lucide-pencil" variant="ghost" size="xs" />
    </template>
  </UTable>
</template>
```

### Lazy Loading Components

Prefix any component with `Lazy` to lazy-load it:

```vue
<LazyUModal v-model:open="open">
  <p>This modal is lazy loaded</p>
</LazyUModal>
```
