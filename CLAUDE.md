# CLAUDE.md

Repository-specific guidance for Kinfolk. See [CONTRIBUTING.md](CONTRIBUTING.md) for the public development workflow.

Kinfolk is a family tree maker where relatives each keep their own tree and then link them. The combined view merges what two people recorded about the same relative without either side losing their own rows. It is also a contact graph: anyone can be a node (a friend, a colleague, a neighbour), joined by a named relation with their own contact details. The interface adds only parents, partners and children; a relation can be shown and removed but not yet added.

Live: the Vite SPA at <https://sagargupta.online/kinfolk/> (GitHub Pages), the API and the server-rendered Next fallback at <https://kinfolk-neon.vercel.app> (Vercel + Neon).

## Run and check

```
pnpm install
pnpm dev --port 3007
pnpm --dir frontend dev        # the SPA; proxies /api to port 3007
pnpm check                     # lint, both typechecks, tests
```

- CI runs the same `pnpm check`, then `pnpm audit --audit-level=low`, both builds and a grep of the built CSS for dead Tailwind utilities. An audit failure can come from a new advisory rather than from your change. [CONTRIBUTING.md](CONTRIBUTING.md) lists the whole gate for contributors.
- `pnpm test` uses synthetic identities and an in-memory PGlite database built from the committed migrations. It loads no environment file and needs no credentials.
- A canvas change is checked in both frontends, by looking as well as measuring: every per-element check has passed while the whole picture was wrong. The `kinfolk-canvas-verification` skill has the matrix and the expected counts.
- After a layout change run `pnpm bench:layout` and update the README table from its output.
- After a visible UI change run `pnpm screenshots`: the README images and both Open Graph cards, taken from the live Pages app or from `--base <url>`.
- After a hosting, auth or workflow change, update the orrery spec in `docs/diagrams/`, run `orrery verify` and `orrery validate --strict` on it, and re-render both SVGs with the command in its header.
- Releases and deploy changes: the `kinfolk-release-verification` skill.

## Deploy

Details and the migration baseline are in [docs/DEPLOYMENT.md](docs/DEPLOYMENT.md), local setup in [docs/SETUP.md](docs/SETUP.md).

- `pages.yml` publishes only `frontend/dist`, with source maps off. `/kinfolk/tree` answers HTTP 404 with the SPA shell, which is the intended fallback and not a fault.
- Vercel's Git integration builds production from `main`; preview builds are off. The host is `kinfolk-neon.vercel.app`: `kinfolk.vercel.app` is somebody else's site.
- `deploy.yml` runs `db:migrate`, never `db:push` (push can drop a column), then waits for the serving commit. Vercel promotes independently and the SPA can go live before the API, so a change has to work with the previous schema, and client and server with each other's previous version.
- Vercel variables: `DATABASE_URL` (pooler host), `AUTH_SECRET`, `AUTH_URL` (the exact origin, matching the OAuth callback), `AUTH_TRUST_HOST`, `AUTH_GITHUB_ID`, `AUTH_GITHUB_SECRET`.
- GitHub: `DATABASE_URL` (direct host) in the `production` environment; repository variables `PRODUCTION_URL`, `VITE_API_BASE_URL` and, optionally, `PAGES_URL`.
- `/api/health` reports the deployed version and commit; `health.yml` probes it and the Pages assets daily.
- `ci.yml` stays inline rather than calling a shared workflow, because it carries this repo's built-CSS guard.

## The data model, in five sentences

Read this before adding a table or a query -- most "obvious" schema changes here are wrong.

1. **A family tree is a DAG, not a tree.** Two hierarchical edge kinds (partner, parent-child), and the same human can be described by several users independently.
2. **Parentage hangs off a `unions` row, never a (father, mother) column pair.** Remarriages, half-siblings, single parents, and adoption then fall out for free instead of each needing a special case. A child can belong to two unions (birth and adoptive), which is why parentage is not a column on `people`.
3. **`people` is a claim, not a person.** "Your grandfather and my grandfather are the same man" is a consent-gated `person_links` row, never a destructive rewrite -- both owners keep their rows and unlinking restores separate views.
4. **`person_relations` holds every non-hierarchical connection** (cousin, friend, colleague, mentor, neighbour...) as one row per pair per kind. It is a separate table from `unions` because a friendship carries no generation, so it must never reach the layout engine.
5. **`contact_details` is rows, not columns.** One row per channel per person, each carrying its own visibility. A phone column could not hold two numbers and would need a migration every time a new platform appeared.

## Area rules

What matters only for one part of the code is in `.claude/rules/`, and each file loads when a file matching its `paths:` is read or edited. Read the matching one first when planning work in its area. Where a rule or a code comment says "CLAUDE.md", it means this file together with these.

