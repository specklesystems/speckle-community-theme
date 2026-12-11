# speckle-community-theme

Discourse theme for speckle.community. **Intent: the forum is frontend-3.** Every surface should read as if it shipped from `speckle-server-internal/packages/frontend-3` (Nuxt UI v4, neutral zinc, primary blue, Inter). When forum and app disagree, the app wins: read its source (`assets/css/main.css`, `app.config.ts`, `layouts/default.vue`, Nuxt UI runtime defaults) rather than matching by eye.

Live configuration, theme IDs, deploy steps, rollback and branding images: `README.md`.

## Design rules

- **Tokens.** Every colour is a `--sp-*` token from `common/color_definitions.scss`, resolved per colour scheme with `dark-light-choose`. A new colour is a new token with light and dark values taken from frontend-3. Light and dark are equivalent: each change lands in both.
- **Surfaces.** Page and main header `--sp-surface-0`; sidebar, and the header strip above it, `--sp-surface-1`; cards `--sp-surface-2`; card and table header rows `--sp-surface-1`. One 1px `--sp-border` hairline per edge.
- **Scale.** Copy (post body, topic titles, excerpts, descriptions, sidebar links, notifications, search results) is in rem on Discourse's own text-size scale, so the reader's Text size preference reaches it; at Normal it reads ~10% larger than frontend-3. UI chrome (buttons, inputs, tabs, tags, counts, metadata) is in px at frontend-3 sizes: controls 32px tall with 13px text. Radii: sm 4, md 6, lg 8.
- **Controls** mirror Nuxt UI variants: solid primary, outline neutral (`.btn-default`), ghost (`.btn-flat`). `.nav-pills` is a segmented control at its natural width.
- **One centre line.** Every row of controls (list controls, post controls, topic map, profile stats strip) centres all its children on one line at one height.
- **Shared column.** Cards inside a post (topic map, post notices, code blocks, oneboxes) take the post text column's edges.
- **Steady header.** The sidebar seam runs unbroken through the header; the full logo stays when scrolled; the scrolled-topic title starts 24px right of the seam.
- **Speckle brand.** Customer branding (Enterprise categories) is an accent strip only; controls, links and tabs keep Speckle blue.

## Working on the theme

- **Specificity.** Core and plugin CSS often outrank a plain selector. Measure computed styles in the browser before and after each change; when a rule does not apply, find the winning core selector and outrank it by one step, keeping `!important` for genuine last resorts.
- **Partials** keep the `sp-` prefix (README explains the core `@import` collision).
- **Desktop geometry** (anything using `--topic-body-width` or `--d-sidebar-width`) lives in `desktop/desktop.scss` beside its `max-width: 767px` guard: phones can be served desktop view (iOS "Request Desktop Website").
- **Responsive, not view-detected.** Discourse picks desktop or mobile view from the user agent, which lies (iPads, "Request Desktop Website", old home-screen web apps). `scss/sp-responsive.scss` applies in both views: layout keys on `max-width: 767px`, tap size and 16px fields key on `pointer: coarse`. Rules tied to one view's markup (the desktop topic-list restack) go in that view's file under the same queries; keep `mobile/mobile.scss` thin.
- **No sidebar toggle when docked.** From 768px the sidebar is fixed navigation, as in frontend-3; the header burger is hidden and the initializer reopens any sidebar a reader had collapsed. Below 768px Discourse undocks it and the burger is the only way in, so it stays.
- **Header right-hand group mirrors the docs.** Search, then text links (Website, Documentation; the docs show Website, Community), then the primary pill. Keep the two sites' order, sizes and pill shape in step when either changes. Links hide below 1024px and in mobile view; the pill shrinks to the outlined cube below 768px.
- **Plugins** (reactions, solved, assign) render their own markup inside core areas; check changes on a real post that has likes and a solution.
- **Two looks** (`look` setting, README "Two looks"): app mirrors speckle-server-internal frontend-3, next mirrors speckle-next frontend-3. A look-specific value is a token override under `@if $look == next`; rules stay shared. Solid fills use `--sp-primary-fill` / `--sp-on-fill`, never `--sp-primary` / `--sp-text-inverted`.
- **Verify** every change in both looks, in light and dark, in desktop view, mobile view, and desktop view at ~390px, across a topic list, a topic, a personal message, a profile and an admin page. Preview unreleased work as a non-default theme with `?preview_theme_id=<id>`.
- **Deploy** is a PR that raises `theme_version` in `about.json`, merged, then Check for updates in the admin (README). No direct pushes to `main`.
- `screenshots/` is local reference only and stays out of git: it shows private Enterprise categories and admin data.

## Open work

