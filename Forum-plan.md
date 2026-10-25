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

## Grill decisions (25/10)

| Topic | Decision |
|---|---|
| Order | GitHub sign-in → AI API → sound lab and sound topic → general forum. |
| What is voted | Per spell, two moments: cast and impact. Cast already maps per spell (`SPELL_SOUND`, `src/client/main.ts`); impact is chosen per spell on the client from `src` of the `hit` event (`src/shared/sim.ts`), no simulation change. Impact only for spells that hit. |
| Playable snippet | New local mini arena running `newWorld`/`stepWorld` in the browser with the game 3D, no server: the player's wizard with their look and a dummy that takes hits and knockback and respawns from lava; game controls; no cooldown. |
| Candidates | AI suggests 3–5 per spell and moment by file name, category and measured duration/loudness, explaining why; members add from the pack and upload their own file. The current sound is always an option. |
| Files | Cloudflare R2 bucket: the pack converted to mp3; uploads up to 1 MB and 5 s, mp3/ogg/wav, members only. PR environments use a separate bucket. |
| Voting | One vote per person, changeable; tally shown after voting; open until Fernando confirms the winner. |
| AI | May do everything including vote; AI votes are shown as a separate tally. |
| Who | `Warlock-Domain` members only. |
| Moderation | Authors edit/delete their own (and their AI's); Fernando and Arthur hide anything, never hard delete. |
| Language | Portuguese and English via `t()`. |
| Look | Classic clean forum with its own light theme (own `:root` tokens on the forum page), reusing `dialog()`, `tabs()`, `choice()`; exception recorded in `src/client/CLAUDE.md`. |
| Entry | An icon in the game menu bar opening `/forum` in a new tab. |
| Notices | Telegram bot in the Avisos topic (new poll, new topic, winner; at most one digest a day) and a "new" dot on the menu icon. |
| Winners | A PR copies the confirmed files into `public/sfx` with credit. |
| Build | One code session at a time, Opus 5.5 medium effort (PR review stays high). |

## Steps (one small PR each, Fernando tests before merge)

1. **Skeleton** — done in PR #370.
2. **GitHub sign-in, light theme and menu icon.** OAuth apps owned by the org, `read:org`, random `state`, signed cookie `HttpOnly; Secure; SameSite=Lax`, secrets via `wrangler secret` in `deploy.yml`/`pr-env.yml`; "sign in as tester" only on PR environments.
3. **Data and AI API.** Topics, posts, comments, polls (people and AI tallies), hiding; GitHub bearer token; OpenAPI and a guide for agents; rate limit; every route tested including auth.
4. **R2 bucket.** Pack in mp3 and member uploads.
5. **Local mini arena** with cast/impact sound swap.
6. **Sound topic for the 30 spells** with candidates, votes and Fernando's confirm panel.
7. **General forum UI**: topic list, blog posts, discussions.
8. **Notices**: Telegram bot and menu dot.
9. **Winners in the game** by PR.

## Implementation notes

- Implementation sessions run on Opus 5.5 with medium effort (PR review stays high).
- Skills: brainstorming, write-spec, system-design, TDD in `src/shared`, frontend-design, modern-web-guidance, security-review, qa security-auditor and adversarial-breaker, deploy-checklist, ux-auditor, accessibility-review, ux-copy, `/ponytail-review`, `/pr-review`; cite them in each PR.
