# Entity Selection Guide

Choosing the right entity is the most important setup step.

## Use entities that

- Appear in **Developer Tools -> Statistics**
- Have long-term statistics history
- Keep a stable `unit_of_measurement`

## Good candidates

- Utility meter entities with statistics
- Energy Dashboard statistics entities
- Integration sensors that expose cumulative energy

## Common mistakes

- Selecting entity with no statistics history
- Selecting entity with changing units across history
- Selecting live power-only entity when energy history is needed

## Quick check

If the card is empty, first confirm your entity exists in **Statistics** page.
