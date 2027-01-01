---
paths:
  - "auth.ts"
  - "app/api/auth/**"
  - "app/api/oauth/**"
  - "app/demo/route.ts"
  - "app/**/page.tsx"
  - "lib/tree/oauth-*.ts"
  - "lib/tree/provision.ts"
  - "lib/tree/bearer*.ts"
  - "lib/tree/session-lifetime.ts"
  - "lib/tree/request-user.ts"
  - "lib/tree/cors.ts"
  - "lib/tree/redirect-allow.ts"
  - "frontend/src/auth.ts"
  - "frontend/src/api.ts"
  - "frontend/src/screens/CallbackScreen.tsx"
  - "frontend/vite.config.ts"
  - "next.config.mjs"
  - "vercel.json"
  - ".github/workflows/pages.yml"
  - "tests/oauth.test.ts"
---

# Sessions, OAuth and hosting

## Gotchas

- **`basePath` rewrites `<Link>`, assets and `redirect()`, but not `NextResponse.redirect(new URL(...))`,** which builds an absolute URL from the request origin. The Next app has no mount path today; if one returns, a route handler such as `app/demo/route.ts` has to apply it by hand.
- **On a shared host a cookie needs a scoped path as well as a namespaced name,** because cookies are scoped by host and path, never by port or project. The Next app has its own origin, so the session cookie's path is `/`; `secure` is derived from `NODE_ENV`, never hardcoded.
- **Only the SPA carries a mount path now.** Pages builds the Vite SPA with `GITHUB_PAGES=true`, so its asset base is `/kinfolk/`, and copies `index.html` to `404.html` for deep links. Vercel stays at its own origin, and the Next app reads no base path. Pages calls Vercel through `VITE_API_BASE_URL`; it does not proxy the Next app and needs no apex migration.
- **The session cookie is `kinfolk.session-token`, and the rename was a bug fix.** Auth.js defaults to `authjs.session-token`, and cookies are scoped by HOST, never by port -- so every Auth.js app on `localhost` reads and writes the same name. With `strategy: "database"` the stored token is a `crypto.randomUUID()` (see `@auth/core` `lib/init.js:77`), so a neighbour app running the JWT strategy leaves a 627-character JWE where a 36-character uuid belongs, and `/tree` throws `AdapterError` for a visitor who never signed in. The tell is a `session_token` param starting `eyJ` whose decoded header is `{"alg":"dir","enc":"A256CBC-HS512"}` -- that is a JWE, which the database strategy never mints, so the cookie cannot be ours. Only the session cookie is namespaced; @auth/core merges `cookies` over its defaults, so callback/csrf/pkce keep theirs.
- **Provisioning is retried on every successful sign-in, never derived from a page render.** [lib/tree/provision.ts](../../lib/tree/provision.ts) gives a user one starter graph and one claimed self (`verification: "self_confirmed"`, `sex` left `unknown`), then repairs tree-without-self and self-without-root partial states after transient failures. `people_claimed_user_idx` is the concurrency invariant: the insert uses `ON CONFLICT DO NOTHING`, selects the winner, and sets a root only while it is null. Auth.js calls it from `createUser` for the first attempt and `signIn` for repair; the SPA calls it on every OAuth completion. It swallows genuine failures so a convenience never costs a valid session, and the next sign-in retries. Never derive `sex` from the display name: it is stored, so a guess outlives the render that made it.
- **SPA sign-in matches a returning user by GitHub id, and by email only to repair.** Both flows store GitHub's numeric id in `accounts`, so an email fallback adds nothing for real accounts; what it would add is a takeover: a new GitHub identity whose verified address matched an existing user would be linked to that user. So `accountlessUser()` reuses an email match only when that user has NO GitHub account (a first sign-in that failed after writing the user row) and otherwise throws `AccountConflict`, a 409 -- the case Auth.js refuses with `OAuthAccountNotLinked`. `linkAccount` inserts with ON CONFLICT DO NOTHING and returns the owner, so two first sign-ins racing settle on one user, and the loser's empty user row is deleted.
- **Pages call `sessionOrNull()`, never `auth()` directly.** Sessions live in the database, so with no `DATABASE_URL` there is nothing to look one up in and Auth.js logs `MissingSecret` on every render. Reading the demo tree needs no auth, so the guard belongs in one place.
