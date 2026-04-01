# Frontend Integration Guide — Lucide React Icons

This guide explains how to render icons on your frontend from the values stored by the Contentstack marketplace app. The app handles icon selection in the CMS; this guide covers displaying those icons to visitors.

## How Icons Are Stored

### Custom Field

The custom field stores a single value whose shape depends on the format chosen in App Configuration:

| Format | Stored Value | Type |
|---|---|---|
| kebab-case | `"credit-card"` | string |
| camelCase | `"creditCard"` | string |
| PascalCase | `"CreditCard"` | string |
| JSON | `{ "name": "credit-card" }` | object |

### JSON RTE

In JSON RTE content, icons are stored as inline Slate nodes:

```json
{
  "type": "lucide-icon",
  "attrs": {
    "icon-name": "credit-card"
  },
  "children": [{ "text": "" }]
}
```

The `icon-name` attribute is always in kebab-case regardless of the app configuration format setting.

## Setup

Install lucide-react in your frontend project:

```bash
npm install lucide-react
```

## Rendering Custom Field Icons

### Normalize the Stored Value

Since the stored format varies by configuration, normalize to kebab-case first:

```ts
function toKebabCase(str: string): string {
  return str
    .replace(/([a-z0-9])([A-Z])/g, '$1-$2')
    .replace(/([A-Z])([A-Z][a-z])/g, '$1-$2')
    .toLowerCase();
}

function getIconName(fieldData: unknown): string | null {
  if (!fieldData) return null;
  if (typeof fieldData === 'string') return toKebabCase(fieldData);
  if (typeof fieldData === 'object' && fieldData !== null && 'name' in fieldData) {
    return (fieldData as { name: string }).name;
  }
  return null;
}
```

### React Component (Dynamic)

Use `lucide-react/dynamic` to render any icon by name at runtime:

```tsx
import { DynamicIcon, type IconName } from 'lucide-react/dynamic';

interface ContentstackIconProps {
  fieldData: unknown;
  size?: number;
  className?: string;
}

export function ContentstackIcon({ fieldData, size = 24, className }: ContentstackIconProps) {
  const name = getIconName(fieldData);
  if (!name) return null;
  return <DynamicIcon name={name as IconName} size={size} className={className} />;
}
```

**Usage:**

```tsx
// entry.icon comes from a Contentstack custom field
<ContentstackIcon fieldData={entry.icon} size={32} />
```

### React Component (Static / Tree-Shakeable)

If you know which icons your content uses and want smaller bundles, import them directly:

```tsx
import { CreditCard, ShoppingCart, User } from 'lucide-react';

const iconMap: Record<string, React.ComponentType<{ size?: number }>> = {
  'credit-card': CreditCard,
  'shopping-cart': ShoppingCart,
  'user': User,
};

export function ContentstackIcon({ fieldData, size = 24 }: { fieldData: unknown; size?: number }) {
  const name = getIconName(fieldData);
  if (!name || !iconMap[name]) return null;
  const Icon = iconMap[name];
  return <Icon size={size} />;
}
```

## Rendering JSON RTE Icons

When rendering JSON RTE content, check for `lucide-icon` nodes. If you use `@contentstack/utils` or a custom Slate renderer, add a handler for this node type.

### Custom Node Renderer

```tsx
import { DynamicIcon, type IconName, iconNames } from 'lucide-react/dynamic';

export function LucideIconNode({ node }: { node: any }) {
  const iconName = node?.attrs?.['icon-name'];
  if (!iconName || !iconNames.includes(iconName as IconName)) return null;

  return (
    <span style={{ display: 'inline-flex', alignItems: 'center', verticalAlign: 'middle' }}>
      <DynamicIcon name={iconName as IconName} size={18} />
    </span>
  );
}
```

Register this component in your RTE renderer for the `lucide-icon` node type.

### With @contentstack/utils

If you use the Contentstack Utils SDK for JSON RTE rendering:

```tsx
import ContentstackUtils from '@contentstack/utils';

const renderOption = {
  lucide-icon: (node: any, next: any) => {
    const name = node?.attrs?.['icon-name'];
    // Return an HTML string or handle in your framework
    return `<span data-lucide-icon="${name}" class="lucide-icon-placeholder"></span>`;
  },
};

// Then hydrate placeholders client-side with lucide-react
```

## Non-React Frontends

If you're not using React, you can use the [lucide](https://www.npmjs.com/package/lucide) vanilla JS library or [lucide-static](https://www.npmjs.com/package/lucide-static) for SVG strings:

### Vanilla JS

```js
import { createIcons, icons } from 'lucide';

// After rendering your page content:
document.querySelectorAll('[data-icon]').forEach((el) => {
  const name = el.getAttribute('data-icon');
  el.innerHTML = `<i data-lucide="${name}"></i>`;
});
createIcons();
```

### SVG Strings (Server-Side)

```js
import { icons } from 'lucide-static';

function renderIcon(name) {
  return icons[name] || '';
}
```

## Testing

To verify your integration, create an entry with the icon picker, select an icon (e.g. "heart"), then check:

```js
// Fetch the entry via Contentstack Delivery API
const entry = await stack.contentType('page').entry('...').fetch();

// Custom field value (depends on configured format)
console.log(entry.icon);
// "heart" (kebab), "Heart" (pascal), { name: "heart" } (json)

// JSON RTE — look for lucide-icon nodes in the rich text JSON
console.log(JSON.stringify(entry.body, null, 2));
```

## Notes

- `DynamicIcon` from `lucide-react/dynamic` loads icons at runtime and includes the full icon set in the bundle (~200KB). For production apps with a known set of icons, prefer static imports.
- The JSON RTE `icon-name` attribute is always kebab-case — no normalization needed.
- Icons are purely decorative SVGs. Consider adding `aria-hidden="true"` or meaningful `aria-label` attributes for accessibility.
