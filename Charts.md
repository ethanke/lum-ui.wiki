# Charts

Pure SVG chart components with zero dependencies.

## Available Charts

- [LineChart](#linechart)
- [BarChart](#barchart)
- [AreaChart](#areachart)
- [DonutChart](#donutchart)
- [GaugeChart](#gaugechart)
- [Sparkline](#sparkline)
- [ProgressBar](#progressbar)
- [TimeSeriesChart](#timeserieschart)

---

## LineChart

LineChart component

### Preview

![LineChart](../screenshots/LineChart.png)

### Props

| Prop | Type | Required |
|------|------|----------|
| `data` | `{ label: string` | ✅ |

### Example

```typescript
LineChart({
  data: [
    { label: "Jan", value: 100 },
    { label: "Feb", value: 150 },
    { label: "Mar", value: 200 }
  ],
  height: 300
})
```

---

## BarChart

BarChart component

### Preview

![BarChart](../screenshots/BarChart.png)

### Props

| Prop | Type | Required |
|------|------|----------|
| `data` | `{ label: string | number` | ✅ |

### Example

```typescript
BarChart({ /* props */ })
```

---

## AreaChart

AreaChart component

### Props

| Prop | Type | Required |
|------|------|----------|
| `data` | `{ label: string` | ✅ |

### Example

```typescript
AreaChart({ /* props */ })
```

---

## DonutChart

DonutChart component

### Preview

![DonutChart](../screenshots/DonutChart.png)

### Props

| Prop | Type | Required |
|------|------|----------|
| `data` | `{ label: string` | ✅ |

### Example

```typescript
DonutChart({ /* props */ })
```

---

## GaugeChart

GaugeChart component

### Preview

![GaugeChart](../screenshots/GaugeChart.png)

### Props

| Prop | Type | Required |
|------|------|----------|
| `value` | `number` | ✅ |
| `max` | `number` | ❌ |
| `size` | `number` | ❌ |
| `label` | `string` | ❌ |
| `color` | `"default" | "success" | "warning" | "error" | "auto"` | ❌ |

### Example

```typescript
GaugeChart({ /* props */ })
```

---

## Sparkline

Sparkline component

### Props

| Prop | Type | Required |
|------|------|----------|
| `data` | `number[]` | ✅ |
| `width` | `number` | ❌ |
| `height` | `number` | ❌ |
| `color` | `string` | ❌ |

### Example

```typescript
Sparkline({ /* props */ })
```

---

## ProgressBar

ProgressBar component

### Preview

![ProgressBar](../screenshots/ProgressBar.png)

### Props

| Prop | Type | Required |
|------|------|----------|
| `value` | `number` | ✅ |
| `max` | `number` | ❌ |
| `color` | `"default" | "success" | "warning" | "error"` | ❌ |
| `showLabel` | `boolean` | ❌ |
| `size` | `"sm" | "md"` | ❌ |

### Example

```typescript
ProgressBar({ /* props */ })
```

---

## TimeSeriesChart

TimeSeriesChart component

### Props

| Prop | Type | Required |
|------|------|----------|

### Example

```typescript
TimeSeriesChart({ /* props */ })
```

---

