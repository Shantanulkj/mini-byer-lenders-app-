### Buyer Lead Intake App

Mini app to capture, list, and manage buyer leads with validation, SSR list, CSV import/export, and simple auth.

### Setup
- Node 18+
- Install: `npm i`
- DB/Migrate: `npx prisma migrate dev --name init`
- Dev: `npm run dev`

Env (optional if using SQLite default in schema):
```
DATABASE_URL=file:./prisma/dev.db
NEXTAUTH_URL=http://localhost:3000
NEXTAUTH_SECRET=dev-secret
```

### Auth
- Demo credentials provider. Go to `/signin` and enter any email; user is created on first login.

### Pages
- `/buyers/new`: create lead with client+server Zod validation, writes history.
- `/buyers`: SSR list with pagination (10), filters (`city, propertyType, status, timeline`), search (`name|phone|email`), sort by `updatedAt desc`, CSV export respects filters.
- `/buyers/[id]`: view/edit with concurrency check via `updatedAt`; last 5 history entries shown.
- `/buyers/import`: CSV upload (max 200) with per-row validation, transactional insert.

### Data Model (Prisma)
- `User`, `Buyer`, `BuyerHistory` (see `prisma/schema.prisma`).

### Validation
- Zod schemas in `lib/validation.ts`. Budget and conditional `bhk` rules on both client/server. CSV row schema accepts `tags` as comma-separated.

### Ownership & Rate Limit
- Read open to any signed-in user. Update allowed only for `ownerId`. Simple in-memory rate limit on create/update.

### Testing
- `npm test` runs Vitest. Includes budget validator test.

### Notes
- Error boundary `app/global-error.tsx`. Basic a11y: labels, form error messages with `role=alert`.
- Nice-to-haves left minimal for brevity; can add tag typeahead/quick status later.
