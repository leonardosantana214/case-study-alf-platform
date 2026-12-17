# Alf — Product Experience Case Study

> A sanitized, portfolio-focused study of my front-end and UI contribution to a collaborative financial education product.

[![Focus](https://img.shields.io/badge/Focus-Product%20UI%20%26%20Front--end-0a9a71?style=flat-square)](#my-contribution)
[![Stack](https://img.shields.io/badge/Stack-React%20%7C%20TypeScript%20%7C%20Vite-154a5f?style=flat-square)](#high-level-architecture)
[![Source](https://img.shields.io/badge/Source-Company%20repository%20not%20included-555?style=flat-square)](#privacy-and-attribution)

**Alf** brings financial education, learning content, practical tools and progress experiences together. This case study explains the product context, the UI work I can substantiate, the way the experience is structured, and the boundaries between my contribution and the wider team’s work.

This is an independent portfolio document. It contains no company source code, internal specifications, API details, credentials, customer data, or production screenshots. Alf and its brand remain the property of their respective owners; this document is not an official product site.

## At a glance

| | |
|---|---|
| **Product** | Alf — financial education and guided learning |
| **My focus** | Front-end UI for the logged-in experience and shared UI components |
| **Selected areas** | Learning journey, content, personal finance, interactive quiz, profile, gamification surfaces |
| **Technology** | React, TypeScript, Vite, shared UI kit |
| **Collaboration** | Product and engineering team; gamification UI developed alongside a separate backend contribution |

## Product links

- [Visit the Alf landing page](https://alf.app.br)
- [Open the logged-in platform](https://painel.alf.app.br/login) — account access is required; this is not a public demo.

## My contribution

I worked mainly on translating product requirements and visual references into reusable front-end patterns for the logged-in area. My documented contributions include shared UI components and screens for the learning journey, content, personal finance, profile, quiz and gamification experiences.

The product was built by a team. The public landing and checkout, the WhatsApp tutor, and the central gamification backend are not presented here as my individual work. Some gamification UI was co-developed with another engineer. See [Contribution and attribution](docs/02-contribution.md) for the scope in detail.

## Case-study map

1. [Product context](docs/01-product-context.md)
2. [Contribution and attribution](docs/02-contribution.md)
3. [High-level architecture](docs/03-architecture.md)
4. [Experience and design system](docs/04-experience-and-design-system.md)
5. [User flows](docs/05-user-flows.md)
6. [Delivery and quality](docs/06-delivery-and-quality.md)
7. [Résumé and portfolio copy](docs/07-resume-and-portfolio-copy.md)
8. [Evidence, privacy and boundaries](docs/08-evidence-and-boundaries.md)

## High-level architecture

```mermaid
flowchart LR
    Person[Person learning about Alf] --> Public[Public landing and plan selection]
    Person --> Area[Logged-in learning experience]
    Area --> Journey[Learning journey and content]
    Area --> Finance[Personal finance tools]
    Area --> Quiz[Interactive learning]
    Area --> Progress[Progress and gamification UI]
    Area --> UI[Shared UI components]
    Area <--> Services[Product services and data]
    Person -. guided conversation .-> WhatsApp[WhatsApp tutor]
    WhatsApp -. separate team .-> Team[Messaging product team]
```

This diagram is intentionally conceptual. It describes product surfaces and the front-end boundary without exposing internal services, schemas, endpoints or infrastructure.

## Privacy and attribution

This case study is limited to information suitable for a professional portfolio. It does not reproduce private code or internal documents. The product’s public links are included for context; a logged-in account is required to access the platform. No usage or business-impact metrics are claimed because none were available to substantiate them for this case.

Before adding production captures, logos supplied by the company, or non-public product details, obtain permission from the product owner. See [Evidence, privacy and boundaries](docs/08-evidence-and-boundaries.md).
