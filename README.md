# WhatsApp Order Agent: case study

Order-confirmation agent for an e-commerce brand. After a customer orders on the website, they receive a WhatsApp message with a confirm button; one tap confirms the order and the customer gets a thank-you reply.

> **Client project.** The source code is private. This page describes the flow, the architecture and my role.

## My role

Sole developer: WhatsApp Business Cloud API integration, webhook server and order storage.

## Flow

```mermaid
sequenceDiagram
  participant W as Website
  participant S as Order server (Node.js)
  participant M as WhatsApp Cloud API
  participant C as Customer
  W->>S: POST /order
  S->>M: Send message with "Confirm order" button
  M->>C: WhatsApp message
  C->>M: Taps "Confirm order"
  M->>S: Webhook event
  S->>S: Mark order as confirmed
  S->>M: Send thank-you message
  M->>C: Thank-you message
```

## Key decisions

- **No dependencies:** plain Node.js, so it runs anywhere Node 18+ is installed.
- **Webhook-driven:** the order status changes only when WhatsApp reports the customer's tap.
- **Simple website hook:** any site can send one `POST /order` request after checkout.

## Stack

Node.js · WhatsApp Business Cloud API · webhooks · Cloudflare Tunnel for testing
