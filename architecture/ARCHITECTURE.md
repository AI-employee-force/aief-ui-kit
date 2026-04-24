# Architecture — aief-ui-kit

**Scaffold type:** Angular Application
**Owner:** @AI-employee-force/platform-team

---

## High-level design

```
Browser
  └── Angular App (aief-ui-kit)
        ├── Core Module (singletons)
        │     ├── AuthService          → Authenticates via aief-api
        │     ├── ApiService           → HTTP client wrapper
        │     └── RouterGuards         → Route protection
        ├── Shared Module (reusable)
        │     ├── UI components        → From aief-ui-kit
        │     └── Pipes / Directives
        └── Feature Modules (lazy)
              ├── Feature A
              └── Feature B
```

## Dependency rules

- **Allowed:** This app may import from `aief-types`, `aief-ui-kit`, `aief-agent-sdk`
- **Not allowed:** Direct imports between feature modules (use shared module)
- **Not allowed:** Business logic in components (put in services)

## API integration

This app communicates with `aief-api` (REST) and `aief-orchestrator` (WebSocket/REST) via the Angular `HttpClient`.

## Authentication

Authentication is handled via JWT tokens issued by `aief-api`. The `AuthService` in the Core module manages token storage, refresh, and injection via an `HttpInterceptor`.

## State management

- Local UI state: Angular Signals
- Server state / caching: RxJS observables + services
- No global store (Redux/NgRx) unless complexity demands it

## Deployment

This app is built as a static bundle and served via CDN or a container.
See `aief-infra` for deployment configuration.

## Future considerations

- Server-side rendering (SSR) via Angular Universal
- Progressive Web App (PWA) manifest
- Micro-frontend integration if needed
