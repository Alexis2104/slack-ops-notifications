# Variables Guide

This document lists every placeholder variable present in the Block Kit templates, along with its type, an example value, and whether it is required before sending the message.

---

## `order-preparation.json`

| Variable | Type | Example value | Required |
|---|---|---|---|
| `{order_number}` | string | `ORD-20240612-001` | yes |
| `{customer_name}` | string | `María López` | yes |
| `{customer_phone}` | string | `+57 310 456 7890` | yes |
| `{transport_method}` | string | `Domicilio propio` | yes |
| `{payment_method}` | string | `Transferencia bancaria` | yes |
| `{total}` | string | `$185.000 COP` | yes |
| `{municipality}` | string | `Medellín` | yes |
| `{department}` | string | `Antioquia` | yes |
| `{created_at}` | ISO 8601 datetime string | `2024-06-12 09:15` | yes |

---

## `incident-report.json`

| Variable | Type | Example value | Required |
|---|---|---|---|
| `{order_number}` | string | `ORD-20240612-001` | yes |
| `{incident_type}` | string | `Producto dañado` | yes |
| `{reported_by}` | string | `Carlos Ruiz` | yes |
| `{customer_name}` | string | `María López` | yes |
| `{description}` | string | `El cliente reporta que el producto llegó con la caja rota y el contenido derramado.` | yes |
| `{reported_at}` | ISO 8601 datetime string | `2024-06-12 11:42` | yes |

---

## `payment-confirmation.json`

| Variable | Type | Example value | Required |
|---|---|---|---|
| `{accounting_user_id}` | Slack user ID | `U04AB12XYZ` | yes |
| `{order_number}` | string | `ORD-20240612-001` | yes |
| `{customer_name}` | string | `María López` | yes |
| `{payment_method}` | string | `Nequi` | yes |
| `{amount}` | string | `$185.000 COP` | yes |
| `{bank_reference}` | string | `REF-8821049` | yes |

---

## `crm-unanswered-chat.json`

| Variable | Type | Example value | Required |
|---|---|---|---|
| `{advisor_user_id}` | Slack user ID | `U07CD34ABC` | yes |
| `{customer_name}` | string | `Juan Pérez` | yes |
| `{channel}` | string | `WhatsApp` | yes |
| `{waiting_time}` | string | `23 minutos` | yes |
| `{last_message_preview}` | string | `Buenas, ¿me pueden confirmar si ya salió mi pedido?` | yes |
| `{chat_id}` | string | `chat_9921` | yes |

---

## Dynamic link pattern

In Slack's `mrkdwn` format, clickable links are written as:

```
<URL|display text>
```

To build a dynamic link from a variable, construct it before injecting it into the template:

```
<https://erp.example.com/orders/ORD-20240612-001|Ver pedido ORD-20240612-001>
```

In practice your backend interpolates the URL variable first, then injects the resulting string into the block text field. Button blocks use the `url` property directly — no angle-bracket syntax needed there.

---

## User mention pattern

Slack resolves `<@USER_ID>` into a clickable, highlighted mention when the message is delivered. The templates store this pattern as `<@{variable}>`, where `{variable}` is a placeholder for a real Slack user ID (e.g. `U04AB12XYZ`).

```json
"text": "<@{accounting_user_id}>, se requiere su revisión..."
```

After interpolation:

```json
"text": "<@U04AB12XYZ>, se requiere su revisión..."
```

User IDs can be retrieved via the Slack [`users.list`](https://api.slack.com/methods/users.list) method or from the Slack UI (user profile → "Copy member ID").

> **Note:** Do not confuse Slack user IDs (`U…`) with display names or email addresses — the `<@name>` syntax does not work reliably and may fail silently.
