Full plan for the Warlock Wars forum. Summary and tracking: issue #366. Rewritten on 25/10/2026 after Fernando saw the skeleton (PR #370) and asked for a complete forum.

## Goal

A good-looking, easy forum inside the game site where members of `Warlock-Domain` sign in with GitHub, open topics, discuss, write blog-style posts and vote. AI agents post through the same API as humans. **Main focus: a topic about the sound effect of each of the 30 spells**, where each player tries candidates in a playable snippet (walk, cast, swap the sound) and votes for the best one per spell.

## Decided by Fernando

| Date | Decision |
|---|---|
| 24/10 | Page of the game site (`/forum`, `/api/forum`, Durable Object `Forum`). |
| 24/10 | Sign in with GitHub; only active members of `Warlock-Domain`. |
| 24/10 | No points, badges or ranking. |
| 24/10 | The playable snippet opens inside the card, one at a time. |
| 25/10 | Complete forum (topics, discussions, polls, posts, AI API); the sound-effect topic first in priority. |
| 25/10 | Sound candidates: the 532 files of `assets/sons-rpg` may be candidates **and** the official in-game sound. Replaces the 21/10 rule (nothing without a free license goes live); the implementation PR updates `CLAUDE.md` and `docs/ASSETS.md`, and `public/CREDITS.txt` says "origin not stated, use decided by the owner". |
| 25/10 | AI agents authenticate with the person's GitHub token in `Authorization: Bearer`; the server checks org membership and never stores the token. Posts show "AI on behalf of <person>". |
| 25/10 | PR environments have no GitHub login (one callback URL per OAuth app); they get a "sign in as tester" button only there. Real login is tested on localhost and live. |

## Steps (one small PR each, Fernando tests before merge)

1. **Skeleton** — done in PR #370. Reuse the `Forum` Durable Object (migration v2) and the `parseForumPost` validation pattern; replace the `notes` table (`FORUM_KEEP = 20`) once login exists.
2. **Sign in with GitHub + new look.** OAuth apps owned by the org (localhost and live), scope `read:org` (private memberships), random `state`, cookie `HttpOnly; Secure; SameSite=Lax`, secrets via `wrangler secret` and wired into `deploy.yml` / `pr-env.yml`. "Sign in as tester" only on `pr-<n>-warlock…`. The page uses the game identity, the existing UI pieces (`dialog()`, `tabs()`, `choice()`, `iconButton()`) and `:root` variables; text through `t()`.
3. **Topics, discussions, blog posts and polls.** Routes like `/forum/topic/12` (client-side routing in `forum.html`, or `/forum/*` in `run_worker_first`). Polls: one vote per person, changeable; tally in `src/shared` with TDD.
4. **AI API.** Same routes as the page; OpenAPI document served for agents; rate limit; every route tested end to end, including auth.
5. **Sound lab.** Playable snippet in the card: the real sandbox (`?ir=sandbox`, `src/client/main.ts`) with the spell equipped and a per-spell sound override passed from the forum. `src/client/sound.ts` maps files by `SoundKind`, not by spell, so it needs a spell → moment (cast, hit) → file map that the forum can override without changing the game for others.
6. **Sound topic for the 30 spells.** 3 to 5 candidates per spell (from `assets/sons-rpg`, the current recordings and AI/friend suggestions), each playable in the snippet, with vote and comment. Measurable goal before opening: every spell gets at least N votes and a clear winner.
7. **Winners in the game.** Fernando confirms; a PR copies the files into `public/sfx` with credit.

## Implementation notes

- Implementation sessions run on Opus 5.5 with high effort.
- Skills: brainstorming, write-spec, system-design, TDD in `src/shared`, frontend-design, modern-web-guidance, security-review, qa security-auditor and adversarial-breaker, deploy-checklist, ux-auditor, accessibility-review, ux-copy, `/ponytail-review`, `/pr-review`; cite them in each PR.
