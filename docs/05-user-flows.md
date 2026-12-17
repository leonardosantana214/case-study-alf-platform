# User flows

These diagrams summarize the product experience at a high level. They are not exhaustive requirements and do not encode account eligibility, payment rules or internal system behavior.

## Learning and returning to a lesson

```mermaid
flowchart TD
    Start[Open the logged-in experience] --> Home[Choose a learning area]
    Home --> Journey[Open Minha Jornada]
    Journey --> Modules[Browse available modules]
    Modules --> Content[Open a lesson or content item]
    Content --> Progress[Review progress and continue]
    Progress --> Next{Continue now?}
    Next -- Yes --> Content
    Next -- Later --> Journey
```

## Practice and feedback

```mermaid
flowchart TD
    Choose[Choose an interactive activity] --> Prompt[Read the question or activity]
    Prompt --> Answer[Select an answer]
    Answer --> Feedback[Receive interface feedback]
    Feedback --> Review[Review the next step or result]
    Review --> Again{Continue?}
    Again -- Yes --> Prompt
    Again -- No --> Home[Return to the learning area]
```

## Design considerations

- Keep the person oriented when switching between modules and tools.
- Make progress visible without requiring the person to infer status from color alone.
- Keep feedback concise and expose it to assistive technology where appropriate.
- Offer a predictable path back to the broader learning experience.
