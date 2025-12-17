# Components

Core UI components for building interfaces.

## Overview

- [Button](#button)
- [Card](#card)
- [Badge](#badge)
- [Alert](#alert)
- [Input](#input)
- [Avatar](#avatar)
- [Spinner](#spinner)
- [StatCard](#statcard)
- [Divider](#divider)

---

## Button

Button component

### Preview

![Button](../screenshots/Button-Primary.png)

### Props

| Prop | Type | Required | Description |
|------|------|----------|-------------|
| `text` | `string` | ✅ | |
| `variant` | `"primary" | "secondary" | "ghost" | "danger" | "success"` | ❌ | |
| `size` | `"sm" | "md" | "lg"` | ❌ | |
| `icon` | `keyof typeof icons` | ❌ | |
| `iconPosition` | `"left" | "right"` | ❌ | |
| `fullWidth` | `boolean` | ❌ | |
| `disabled` | `boolean` | ❌ | |
| `type` | `"button" | "submit"` | ❌ | |
| `onClick` | `string` | ❌ | |
| `href` | `string` | ❌ | |
| `class` | `string` | ❌ | |

### Example

```typescript
Button({
  text: "Click me",
  variant: "primary",
  size: "md",
  icon: "check"
})
```

---

## Card

Card component

### Preview

![Card](../screenshots/Card.png)

### Props

| Prop | Type | Required | Description |
|------|------|----------|-------------|
| `title` | `string` | ❌ | |
| `subtitle` | `string` | ❌ | |
| `icon` | `string` | ❌ | |
| `status` | `{ text: string` | ❌ | |

### Example

```typescript
Card({
  title: "Welcome",
  subtitle: "Getting started",
  children: "<p>Card content here</p>"
})
```

---

## Badge

Badge component

### Preview

![Badge](../screenshots/Badge-Success.png)

### Props

| Prop | Type | Required | Description |
|------|------|----------|-------------|
| `text` | `string` | ✅ | |
| `color` | `"default" | "success" | "warning" | "error" | "info" | "brand"` | ❌ | |
| `size` | `"sm" | "md"` | ❌ | |
| `dot` | `boolean` | ❌ | |

### Example

```typescript
Badge({ /* props */ })
```

---

## Alert

Alert component

### Preview

![Alert](../screenshots/Alert-Success.png)

### Props

| Prop | Type | Required | Description |
|------|------|----------|-------------|
| `type` | `"success" | "warning" | "error" | "info"` | ✅ | |
| `title` | `string` | ❌ | |
| `message` | `string` | ✅ | |
| `dismissible` | `boolean` | ❌ | |

### Example

```typescript
Alert({
  type: "success",
  title: "Success!",
  message: "Operation completed"
})
```

---

## Input

Input component

### Preview

![Input](../screenshots/Input.png)

### Props

| Prop | Type | Required | Description |
|------|------|----------|-------------|
| `name` | `string` | ✅ | |
| `type` | `string` | ❌ | |
| `placeholder` | `string` | ❌ | |
| `label` | `string` | ❌ | |
| `required` | `boolean` | ❌ | |
| `disabled` | `boolean` | ❌ | |
| `value` | `string` | ❌ | |
| `icon` | `keyof typeof icons` | ❌ | |
| `class` | `string` | ❌ | |
| `helpText` | `string` | ❌ | |
| `error` | `string` | ❌ | |

### Example

```typescript
Input({ /* props */ })
```

---

## Avatar

Avatar component

### Preview

![Avatar](../screenshots/Avatar.png)

### Props

| Prop | Type | Required | Description |
|------|------|----------|-------------|
| `name` | `string` | ❌ | |
| `email` | `string` | ❌ | |
| `src` | `string` | ❌ | |
| `size` | `"sm" | "md" | "lg" | "xl"` | ❌ | |

### Example

```typescript
Avatar({ /* props */ })
```

---

## Spinner

Spinner component

### Preview

![Spinner](../screenshots/Spinner.png)

### Props

| Prop | Type | Required | Description |
|------|------|----------|-------------|
| `size` | `"sm" | "md" | "lg"` | ❌ | |
| `text` | `string` | ❌ | |

### Example

```typescript
Spinner({ /* props */ })
```

---

## StatCard

StatCard component

### Preview

![StatCard](../screenshots/StatCard.png)

### Props

| Prop | Type | Required | Description |
|------|------|----------|-------------|
| `label` | `string` | ✅ | |
| `value` | `string` | ✅ | |
| `subtext` | `string` | ❌ | |
| `status` | `"online" | "offline" | "warning"` | ❌ | |

### Example

```typescript
StatCard({ /* props */ })
```

---

## Divider

Divider

### Props

| Prop | Type | Required | Description |
|------|------|----------|-------------|

### Example

```typescript
Divider({ /* props */ })
```

---

