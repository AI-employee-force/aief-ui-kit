# Overview — aief-ui-kit

> Shared Angular UI component library providing the design system for all AI Employee Force applications.

**Owner team:** @AI-employee-force/platform-team
**Type:** Angular application

---

## Purpose

Shared Angular UI component library providing the design system for all AI Employee Force applications.

## Architecture summary

This is an Angular application that will be built using:

- **Framework:** Angular (latest LTS)
- **Language:** TypeScript
- **Styling:** TailwindCSS or AIEF UI Kit components from `aief-ui-kit`
- **State management:** Angular Signals / RxJS
- **Testing:** Jest / Karma + Jasmine

## Key directories

```
src/
  app/
    core/          # Singleton services, guards, interceptors
    shared/        # Reusable components, directives, pipes
    features/      # Feature modules (lazy-loaded routes)
  assets/          # Static assets
  environments/    # Environment configuration (dev/prod)
```

## Dependencies

| Package | Purpose |
|---------|---------|
| `@ai-employee-force/types` | Shared TypeScript contracts |
| `@ai-employee-force/ui-kit` | Shared Angular component library |

## Local development

> Full setup instructions will be added in Phase 2.

```bash
npm install
npm start
# App available at http://localhost:4200
```

## Build

```bash
npm run build           # Development build
npm run build:prod      # Production build
```

## Tests

```bash
npm test                # Unit tests
npm run test:coverage   # With coverage report
```
