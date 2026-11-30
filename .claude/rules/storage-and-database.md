---
paths:
  - 'src/**/*'
  - 'prisma/**/*'
  - 'instrumentation.ts'
  - 'app/api/**/*'
---

# Storage and database

Local data lives in a `storage/` folder:

```text
storage/
  books/<userId>/<bookId>.epub   Book files
  paliturka.db                   SQLite database
```

- **Storage folder:** `storage/` is outside `public/` and ignored by git. A route that checks the owner serves the files.
- **Database client:** server code uses `db` from `@/shared/db/index.server`, one Prisma client reused across hot reloads. The client is generated into `generated/prisma/` on `pnpm install` and is not committed. The Prisma CLI reads `DATABASE_URL` from `.env.local`, like the app.
- **Storage module:** code reaches book files only through one storage module, so a move to object storage changes that module and the upload flow, not the callers. It lives in `src/shared/storage/`; server code uses `bookStorage` from `@/shared/storage/index.server`, and nothing outside that folder uses `fs` on book files. The folder comes from the optional `STORAGE_DIR` variable (default `./storage`). Temporary files left by a write that crashed are removed when the server starts (`instrumentation.ts`).
