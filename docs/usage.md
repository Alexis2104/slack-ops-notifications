# Usage Guide

This guide explains how to send these Block Kit templates as Slack messages and how to preview them in Block Kit Builder before deploying.

---

## Prerequisites

- A Slack app with the `chat:write` OAuth scope installed in your workspace.
- A Bot Token (`xoxb-…`) with permission to post to the target channel.
- The channel ID where the message will be sent (e.g. `C01ABC123`).

---

## Step 1 — Replace variables

Before sending, replace every `{variable}` placeholder in the JSON with its real value. The examples below use the `order-preparation.json` template.

Original snippet:

```json
"text": "*N.° de pedido:*\n{order_number}"
```

After interpolation:

```json
"text": "*N.° de pedido:*\nORD-20240612-001"
```

See [`variables-guide.md`](./variables-guide.md) for the full list of variables per template.

---

## Step 2 — Send with `chat.postMessage`

### curl

```bash
curl -X POST https://slack.com/api/chat.postMessage \
  -H "Authorization: Bearer xoxb-your-bot-token" \
  -H "Content-Type: application/json" \
  -d '{
    "channel": "C01ABC123",
    "blocks": [
      {
        "type": "header",
        "text": {
          "type": "plain_text",
          "text": "📋 Pedido pendiente de preparación.",
          "emoji": true
        }
      },
      {
        "type": "divider"
      },
      {
        "type": "section",
        "fields": [
          { "type": "mrkdwn", "text": "*N.° de pedido:*\nORD-20240612-001" },
          { "type": "mrkdwn", "text": "*Cliente:*\nMaría López" },
          { "type": "mrkdwn", "text": "*Teléfono:*\n+57 310 456 7890" },
          { "type": "mrkdwn", "text": "*Método de envío:*\nDomicilio propio" },
          { "type": "mrkdwn", "text": "*Método de pago:*\nTransferencia bancaria" },
          { "type": "mrkdwn", "text": "*Total:*\n$185.000 COP" },
          { "type": "mrkdwn", "text": "*Municipio:*\nMedellín" },
          { "type": "mrkdwn", "text": "*Departamento:*\nAntioquia" }
        ]
      },
      {
        "type": "section",
        "text": {
          "type": "mrkdwn",
          "text": "Por favor, proceda a preparar y despachar el pedido *ORD-20240612-001* a la brevedad posible."
        }
      },
      {
        "type": "actions",
        "elements": [
          {
            "type": "button",
            "text": { "type": "plain_text", "text": "Ver pedido", "emoji": true },
            "style": "primary",
            "url": "https://erp.example.com/orders/ORD-20240612-001"
          }
        ]
      },
      {
        "type": "context",
        "elements": [
          { "type": "mrkdwn", "text": "🕒 Pedido creado el 2024-06-12 09:15" }
        ]
      }
    ],
    "text": "📋 Pedido pendiente de preparación: ORD-20240612-001"
  }'
```

> The top-level `"text"` field is a plain-text fallback shown in notifications and accessibility contexts. Always provide it.

---

### Node.js (native `fetch`)

```js
import { readFileSync } from 'fs';

const BOT_TOKEN = process.env.SLACK_BOT_TOKEN;
const CHANNEL   = process.env.SLACK_CHANNEL_ID;

function buildBlocks(templatePath, variables) {
  let raw = readFileSync(templatePath, 'utf8');
  for (const [key, value] of Object.entries(variables)) {
    raw = raw.replaceAll(`{${key}}`, value);
  }
  return JSON.parse(raw).blocks;
}

async function sendOrderPreparation(order) {
  const blocks = buildBlocks('./templates/order-preparation.json', {
    order_number:     order.number,
    customer_name:    order.customer.name,
    customer_phone:   order.customer.phone,
    transport_method: order.shipping.method,
    payment_method:   order.payment.method,
    total:            order.total,
    municipality:     order.shipping.municipality,
    department:       order.shipping.department,
    created_at:       order.createdAt,
  });

  const res = await fetch('https://slack.com/api/chat.postMessage', {
    method: 'POST',
    headers: {
      Authorization: `Bearer ${BOT_TOKEN}`,
      'Content-Type': 'application/json',
    },
    body: JSON.stringify({
      channel: CHANNEL,
      blocks,
      text: `📋 Pedido pendiente de preparación: ${order.number}`,
    }),
  });

  const data = await res.json();
  if (!data.ok) throw new Error(`Slack API error: ${data.error}`);
  return data.ts;
}
```

The `buildBlocks` helper does a simple string-replace pass before parsing. This works for all four templates — just swap the path and the variables object.

---

## Previewing in Block Kit Builder

1. Open [https://app.slack.com/block-kit-builder](https://app.slack.com/block-kit-builder) in your browser (log in with your workspace account).
2. Open one of the template files (e.g. `templates/order-preparation.json`) in any text editor.
3. Replace the `{variable}` placeholders with realistic sample values.
4. Paste the entire JSON into the **Blocks** panel on the left side of Block Kit Builder.
5. The right panel renders a live preview of the message exactly as it will appear in Slack.

> **Tip:** Block Kit Builder validates the schema in real time. Any block type or field mismatch appears as an inline error immediately.

---

## Notes

These templates use only standard Block Kit blocks (`header`, `section`, `divider`, `context`, `actions`); the legacy `attachments` color-bar format is intentionally avoided because Block Kit Builder does not support it, which makes visual QA and iteration significantly harder during development.
