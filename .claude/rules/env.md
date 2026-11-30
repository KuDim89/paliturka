---
paths:
  - 'src/shared/config/**/*'
  - '.env.example'
  - 'next.config.ts'
---

# Environment variables

- Environment variables: `.env.example` (no secrets) is committed, `.env.local` is ignored. Variables are read in one module, `src/shared/config/`, and validated with Zod at startup (`next.config.ts` runs the check). Server code imports `env` from `@/shared/config/index.server`; nothing else reads `process.env`. To add a variable, add a field to `src/shared/config/env/schema.ts` and a line with a comment to `.env.example`.
- `.env.example` values must work as they are, both for local runs and on CI, which copies the file to `.env.local`; it never holds secrets. A secret CI needs one day (for example for deployment) goes into GitHub Secrets.
