# PulseAPI

Bun + Express backend for CarePulse. It uses a local SQLite database (`marketing.db`, created in this folder through `bun:sqlite`) and serves the REST API under `/api` on port 8080 (or `PORT`).

To install dependencies:

```bash
bun install
```

To create the schema and load the seed data:

```bash
bun run setup
bun run seed
```

To run the API (this runs `bun run index.js`):

```bash
bun run dev
```

Environment variables (see `../.env.example`): `PORT`, `CLIENT_ORIGIN`, `JWT_SECRET`, `AI_BASE_URL`.

See `../docs/API_DOCUMENTATION.md` for the route reference.
