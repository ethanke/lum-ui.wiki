# Examples

Real-world examples using lum-ui components.

## Complete Dashboard

```typescript
import { Hono } from "https://deno.land/x/hono/mod.ts";
import {
  Head,
  PageHeader,
  Card,
  Button,
  StatCard,
  LineChart,
  MetricGrid,
} from "jsr:@aspect/lum-ui@^0.1.0";

const app = new Hono();

app.get("/", (c) => {
  const html = `
    <!DOCTYPE html>
    <html>
      ${Head({ title: "Dashboard", description: "My Dashboard" })}
      <body class="bg-[var(--surface-0)]">
        <div class="container mx-auto p-6">
          ${PageHeader({
            title: "Dashboard",
            subtitle: "Welcome back!",
            actions: Button({ text: "New Item", variant: "primary" })
          })}
          
          ${MetricGrid([
            StatCard({ label: "Users", value: "1,234", status: "online" }),
            StatCard({ label: "Revenue", value: "$56.7K" }),
            StatCard({ label: "Orders", value: "890" }),
            StatCard({ label: "Growth", value: "+12.5%" }),
          ])}
          
          ${Card({
            title: "Traffic Overview",
            children: LineChart({
              data: [
                { label: "Mon", value: 120 },
                { label: "Tue", value: 150 },
                { label: "Wed", value: 180 },
                { label: "Thu", value: 140 },
                { label: "Fri", value: 200 }
              ],
              height: 300,
              color: "#FF4D8D"
            })
          })}
        </div>
      </body>
    </html>
  `;
  
  return c.html(html);
});

Deno.serve(app.fetch);
```

## Form with Validation

```typescript
import { Card, Input, Button, Alert } from "jsr:@aspect/lum-ui@^0.1.0";

const form = Card({
  title: "Sign Up",
  children: `
    <form x-data="{ email: '', password: '', error: '' }" @submit.prevent="handleSubmit">
      ${Input({
        name: "email",
        type: "email",
        label: "Email",
        placeholder: "you@example.com",
        icon: "mail",
        required: true
      })}
      
      ${Input({
        name: "password",
        type: "password",
        label: "Password",
        placeholder: "Min 6 characters",
        icon: "lock",
        required: true
      })}
      
      <div x-show="error" x-cloak>
        ${Alert({
          type: "error",
          message: "<span x-text='error'></span>",
          dismissible: true
        })}
      </div>
      
      ${Button({
        text: "Create Account",
        variant: "primary",
        type: "submit",
        fullWidth: true
      })}
    </form>
  `
});
```

## Data Table

```typescript
import { Table, StatusBadge } from "jsr:@aspect/lum-ui@^0.1.0";

const users = Table({
  columns: [
    { key: "name", label: "Name" },
    { key: "email", label: "Email" },
    { key: "status", label: "Status" },
    { key: "role", label: "Role" }
  ],
  data: [
    {
      name: "John Doe",
      email: "john@example.com",
      status: StatusBadge({ status: "active", text: "Active" }),
      role: "Admin"
    },
    {
      name: "Jane Smith",
      email: "jane@example.com",
      status: StatusBadge({ status: "active", text: "Active" }),
      role: "User"
    }
  ]
});
```

## More Examples

Check out the [examples directory](https://github.com/ethanke/lum-ui/tree/main/examples) for more:

- Basic dashboard
- Authentication forms
- Data visualization
- Admin panels
- Landing pages
