Full plan for the test and voting forum. Summary and tracking: issue #366. Decisions by Fernando on 24/10/2026.

## Decided

- **Format:** a page of the game site at `/forum`, with `/api/forum` and a new Durable Object for votes and comments. Not a claude.ai artifact, not GitHub Discussions.
- **Entry:** "Sign in with GitHub". The server checks active membership of the `Warlock-Domain` organization.
- **No scoring:** no points, badges or ranking.
- **Mini sandbox inside the test card:** the PR environment embedded with `?ir=sandbox`, one open at a time.
- **Process:** every step is one small PR; Fernando tests it before it merges; no plan PR (plan = issue + wiki).

## Steps

### 1. Skeleton
- `/forum` page, `/api/forum` route and the new storage (migration v2 with `new_sqlite_classes`; `wrangler.jsonc` only has v1 for Lobby and Room).
- `wrangler.jsonc` sends only `/api/*` and `/ws/*` to the Worker, so `/forum` is a 404 unless it becomes a second Vite page (`dist/forum.html`) or is added to `run_worker_first`. Pick the smaller one after checking with `wrangler dev`.
- Done when `/forum` opens locally and in the PR environment, and a test record is written and read back through `/api/forum`.
- Each PR environment is a separate Worker with its own data; real votes only exist on the live site.

### 2. Sign in with GitHub
- OAuth app created inside the `Warlock-Domain` organization (one for localhost, one for production). An app owned by the organization is not blocked by the OAuth app access restrictions.
- The Worker exchanges the code for a token, calls `GET /user/memberships/orgs/Warlock-Domain` (state `active` means member), and stores a signed-cookie session. The GitHub token is not stored.
- Security: random `state` parameter against CSRF; cookie not readable by page scripts; the client secret never reaches the browser.
- Known limit: the redirect URI must match exactly, so login does not work in PR environments; test on localhost, then on the live site.
- Done when Fernando signs in on localhost and sees his name, and a non-member is refused. This step gets the most careful review.
- Fernando's part: create the two OAuth apps and store the secret in the Worker. The exact OAuth scope for reading membership (`read:org`) is not yet checked against the docs.

### 3. List of PRs to test
- Open PRs read from the public GitHub API with a short cache; each card has the environment link.
- Gap: the PR template has no "what to look at and what to expect" section; add "For friends to test" to `.github/pull_request_template.md`.
- Open question: page language. Current guess is Portuguese only (a tool for friends, not for players); the game rule asks for PT/EN on text the player sees.
- Done when 3 real open PRs appear.

### 4. Mini sandbox in each test card
- Embed the PR environment with `?ir=sandbox` inside the card, one open at a time.
- No header blocking embedding was found in the repository; the deployed environment is not tested yet.
- The forum login does not apply inside the embedded game (different address).
- Only exists while the PR is open; the environment is deleted when it closes.

### 5. Vote and comment
- Vote: approve, adjust or reject, one per person per PR, changeable. Comment up to 280 characters, one per person per PR, editable.
- Fernando's final vote and Arthur's are highlighted (Arthur's approval counts as Fernando's).
- Votes are input; the decision is Fernando's.

### 6. Sound-effect poll per spell
- Effects today are mp3 files in `public/sfx`.
- A poll per spell shows playable options; one changeable vote per person, plus a comment.
- Candidate audio does not enter the live game `public/` until chosen; usage rights follow `public/CREDITS.txt`.

### 7. "Decide now" panel
- At the top: PRs with enough votes (suggested at least 3), the tally, the two most useful comments, and Fernando's own Approve / Adjust / Reject.
- After he decides, the orchestrator records the decision on GitHub and in the CLAUDE.md decision register, as today.

## Open questions
- Page language (step 3).
- Whether the sound candidates come from existing files or from recordings sent by friends (step 6).
