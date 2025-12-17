# Theme Customization

lum-ui uses a powerful theming system with CSS variables and full Tailwind integration.

## Default Theme

The default theme is a modern dark-first design with gradient aesthetics:

```typescript
import { defaultTheme } from "jsr:@aspect/lum-ui/theme";

// Returns ThemeConfig with all default values
console.log(defaultTheme);
```

## Creating Custom Themes

Use `createTheme()` to customize the design system:

```typescript
import { createTheme } from "jsr:@aspect/lum-ui/theme";

const myTheme = createTheme({
  brand: {
    primary: "#FF4D8D",
    secondary: "#8B5CF6",
    accent: "#FF8C00",
    gradient: {
      from: "#FF8C00",
      via: "#FF4D8D",
      to: "#8B5CF6"
    }
  },
  surface: {
    0: "#0A0A0F", // Base background
    1: "#12121A", // Cards
    2: "#1A1A24", // Elevated
    3: "#24242F"  // Hover states
  },
  text: {
    primary: "#FFFFFF",
    secondary: "#D4D4D8",
    muted: "#A1A1AA",
    subtle: "#71717A"
  },
  border: {
    default: "rgba(255, 255, 255, 0.05)",
    hover: "rgba(255, 77, 141, 0.2)",
    focus: "#FF4D8D"
  },
  status: {
    success: "#10B981",
    warning: "#F59E0B",
    error: "#EF4444",
    info: "#06B6D4"
  },
  radius: {
    sm: "6px",
    md: "10px",
    lg: "16px",
    full: "9999px"
  }
});

// Use in your Head component
const html = `
  <style>${myTheme.cssVariables}</style>
  <script>${myTheme.tailwindConfig}</script>
`;
```

## CSS Variables

The theme generates CSS variables you can use directly:

```css
.my-element {
  background: var(--surface-1);
  color: var(--text-primary);
  border: 1px solid var(--border-default);
}
```

## Utility Classes

Pre-built utility objects for common patterns:

### Gradients

```typescript
import { gradients } from "jsr:@aspect/lum-ui/theme";

// Use in Tailwind classes
const html = `<div class="bg-gradient-to-r ${gradients.brand}">...</div>`;
```

### Glass Morphism

```typescript
import { glass } from "jsr:@aspect/lum-ui/theme";

const html = `<div class="${glass.base} ${glass.hover}">...</div>`;
```

### Effects

```typescript
import { effects } from "jsr:@aspect/lum-ui/theme";

const html = `<div class="${effects.glow}">...</div>`;
```

## TypeScript Types

```typescript
import type { Theme, ThemeConfig } from "jsr:@aspect/lum-ui/theme";

const config: ThemeConfig = { /* ... */ };
const theme: Theme = createTheme(config);
```
