# Destiny Draft

A collaborative character-sheet tool for the **Destiny** tabletop system.

A game master creates a *draft* — a campaign sheet plus a slot per player — and shares one link.
Each player picks a slot and fills in their character. Every field autosaves as you type and syncs
live to everyone on the same sheet. No accounts, no passwords, no spreadsheets.

> **Work in progress.** Working: draft creation, claiming a character, editable draft and character
> headers, per-field autosave, typing presence, realtime sync.
> Not wired up yet: damage/shock tracks, specialties, notes and inventory all render but don't
> persist; `/features` and `/inventory` are linked but missing; no PDF export; characters can only
> be added while creating a draft; no tests written (Vitest is configured).

## How it works

**Three roles.** The *master* created the draft and can edit it and every character in it. A
*player* claimed one slot and can edit only that character. Everyone else is *anon* and gets the
"select your character" screen.

**Auth without accounts.** Creating a draft generates a random `master_key` and stores only its
HMAC-SHA-256 hash. The server then signs a JWT — `draft_id`, `key_hash`, `user_type`,
`role: authenticated` — with the *Supabase JWT secret* and puts it in an `httpOnly` cookie
(`draft_<draftId>`, 30 days). Claiming a character does the same with a `player_key` plus a
`character_id` claim. Every Supabase call, from server and browser alike, carries that JWT, so
**Postgres RLS decides what you may read or write** — the `canEdit` checks in the components are
only UI affordances.

The raw key lands in the redirect URL (`/draft/<id>?master_key=…`) for you to save, but nothing
reads it back yet: `verifyKey` is written and unused, so today the cookie is the only way in and
there's no way to restore access on another device.

**Live collaboration.** Two Supabase Realtime channels per sheet:

- `postgres_changes` (`hooks/useRealtime.ts`) diffs the updated row and pushes only changed fields
  into React Hook Form via `reset(…, { keepDirty: true })`, so a remote edit can't clobber what
  you're typing.
- `broadcast` (`hooks/use*Presence.ts`) sends a throttled `typing` event per field. While someone
  else types, your copy of that field goes `busy` — disabled and amber — until five quiet seconds
  release it. That soft lock is the whole conflict strategy; there's no merge, last write wins.

Autosave is per field and debounced (`NEXT_PUBLIC_AUTOSAVE_DELAY_MS`, default 1000 ms). Each value
is validated against a single-field pick of its Zod schema before the write; a validation or
network error turns the field red rather than retrying.

## Routes

| Route | |
| --- | --- |
| `/` | Landing page + draft creation form (1–16 character slots) |
| `/draft/[draftId]` | The draft sheet — editable header for the master, character picker for anon |
| `/draft/[draftId]/[characterId]` | Character sheet — header and notes |
| `/draft/[draftId]/[characterId]/specialties` | Specialties tree |

Both mutations are server actions in `app/actions/`, not API routes; they use the service-role
client because they write before the caller has any credential.

## Data model

Two tables, no JSONB blobs — every sheet field is a real column.

- **`drafts`** — `id`, `title`, `master_name`, `description`, `world`, `basic_cards`,
  `basic_experience`, `master_key_hash`, `created_at`
- **`characters`** — `id`, `draft_id` → `drafts.id`, `name`, `player_name`, `role`, `sign`,
  `physical_damage`, `mental_damage`, `shock_level`, `extra_cards`, `extra_experience`,
  `is_claimed`, `player_key_hash`, `sort_order`, `created_at`

Types are generated from the live project into `lib/supabase/database.types.ts`.

## Stack

