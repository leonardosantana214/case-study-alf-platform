# High-level architecture

This overview is deliberately product-level. It avoids private repository structure, service names, schemas, endpoints and deployment details.

## System view

```mermaid
flowchart TB
    Learner[Person using Alf]
    subgraph Product[Alf product]
      Public[Public website]
      Account[Logged-in experience]
      Shared[Shared UI kit]
      Content[Learning and content surfaces]
      Money[Personal finance surfaces]
      Activity[Quiz and progress experiences]
    end
    Services[Product services and data]
    WhatsApp[WhatsApp tutor<br/>separate team]
    Learner --> Public
    Learner --> Account
    Account --> Shared
    Account --> Content
    Account --> Money
    Account --> Activity
    Account <--> Services
    Learner <--> WhatsApp
```

## Front-end composition

The logged-in interface is built with React and TypeScript. Vite supports the UI application and shared component package. Reusable components provide a common vocabulary for navigation, content, forms, progress and data presentation.

```mermaid
flowchart LR
    Requirements[Approved product requirements] --> Screens[React screens]
    Tokens[Design tokens] --> Kit[Shared UI kit]
    Patterns[Reusable patterns] --> Kit
    Kit --> Screens
    Screens <--> ProductAPI[Product data and services]
    Screens --> States[Loading, ready, empty and error states]
```

## Architectural principles visible in the work

- Build reusable visual patterns rather than duplicating each screen.
- Keep product-specific behavior connected to the appropriate application layer.
- Represent loading, empty, unavailable and ready states explicitly.
- Keep the UI layer distinct from backend ownership and business rules.

The diagrams are conceptual portfolio diagrams, not deployment diagrams. They should not be used to infer internal hosting, database or security controls.
