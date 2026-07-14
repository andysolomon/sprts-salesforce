# sprts-salesforce

Salesforce DX packages for Sports League Management, extracted from the [sprtsmng](https://github.com/andysolomon/sports-league-management) monorepo.

The Next.js / Convex product lives in the main monorepo. This repo is the Salesforce-native package surface (unlocked packages, Lightning Experience, Apex REST).

## Packages

| Directory | Package | Role |
|-----------|---------|------|
| `sportsmgmt/` | Sports Management Core | Sport-agnostic objects, Apex, LWC, REST API |
| `sportsmgmt-football/` | Sports Management Football | Football extension (scaffolded) |

## Prerequisites

- Node.js 20+
- Salesforce CLI (`sf`)
- A Salesforce Dev Hub org

## Quick start

```bash
npm install

# Create and configure a scratch org
node scripts/create-scratch-org.js sports-dev 7

# Deploy
sf project deploy start

# Seed data
node scripts/seed-data.js
```

## Tests

```bash
# Apex
sf apex test run --wait 10 --code-coverage --result-format human

# LWC
npm run test:unit

# Lightning E2E (scratch org)
./scripts/run-e2e-tests.sh [org-alias]
```

## Package versions

```bash
./scripts/package-management.sh create-versions --wait 15
```

CI validation lives in `.github/workflows/sf-package.yml`.