[Next.js 16](https://nextjs.org) (App Router, server actions) · [React 19](https://react.dev) ·
TypeScript · [Bun](https://bun.sh) as package manager and script runner.

- **Data** — [`supabase-js`](https://supabase.com/docs/reference/javascript) (Postgres, Realtime,
  RLS), [`jose`](https://github.com/panva/jose) for HS256 tokens, Node `crypto` for keys and hashing
- **Forms** — [React Hook Form](https://react-hook-form.com) + [Zod 4](https://zod.dev); one schema
  per entity reused for form validation, per-field saves and realtime payload stripping. `lodash`
  supplies `debounce` (autosave) and `throttle` (presence)
- **UI** — [Tailwind 4](https://tailwindcss.com) with the theme in `app/globals.css` (`@theme
  inline`: OKLCH green `primary` ramp, stone base, paper-texture utilities),
  [Tiptap 3](https://tiptap.dev) for notes, `lucide-react`, `react-textarea-autosize`, Spectral +
  Geist Mono via `next/font`
- **Tooling** — ESLint 9, Prettier, Vitest 4 + Testing Library + happy-dom

## Getting started

You need [Bun](https://bun.sh) — the npm scripts shell into `bun --bun` directly — and a Supabase
project (free tier is fine).

```bash
bun install
```

### Environment

Create `.env.local`:

```bash
# Supabase dashboard → Project Settings → API
NEXT_PUBLIC_SUPABASE_URL=https://<project-id>.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=<anon key>

# Server-side only, never exposed to the browser
SUPABASE_SERVICE_KEY=<service role key>

# JWT secret of the same project — the app signs its own access tokens with it
SUPABASE_JWT_SECRET=<jwt secret, base64url>

# Any long random string; HMAC key for hashing master/player keys
KEY_ENCRYPTION_SECRET=<random secret>

# Optional, autosave debounce in ms (default 1000)
NEXT_PUBLIC_AUTOSAVE_DELAY_MS=1000
```

`SUPABASE_SERVICE_KEY` and `KEY_ENCRYPTION_SECRET` are secrets — `.env*` is already gitignored.

### Database

The schema isn't in the repo; the Supabase project is the source of truth. You need to create:

1. The `drafts` and `characters` tables described above.
2. Replication for both tables (Database → Replication) — without it `postgres_changes` sync goes
   silent, though presence broadcasts keep working.
3. RLS policies driven by the app's custom JWT claims (`draft_id`, `key_hash`, `user_type`, and
   `character_id` for players). For example, letting a master edit their own draft:

   ```sql
   create policy "master can update own draft" on public.drafts
     for update to authenticated
     using (
       id = (auth.jwt() ->> 'draft_id')::uuid
       and master_key_hash = auth.jwt() ->> 'key_hash'
     );
   ```

   `characters` needs the mirror: readable by anyone holding a token for the draft, writable by that
   draft's master or by the player whose `character_id` claim matches the row.

4. Fresh types (the `gen-types` script still hardcodes the original project id):

   ```bash
   bunx supabase gen types typescript --project-id <your-project-id> > lib/supabase/database.types.ts
   ```

### Run

```bash
bun run dev
```

Open <http://localhost:3000>, create a draft, and you land on it with the master key in the URL.
Open the same `/draft/<id>` in a private window to see the player side and claim a character.

| Script | |
| --- | --- |
| `dev` / `build` / `start` | Next.js dev server, production build, serve the build |
| `lint` | ESLint |
| `test` / `test:watch` | Vitest |
| `gen-types` | Regenerate `lib/supabase/database.types.ts` |

Prettier is configured in `.prettierrc` but has no script — run it from your editor or
`bunx prettier --write .`.

## Layout

```
app/
  page.tsx                     landing page + draft creation form
  actions/                     server actions: create draft, claim character
  draft/[draftId]/
    layout.tsx                 reads the cookie, decodes the role, mounts IdentityProvider
    page.tsx                   loads draft + characters server-side
    [characterId]/             character header, side nav, details, specialties

components/                    draft/, character/, ui/ (+ IdentityContext)
hooks/                         useRealtime, use*Autosave, use*Presence
lib/
  keys.ts                      key generation, hashing, JWT signing, role decoding
  session.ts                   httpOnly draft-token cookie helpers
  schemas/                     Zod schemas
  supabase/                    browser / server / service-role clients + generated types
```

`plan.md` is the original design doc and has drifted — routes were renamed (`game` → `draft`), API
routes became server actions, and the JSONB `character_data` blob became typed columns. This README
is the accurate one.

## License

MIT © Marie Ryzhenko — see [LICENSE.md](LICENSE.md).