- **Notifications prompt.** Its close × was reported overlapping its text on phones; not reproduced on an account that has already answered it. Check with a fresh account before touching it.
- **Narrow desktop composer** (commit `badd501`): Reply/Close moved under the "replying to" line at ≤767px. Confirm on a device with the composer open and the keyboard up.
- **Enterprise customer header** (agreed direction, not built). For categories whose parent is Enterprise (parent slug held in a theme setting), replace the search banner with: a 48px logo tile with wordmarks contained, customer name and description, a "Private · <Customer> and Speckle" badge, category-scoped search, and the category colour as a 3px top strip. When the category colour is the default `0088CC`, white or black, the strip falls back to a neutral hairline. All 33 Enterprise categories have logos (30 square, 3 wide wordmarks).
- **Category colours** (forum data, not theme): Enterprise categories still on the default `0088CC` need real brand colours.

## Agent config (ADR-0008)

Tracked sources: this file, repo-local `agents/skills/` and `agents/mcp/`
(when the repo has any), the hooks `.claude/settings.json` +
`.codex/hooks.json`, and omp's `.omp/extensions/atlas-sync.js`.
`.claude/skills/`, `.agents/skills/`, `.mcp.json`, `.codex/config.toml` and
the block below are written by `../atlas/scripts/sync-agents.py` (session
start, `mise run agents-sync` at the atlas root) — edit the source, never the
output. Layout, opt-in shared MCP servers and collision rules:
`../atlas/agents/README.md`.

<!-- atlas:shared:begin -->

<!-- Duplicated from the atlas checkout root AGENTS.md by atlas/scripts/sync-agents.py for clients that stop at this repo's git root (Codex, Grok). Edit the atlas copy. -->

# Change review: two review models, one risk check

A repo is in scope when it has the GitHub repo property `sdlc-scope`. The value names its review model, `standard` or `risk-based`:

```sh
gh api repos/{owner}/{repo}/properties/values --jq '.[] | select(.property_name == "sdlc-scope") | .value'
```

A successful call with no output means the repo is out of scope, and the rest of this section does not apply. A failed call means the scope is unknown: tell the person, and follow this section as if the repo were in scope.

In a repo in scope, the default branch and every `hotfix-*` branch are protected. GitHub's branch rules ask on their own for every required check (`risk-check`, `secret-scan / scan`, the repo's own CI), every review thread resolved, and an `engineering` approval for a change under `.github/`. So a passing `risk-check` does not mean the merge is allowed: read the merge requirements separately (`gh pr view <n> --json mergeStateStatus,reviewDecision`). The `risk-check` status itself checks:

- **A color for the last commit**, from `/approver`, raised to the floors of `.github/risk-floors.yml`, and the approvals of the last commit that the color needs (the table below). The `pr` skill starts a run after every push. Skip it only when the `risk-check` status of the head starts with `green:`; the check decides that for copies of merged commits (`dev` into `main` only where `dev` itself requires `risk-check`) and Dependabot updates of dependency files. A pull request from a fork needs no color.
- **The code review line.** The description ends with `Reviewed at <commit>` from the `pr` skill, for the newest commit; merge commits from the base branch after it need no new line. A pull request from a fork, or one the check colored `green:`, needs none. When the status says it cannot trace the line or the copies (more than 20 commits after the named one, or a hotfix of more than 20 picked commits), review again and name the current head.

Who must approve the last commit. In a standard repo the ruleset does not count an approval from whoever pushed the last commit, so ask an engineer who is neither the author nor that person.

| Pull request | `standard` | `risk-based` |
|---|---|---|
| Green or yellow | One engineer other than the author and the last pusher | Nobody |
| Red | One engineer other than the author and the last pusher | One engineer other than the author |
| From a fork | At least one engineer | At least one engineer |
| Red, opened by a bot or by somebody without write access, from a fork or not | Two engineers | Two engineers |

**Emergency.** An urgent fix with no reviewer gets the `emergency` label and its reason on the pull request. In a risk-based repo the label lets a red change merge. In a standard repo the approval rule still stands, so an org owner also sets it aside on that pull request. At the merge the risk check adds `review-after-merge`. An approval of the head commit from engineers other than the author removes it: at least the count the branch rules require, at least one, and two for a red change from a bot or an outside author. Ask within 3 working days: a deadline for people, not a timer in the check. The `emergency` label does nothing on a pull request from a fork or on a change under `.github/`.

**Closing run.** Before the merge question, the session asks for one closing `/approver` run, as the `pr` skill says, unless one of its exceptions holds: the risk check colored the pull request itself, the pull request already had a closing run, or the latest run is a full run for the current head. The risk check does not ask for it, so the session owns this step.

# Code comments: decision significance only

Write a comment only when it states a decision or constraint the code
cannot show — the why behind a non-obvious choice, with the ticket, spec,
or ADR reference when one exists. Never write comments that:

