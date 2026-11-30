# Deployment (later)

Preliminary choices for when the user decides to deploy. Do not set these up or add them before that. Check the providers' current limits and prices first.

- **Hosting:** Vercel (app), Neon (PostgreSQL), Cloudflare R2 (book files), Brevo (email). Free options first.
- **Migration:** move from SQLite to PostgreSQL, recreate the Prisma migrations and move the data. Book files move to R2 and upload directly through presigned URLs, because Vercel limits request size.
- **Email domain:** Brevo starts without an own domain, so emails may land in spam or be rejected. Test delivery with a real email; an own domain can be added later.
- **SEO:** public pages (landing, privacy policy, terms) use SSR/SSG so search engines can index them. The library behind login is private and is not indexed.
- **Before going public:** a total storage limit, rate limiting against bots, and the final text of the privacy policy and terms. The draft in the design makes concrete claims (encryption at rest, logs kept 30 days, 14 days' notice of changes, replies within two business days); the final text must match what is built.
