# CLAUDE.md

Guidance for working in this Salesforce DX project.

## Architecture

- `sportsmgmt/` — core unlocked package (controller → service → repository → wrapper)
- `sportsmgmt-football/` — football extension (depends on core)
- API version 58.0

## Common commands

```bash
sf project deploy start
sf apex test run --wait 10 --code-coverage --result-format human
npm run test:unit
node scripts/create-scratch-org.js [alias] [days]
node scripts/seed-data.js
```

## Patterns

- Prefer interfaces (`IDivision`, `ITeam`) over raw sObjects in business logic
- Constructor DI on services; `@TestVisible` setters on controllers
- `with sharing` on Apex classes
- Keep new Apex methods `virtual` for testability