- [editing.md](.claude/rules/editing.md) -- edit targets, partial patches, enums, birth years, server writes
- [node-editor.md](.claude/rules/node-editor.md) -- adding relatives: `planKin`, the `+` handles, the strips, the write choreography
- [layout.md](.claude/rules/layout.md) -- ELK, household rows, gap tiers, lanes, junctions, connectors, orbit, 3D, card size
- [layout-libraries.md](.claude/rules/layout-libraries.md) -- why elkjs + React Flow, and the alternatives measured against it
- [canvas.md](.claude/rules/canvas.md) -- `viewedId`, collapse, touch targets, phone chrome, Escape, shortcuts, React Flow quirks
- [edges.md](.claude/rules/edges.md) -- edge styling, the relation reveal, dash and stroke tokens, the taper, the legend
- [ui-styling.md](.claude/rules/ui-styling.md) -- colour tokens, contrast, themes, motion, the CSS cascade, fonts, public screens
- [access.md](.claude/rules/access.md) -- read access versus write permission, sharing, record links, contacts
- [auth-hosting.md](.claude/rules/auth-hosting.md) -- session cookie, OAuth sign-in, provisioning, `sessionOrNull()`
- [database.md](.claude/rules/database.md) -- Neon batches, the Auth.js adapter columns, the client module, relation rows
- [tree-view.md](.claude/rules/tree-view.md) -- the `TreeView` JSON boundary, the kinship `Map`, kinship terms, feed
- [state.md](.claude/rules/state.md) -- the state machines: agreement between pieces of state is a transition, never an effect

## Gotchas

- **Next 16 differs from older versions.** Its docs ship in `node_modules/next/dist/docs/`; read the relevant guide before writing Next code. `agentRules: false` in `next.config.mjs` keeps `next dev` from writing its own block into this file.
- **`experimental.useTypeScriptCli: true` in [next.config.mjs](next.config.mjs) is load-bearing.** TypeScript 7 removed the compiler API Next reaches for directly; without the flag, dev boot throws "TypeScript 7.0.2 does not provide the compiler API required". Remove it once Next supports TS 7 natively.
- **pnpm reads build-script approval from [pnpm-workspace.yaml](pnpm-workspace.yaml) (`allowBuilds:`), not `package.json`.** A `pnpm.onlyBuiltDependencies` field is silently ignored and installs fail with `ERR_PNPM_IGNORED_BUILDS`.
- **A Tailwind 4 CSS variable in an arbitrary value needs PARENTHESES, not brackets.** `duration-(--duration-base)` compiles to `var(--duration-base)`; the square-bracket form emits the literal property name, so the property silently falls back to its initial value and nothing warns. Confirm the computed style on a real element.
- **Tailwind 4 also scans markdown and CSS comments for class names, so writing a broken utility out compiles it** into the production stylesheet. Describe a broken form in prose, in this file and everywhere else in the repo; never spell it.
- **`DATABASE_URL` in `.env.local` must be the direct host, not the `-pooler` one.** The app's HTTP driver accepts either, but `drizzle-kit push` opens a plain TCP connection that the pooler will not serve, and one variable feeds both.
- **`drizzle-kit push` on Windows prints `Changes applied` and then crashes** (`Assertion failed: !(handle->flags & UV_HANDLE_CLOSING)`, exit 3221226505). The work has committed; confirm against `information_schema` rather than the exit code.
- **A bare `.ts` script compiles to CJS under `tsx`** (package.json has no `"type": "module"`), so top-level `await` fails. Name it `.mts`.
- **`next-env.d.ts` stays excluded from Biome.** Next regenerates it with CRLF on every dev boot.
- **A full-page screenshot can show this fixed-height app twice** because of tile stitching. Check element counts and a viewport screenshot before treating it as a duplicate React render.
- **Dates are `date`, never `timestamp`.** A birthday has no timezone; storing an instant shifts people across midnight depending on who reads it. Fuzzy dates go in the `*Approx` text columns ("about 1890").
- **`unknown` is a real stored value,** not a missing one. Genealogy data is mostly incomplete and forcing a guess corrupts the record.
- **Only accepted links reach `fuseTrees()`.** A pending proposal must never change what anyone sees; callers filter on status.

## Rules here