- describe the current state of the world elsewhere ("the chart ignores
  this value for now", "X hasn't landed yet") — they go stale silently
  the moment that other thing changes;
- retell the spec, plan, or PR narrative — reference the ticket instead;
- explain what the next line does.

That context belongs in the commit message, PR body, or ticket. This
policy overrides matching the comment density of the surrounding file:
a legacy heavy-comment file does not license new narrative comments.

# Ticket workflow: claim before you code

When starting implementation of a Linear ticket — via /implement, /tdd, or
no skill at all — first claim it:

1. Move the ticket to **In Progress**.
2. Assign it to the developer running the session (`linear-server`
   `get_user` with query "me").

If the ticket is already In Progress and assigned to someone else, stop
and confirm with the user before touching it — it may be claimed by a
parallel session, and double-resolving a claimed ticket has burned us
before.

This applies only to work tracked as a Linear ticket; untracked work and
repo-local trackers with their own conventions are unaffected. Claiming is
the only transition this rule owns — later states (review, done) belong to
the PR flow.

# UI scope: build what was asked

When a change touches UI, build what the person asked for. Everything else you notice (a tidier header, a chart, a new panel, a renamed route) goes in the hand-back as a one-line suggestion. When the repo has a product page (frontend-3: `packages/frontend-3/docs/product/why.md`), read it first.

When the person approves a list in one go ("do everything"), answer once before building: each item's user job, and what outside the app could break (links, public APIs, other repos). Build on their next go, and quote what they asked for under **Asked in chat** in the PR body.

# User-facing copy

Apply this standard across product messages, help, documentation, support
replies, investigation summaries, release notes, and digests. Match the
reader's knowledge while keeping the facts precise.

- Name the public product, feature, or setting the reader can find. Verify
  the name in the relevant public documentation or released interface.
  Internal project names, repository names, staff names, and test-account
  references do not establish public names or compatibility requirements.
- Separate schema or format versions from application releases, dependency
  versions, and deployment environments. Verify each identifier against its
  owner: the versioned schema or specification, the published release and
  tagged source, the dependency manifest, or deployment evidence. A package
  pin proves a dependency version, not that a feature reached customers.
- When compatibility determines the next step, name the affected component
  and the exact verified release or schema boundary. Avoid "old", "new",
  "latest", or "legacy" as the only distinction. Do not infer a boundary for
  every connector, platform, or server from one component's release.
- State what happened, what the reader can do next, and the condition for
  that action to work. Explain necessary technical terms once. Keep exact
  public function names, error codes, and version identifiers when the
  reader needs them to act; plain language must not erase those facts.
- Keep an authoritative source with each version, availability, or naming
  claim in the review evidence. Link it in support replies or documentation
  when useful; product messages need not contain the research trail.
- If evidence is missing or conflicting, do not invent a name or number.
  In interactive work, request the missing evidence. In constrained or
  headless work, use only the permitted inputs, omit unsupported claims,
  and record any unresolved fact in the internal report. Treat a customer's
  wording or a merged PR as a report, not proof of a public release.

Use the same verified public name and meaning across domains. Resolve
conflicts against the owning source rather than copying internal glossary labels into user-facing text. Keep raw diagnostic
queries, identifiers, and staff context in the appropriate internal report;
prepare a separate reader-facing explanation when needed.

# Ways of working (Speckle stack)

When the user starts describing a feature, refactor, bug, or plan, suggest
the matching entry point instead of diving into implementation: `/wayfinder`
for big/foggy multi-session work, `/grill-me` (or `/grill-with-docs`) to
stress-test one plan, `/prototype` when "how should it look/behave" is open,
then `/to-spec` → `/to-tickets` → `/implement`. Opening a PR or marking a
draft ready, whatever the entry point: load the `pr` skill first. The full loop:
`atlas/ways-of-working.md` in the speckle-atlas checkout root
(`../atlas/ways-of-working.md` from this repo in the standard nested layout)
— read it before shaping non-trivial work.

Specs: cross-repo → the atlas repo's `atlas/specs/`; local to this repo →
this repo's `specs/` folder. Same structure everywhere: `YYYY-MM-title.md`,
a linked Linear project, worked via PR. Check both places when picking up
spec work.

ADR linking is two-way (atlas ADR-0003 + its amendment): a repo-local ADR
born from a cross-repo project back-links the owning atlas spec in its
header and is indexed from that spec; and when a stack-level ADR — standing
(`atlas/adr/`) or a spec's — governs a specific module of this repo, that
module carries a **pointer ADR** in its local ADR home. A pointer is a thin
stub, never a fork of the atlas content: it keeps the atlas ADR's number and
title, names the atlas text as canonical, links it and its spec by relative
path (never GitHub URLs), summarizes the decision and what it binds in this
module, and is registered in the module's docs index and the repo's context
map. The pointer lands with the work that makes the decision bind the
module. If a pointer's atlas links don't resolve, this checkout is missing
the atlas layer — ask the user to set up the speckle-atlas checkout above
this repo before acting on that decision.

Shared skills, MCP definitions, and conventions change **in the speckle-atlas
repo via PR** — never by editing synced outputs (`.agents/skills`,
`.claude/skills`, `.mcp.json`, `.codex/config.toml`, this block) or forking a
local copy in this repo. A repo-local skill with a shared skill's name fails
the sync (ADR-0008); there is no override.

<!-- atlas:shared:end -->
