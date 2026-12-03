# Handoff — hiring-focused portfolio rewrite (2026-12-03)

> Live: `https://ikalus1988.github.io/` · repo `Ikalus1988/Ikalus1988.github.io`
> Commit: `175f60b` · profile README: `Ikalus1988/Ikalus1988` @ `b3e2521`

## What changed

| Review item | Change |
|---|---|
| 2 · commit vanity metrics | Removed `3,200 commits / 90 days`, the 12-row commit ledger, per-repo commit counts, the monthly commit table and commit-based milestone phrasing. Replaced with ★ / lessons / chunks / tool counts / rankings. |
| 3 · profile README | Rewritten as an engineering card: 2-sentence positioning → three systems (architecture + quantified result) → selected writing → contact. Removed curl examples, package distinctions and the maintainer meta-note. |
| 4 · private repos + stale warning | Deleted the private-repo ledger and the `⚠ Snapshot … un-synced` warning. Added `/architecture/` with three desensitized case studies (rgx, roboguide-mcp, Industrial RAG): diagram + trade-offs + measured benchmark. |
| 5 · pinned repos | Current pins are MisakaNet, misakanet-core, pre-commit-dco, Decompile-pcode, Ikalus1988.github.io. `ai-robot-backup-checker-feedback` is not pinned. Added one-line English descriptions to MisakaNet / Decompile-pcode / pre-commit-dco / pensieve / the site / the profile repo. Added `.gitattributes` to Decompile-pcode so archived HTML reports stop counting as its primary language. |
| 6 · contact funnel | Email (`eric@misakanet.org`) and LinkedIn in the hero, contact strip, footer and machine surfaces; also in the profile README. |
| 7 · adversarial tone | Retitled the pre-commit case to “43 lines, zero dependencies”; replaced “Beat pre-commit’s core team” and “strangling ROBOGUIDE” with trade-off framing; kept the technical comparison table. |
| 8 · bilingual + first screen | Pure English. The earlier EN / 中文 toggle was removed after final review: it only translated two hero lines, so the button promised more than it delivered. ASCII avatar is 260 px wide / 220 px tall on desktop and hidden under 768 px. At 1366×768 and 1440×900, contact is at y≈680 — who + three systems + contact are above the fold. |

## New / touched files

- `assets/v2.css` — systems grid, architecture cards, public-code index, contact strip, compact hero.
- `architecture/index.html` — three architecture case studies (no private links).
- `activity/index.html` — dated milestones + build windows, no commit totals.
- `now/index.html`, `notes/index.html` — commit counts and stale-snapshot language removed.
- `manifest.json`, `llms.txt` — schema v3, public repos only, contact + LinkedIn, no commit totals.
- `og.png`, `og/*.png` — all share cards regenerated from a single 1200×630 template; no stale titles or commit counts.

## Verified

- Live pages return 200: `/`, `/architecture/`, `/activity/`, `/now/`, `/notes/`.
- `grep` over all live pages: 0 hits for `3,200`, `2,416`, `5,998`, `247 commits`, `320 commits`, `154 commits`, `un-synced`, `strangling`, `Beat pre-commit`.
- CDP overflow check at 390 / 768 / 1440: `scrollWidth == innerWidth`, 0 overflowing elements on `/`, `/architecture/`, `/activity/`, `/now/`, `/notes/`.
- Language toggle: removed. No `lang-toggle` / `lang-zh` / `lang-en` / `data-lang` references remain; `node --check` passes on the inline script.
- Internal link checker over all HTML files: 0 broken relative links.
- Final-review fixes: rgx first snapshot unified to 2026-11-24; roboguide-mcp split into start 2026-11-09 / baseline v0.5 2026-11-30; JSON-LD name is `Eric (Ikalus)`; `/notes` and `/activity` carry email + LinkedIn; terminal no longer says `Semi-Private` / `SNAPSHOT_ONLY`.

## Remaining / owner action

1. **GitHub Bio** — still the old text. `gh` token lacks `user` scope and browser fill on `github.com/settings/profile` is ignored (CSP + synthetic input). New bio to paste:
   `Auditable AI-agent infra: MisakaNet 568★ · 1,200 lessons · Industrial RAG 230k chunks. Open to Staff/AI-Infra — eric@misakanet.org`
2. **LinkedIn About** — headline is saved. The About draft (1,467 / 2,600 chars) is in the edit form but needs one click on **保存**; the form is an SPA whose refs expire between tool calls, and the owner was actively using the machine, so the click was not forced.
3. **Decompile-pcode language** — `.gitattributes` pushed; GitHub recomputes language stats asynchronously.
4. **Pinned repos** — already match the recommendation; no UI change needed.

## Boundary

Private systems stay name/design-only. No private repository links, no customer fixtures, no commit totals as a quality signal.

## Round 2 (2026-12-03, after the Gemini re-review)

Commit `a03d445`.

| Fix | Where |
|---|---|
| Regenerated all 13 share cards with `Eric (Ikalus)` + `eric@misakanet.org` (old cards predated the rename) | `og.png`, `og/*.png`, generator `D:/tmp/genog.mjs` |
| rgx "fourteen days" → "seven days" (2026-11-17 → 2026-11-24 is 7) | `cases/rgx-format-layer-strangler.html` |
| Dropped leftover Chinese (`分割线17/20/21`, `方案A`) | `cases/openclaw-error-handler-pr-battle.html` |
| Terminal milestones back in reverse-chronological order (11-30 before 11-24) | `index.html` |
| Removed the duplicated `Baseline v0.5` line; roadmap renamed to "plugin v2" | `now/index.html` |
| Identity in og/twitter meta, manifest developer, llms title, page titles | `index.html`, `manifest.json`, `llms.txt`, `architecture/`, `activity/` |
| `6,074 Clones` moved off the homepage into `/notes`; homepage heading → "Engineering notes & postmortems"; two linkless cards removed (16 notes) | `index.html`, `notes/index.html` |

**Open item (not changed, needs a decision):** the site still says plugin `v1.5.35`; the latest GitHub release is `v1.5.39` (2026-12-03). Updating it is a data edit, so it was left for the owner.