- **Contact values never reach the browser with the tree.** A card shows only which channels exist, because a canvas gets screenshotted. `FusedPerson.contacts` carries no `value`, values load only on the contact page (`contactState`), and they default to `visibility: "tree"`, the narrowest. Server-side filtering in [lib/tree/visibility.ts](lib/tree/visibility.ts) alone decides what a viewer receives.
- **Every mutation gets its permission from [lib/tree/authz.ts](lib/tree/authz.ts),** never from the read path. The one exception is proposing a link between two families ([lib/tree/link-actions.ts](lib/tree/link-actions.ts)): that needs ownership of the one tree and read access to the other, so being an editor is not enough.
- **Unexpected API failures log only a non-sensitive stage or operation.** Browser responses stay generic, and error objects (SQL, bound values, provider payloads) are not persisted.
- Set secrets only through the deployment provider's trusted secret interface. Never put credentials in automation transcripts, commands, logs, issues, or repository files.
- **Never send real user records, credentials or private deployment data to an external LLM API.** Synthetic fixtures get the same secret and PII review as any other outbound data.
- Keep graph maths in `lib/tree/` free of React and database imports, so it stays pure and testable.
- Fused ids are deterministic (smallest member id), so output never depends on input order. Editing and profile persistence resolve the contributing source ids, never the display id.
- Design is a simple family atlas adapted from portfolio-react: flat opaque surfaces, near-black `#0b1012` in dark mode, blue `#2563eb` primary actions and `#60a5fa` dark-mode accents; locally served Bricolage Grotesque headings, Inter body text and JetBrains Mono metadata. Keep Tree / People and search prominent, and adding a relative on the viewed card's own `+` handles; secondary controls go under Options. Preserve both themes, 44px minimum hit targets, mobile reading space and the explicit Full/Reduced motion switch.
- `addRelation`, `addUnion`, `addChild` and `removeChild` stay on the action API although no UI calls them. Removing a connection keeps the person's record.
- Sharing is by invite (email or GitHub username, 14-day expiry, `viewer` by default, claimed in the `signIn` event). There is no mail sender, so an invite returns its text for the inviter to pass on.
- Account-linked profiles cannot be deleted.
- Photo uploads stay off until a private storage provider and verified authentication are approved; until then avatars are initials. Do not expose `photoKey` as an image URL.

## Tree acceptance rules

What Sagar asked the tree to look and feel like. The view was rebuilt several times while these lived only in chat, so check any layout, connector or editing change against them before calling it done, and add a line here when he adds a rule. The mechanism that meets each one today is in brackets.

Layout

- A family reads top to bottom: parents directly above their children and centred over all of them, never placed off to the side. [household alignment in `lib/tree/layout.ts`]
- Children sit just below their parents with even spacing, and as the family widens (uncles, aunts, cousins) households stay evenly spaced instead of drifting sideways. [`pedigreeOrder()`, gap sizing from `lib/tree/siblings.ts`]
- Partners stand side by side on one row. A couple without children is two cards joined to each other, with no arrow between them. [partner row, union dot]

Lines

- Every line can be followed by eye: no broken or split lines, nothing off-centre, and no two families' lines merged so that it is unclear whose child is whose. Lines do not have to be straight. [sibling bracket, a lane per family per generation gap]
- Direction is shown without heavy arrowheads; the first arrows were rejected as hard to read. [tapered stroke, `#kf-taper`]
- A line keeps the same gap from the card it meets above and below, so it never looks as if it touches a box early.

Cards and adding people

- A card carries the name and the relationship, not handles, phone numbers or other detail.
- Adding a person asks only for a name and a gender answer; birth year is optional and living or passed away may be recorded; nothing else is asked. [`NodeAdd.tsx` strip]
- The family is built from the cards themselves: a `+` above for a parent, below for a child, beside for a partner, and once two people are partners their children come from one shared `+` under the pair. No separate input forms on the canvas. [`lib/tree/node-add.ts`]

Views and data

- Besides the layered tree there is a view with the selected person in the centre and everyone else on rings around them, plus a 3D option. [Orbit arrangement and the depth switch, `ViewControls.tsx`]
- Look and motion follow portfolio-react. [Rules here, above]
- The sample family is public sample data of a few hundred people, never his own family or family names. [Wikidata sample in `lib/tree/sample.ts`]

## Demo mode

One UI, two data sources. Sample data works before auth exists: the flag is an httpOnly cookie read in a server component, which also keeps `lib/tree/sample.ts` out of the client bundle. [app/demo/route.ts](app/demo/route.ts) is a route handler because a page cannot set a cookie during render.

- Both paths produce the same `TreeView` ([lib/tree/view.ts](lib/tree/view.ts)), so no component knows which one it is rendering.
- [lib/tree/demo.ts](lib/tree/demo.ts) calls the real `fuseTrees` and `toFlowGraph` instead of shipping pre-computed positions: if fusion breaks, the demo breaks too.
- Mine-only mode drops the other tree and its links, so it is a smaller dataset rather than the same tree with nodes hidden, which is what a viewer without a share grant gets.
- A real session beats the demo cookie, so signing in from inside the demo shows your own tree. An explicit `?demo=1` beats the session, on the page and on `/api/tree` alike. The SPA sends `demo=1` only for a `?demo=1` URL; a signed-out `/tree` goes to the front door.
