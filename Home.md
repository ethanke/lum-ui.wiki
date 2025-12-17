# lum-ui

> Modern, lightweight UI component library for Deno + HTMX + Alpine.js

[![JSR](https://jsr.io/badges/@aspect/lum-ui)](https://jsr.io/@aspect/lum-ui)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](https://opensource.org/licenses/MIT)

## Overview

**lum-ui** is a server-side rendered UI component library designed for building fast, modern web applications with:

- 🎨 **Template String Components** - No JSX, pure TypeScript
- 🚀 **Zero Build Step** - Works directly with Deno
- 🎯 **HTMX + Alpine.js** - Minimal JavaScript, maximum interactivity
- 🌈 **Customizable Theme** - Dark-first design with gradient aesthetics
- 📊 **Built-in Charts** - Pure SVG charts, no external dependencies
- 🎪 **Rich Components** - 50+ components for dashboards, forms, data viz

## Quick Start

```typescript
import { Button, Card, LineChart } from "jsr:@aspect/lum-ui@^0.1.0";

const html = Card({
  title: "Dashboard",
  children: `
    ${Button({ text: "Action", variant: "primary" })}
    ${LineChart({ data: [...], height: 300 })}
  `
});
```

## Installation

```bash
deno add @aspect/lum-ui
```

Or use directly:
```typescript
import * as ui from "jsr:@aspect/lum-ui@^0.1.0";
```

## Features

### 🎨 Theme System
Fully customizable dark-first theme with CSS variables:
```typescript
import { createTheme } from "jsr:@aspect/lum-ui/theme";

const myTheme = createTheme({
  brand: {
    primary: "#FF4D8D",
    secondary: "#8B5CF6",
    accent: "#FF8C00"
  }
});
```

### 📦 Component Categories

- **[Components](Components)** - Buttons, Cards, Badges, Alerts, Inputs
- **[Charts](Charts)** - Line, Bar, Area, Donut, Gauge, Sparkline
- **[Tables](Tables)** - Data tables, status indicators, activity lists
- **[Metrics](Metrics)** - Metric cards, progress rings, chart cards
- **[Layouts](Layouts)** - Page headers, grids, sections, containers

### 🎯 Stack

- **Deno** - Modern JavaScript runtime
- **HTMX** - HTML over the wire
- **Alpine.js** - Minimal JavaScript framework
- **Tailwind CSS** - Utility-first styling

## Documentation

- [Getting Started](Getting-Started)
- [Components Reference](Components)
- [Theme Customization](Theme)
- [Examples](Examples)

## License

MIT © [Aspect](https://github.com/ethanke/lum-ui)
