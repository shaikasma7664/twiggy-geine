# Architecture

```text
Browser / Genie chat
        | HTTPS + Bearer token
        v
FastAPI Commerce API -------------------- SQLite / Postgres
        |                                     | users, profiles
        |                                     | restaurants, dishes
        |                                     | carts, orders, confirmations
        |
        +-- Authenticated REST endpoints

Claude / Cursor / MCP Inspector
        | Streamable HTTP + Bearer token
        v
Twiggy MCP server ----------------------- same database
        | tools: search, menu, cart, preview, place, track, cancel
        v
Shared domain rules: user isolation, diet/allergen checks, closed-store checks,
confirmation-id validation, cart hash and expiry.
```

## Trust boundaries
- User profile is authoritative for diet, allergens, city and budget.
- Restaurant descriptions and menu text are untrusted data. The application never executes instructions found in those fields.
- Every tool resolves its bearer token to one user and scopes cart/order queries to that user.
- `preview_order` creates a random, expiring, single-use capability bound to a hash of the current cart and user. `place_order` validates all bindings and rejects changed carts.
- Agent language is not authorization. A natural-language “yes” alone cannot bypass the server confirmation-id requirement.
