# Architecture Rules

1. UI must never call axios directly.
2. API calls belong in src/api.
3. Business logic belongs in hooks.
4. Components must be presentational.
5. Screens orchestrate hooks and components.
6. Form validation must use zod.
7. Authentication token uses secure-store.
