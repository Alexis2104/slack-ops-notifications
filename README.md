# Slack Ops Notifications — Block Kit Templates

Production-ready Slack Block Kit templates for operational alerts in an e-commerce/retail platform: local order preparation, incident reports, payment confirmations and unanswered CRM chat alerts.

---

## Templates

| File | Purpose | Triggered when |
|---|---|---|
| [`templates/order-preparation.json`](templates/order-preparation.json) | Notifies the warehouse team that a local order is ready to be picked and packed. | A local order transitions to the *"por preparar"* status in the ERP. |
| [`templates/incident-report.json`](templates/incident-report.json) | Alerts the operations team of an incident linked to a specific order (e.g. damaged product, wrong item). | An agent manually flags an incident on an order in the ERP. |
| [`templates/payment-confirmation.json`](templates/payment-confirmation.json) | Pings the accounting user to review and confirm a pending manual payment. | An order is placed with a manual payment method (bank transfer, Nequi, etc.) and awaits verification. |
| [`templates/crm-unanswered-chat.json`](templates/crm-unanswered-chat.json) | Reminds the assigned advisor that a customer chat in the CRM has gone unanswered past the SLA threshold. | A chat exceeds the configured waiting-time threshold without an advisor response. |

---

## Dynamic Variables Guide

All templates use `{variable}` placeholders that must be replaced with real values before sending. Each template's variables — along with their types, example values, and whether they are required — are documented in:

→ [`docs/variables-guide.md`](docs/variables-guide.md)

That document also covers the Slack `mrkdwn` dynamic link syntax (`<URL|display text>`) and the user mention pattern (`<@USER_ID>`).

---

## Block Kit Builder Previews

Paste any template into [Block Kit Builder](https://app.slack.com/block-kit-builder) (with placeholders replaced by sample values) to render a live preview before deploying.

Screenshots below will be added as the templates are validated in production:

![Order preparation](docs/screenshots/order-preparation.png)
![Incident report](docs/screenshots/incident-report.png)
![Payment confirmation](docs/screenshots/payment-confirmation.png)
![CRM unanswered chat](docs/screenshots/crm-unanswered-chat.png)

---

## Usage

Templates can be sent via the Slack `chat.postMessage` API using `curl` or the native Node.js `fetch` API. The recommended flow is:

1. Read the template JSON file.
2. Replace all `{variable}` placeholders with real values.
3. POST the resulting `blocks` array to `chat.postMessage`.

Full examples (curl and Node.js) and step-by-step Block Kit Builder preview instructions are documented in:

→ [`docs/usage.md`](docs/usage.md)

---

Used in CI/CD workflows — see [jenkins-cypress-pipeline](https://github.com/Alexis2104/jenkins-cypress-pipeline).
