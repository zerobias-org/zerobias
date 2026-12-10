# CLAUDE.md

Self-contained guidance for [Claude Code](https://claude.com/claude-code)
and other AI coding agents working in the `zerobias-org` open-source
meta-repo. Read this file first; everything you need to bootstrap the
workspace, update it, and work inside any sub-repo is here.

---

## What this repo is

The **`zerobias-org` open-source meta-repo**. It ships only this
documentation and a few helper scripts. The scripts clone every public
repository from the [`zerobias-org`](https://github.com/zerobias-org)
GitHub organization into this working tree as **standalone git clones**
— no submodules, no pinned SHAs, no meta-repo state to maintain.

Each subdirectory (`./framework/`, `./module/`, `./product/`, etc.) is a
fully-independent git clone. The meta-repo's value is giving the agent a
**single working tree** spanning the whole open-source surface so it
can read, search, and reason across all of them at once. PRs always go
to the sub-repo's own GitHub remote.

For a human-oriented overview (vocabulary, repo inventory, common
tasks), see [`README.md`](README.md). This file gives the agent-oriented
view.

---

## First-action checklist

Before doing anything substantive, orient yourself:

1. **Is the workspace bootstrapped?** Look for sub-repo directories at
   the meta-repo root (e.g. `framework/`, `module/`, `vendor/`). If
   they're missing, the user has only cloned the meta-repo skeleton —
   run the bootstrap before continuing:

   ```bash
   ./scripts/clone-all.sh        # clones every public zerobias-org repo
   ```

   Requires the GitHub CLI (`gh`) authenticated. If `gh` isn't ready,
   tell the user to run `gh auth login` first rather than trying
   workarounds.

2. **Did the user ask to refresh / update / sync everything?** Use
   `update_all.sh`, ideally with `--dry-run` first so the user sees
   the audit table before anything changes:

   ```bash
   ./scripts/update_all.sh --dry-run    # audit only
   ./scripts/update_all.sh              # interactive plan-then-execute
   ./scripts/update_all.sh --yes        # no prompts: apply the safe plan
   ```

   Agent sessions have no terminal: after the user approves the
   dry-run plan, run with `--yes`. It skips every repo that needs a
   decision (dirty / ahead / diverged / detached) and never stashes,
   discards or resets — report those repos back to the user instead.

   The script is safe-by-default: it audits every sub-repo, prompts
   only for dirty/divergent ones, prints the full plan, and asks one
   confirmation before any destructive action.

3. **About to edit inside a sub-repo?** Always load that sub-repo's
   own docs first — they override anything in this file. Look for, in
   priority order:

   - `<sub-repo>/README.md` — always present, always authoritative
   - `<sub-repo>/CLAUDE.md` — agent rules for that sub-repo
   - `<sub-repo>/CONTRIBUTING.md` — PR mechanics, scaffold scripts,
     validation steps (`schema/CONTRIBUTING.md` is particularly
     detailed)
   - `<sub-repo>/.claude/` — sub-repo-specific skills, agents,
     settings, hooks
   - `<sub-repo>/.github/workflows/` — what CI will actually run on
     the PR (useful for matching local validation to CI expectations)
   - `<sub-repo>/MIGRATION_STATUS.md` — present in some content repos
     (`vendor/`, `suite/`) that are mid-Lerna→Gradle migration; tells
     you which command stack is canonical right now

4. **Was the user vague about which sub-repo a change belongs in?**
   Ask before editing. Common ambiguities:
   - "module" alone could mean the spec (`module/`), the ETL
     (`collectorbot/`), or the AuditgraphDB schema (`schema/`).
   - "vendor X" might need entries in `vendor/`, `product/`, `suite/`,
     and `segment/` — add them in that order.
   - "framework" can mean the framework itself (`framework/`), the
     standard it cites (`standard/`), or a crosswalk to another
     framework (`crosswalk/`).

5. **Did the user ask to add a product / vendor / compliance content,
   a schema, or wire up a full data integration?** Three skills, pick by
   scope. Each is the synced copy of a sub-repo skill — **route to it and
   let it run; never re-describe or shortcut its flow here.** The copy's
   header names its source and execution context (work from that sub-repo,
   git operations target that sub-repo).
   - **Catalog content** (a vendor, a suite, a product with its components /
     editions / segments): run the leaf skills **in dependency order, each
     org-first into the same org** — `/vendor--create-vendor` →
     `/suite--create-suite` (only for a genuine umbrella; default is no
     suite) → `/product--create-product`. Each one checks whether its
     package already exists and asks what to do. There is no meta-repo
     orchestrator for this — the leaves are the flow. ⚠ Not yet covered by
     any skill: compliance features (`compliance_feature/`), their
     `supports.yml` wiring in `segment/`, and control links
     (`elements.yml`) — author by hand per
     [`.claude/docs/catalog-content-model.md`](.claude/docs/catalog-content-model.md)
     until a leaf skill exists.
   - **Full data integration** (catalog **+** schema **+** Hub module **+**
     collectorbot): use
     [`/create-connector`](.claude/skills/create-connector/SKILL.md). It
     **delegates Part 1 to the three catalog leaf skills above**, then adds
     the module and collectorbot via per-phase sub-agents / handoffs. ⚠ Its schema step
     still says "target a base interface, defer the schema"; that is
     superseded — collectors emit the package's concrete classes, so the
     connector flow must run `/schema--create-schema` before the collector.
     Design pass pending.
   - **Schema only** (classes / interfaces / fields for a product, or a
     link or interface the base schema lacks — **no** catalog work, **no**
     module): use `/schema--create-schema` (source:
     [`schema/.claude/skills/create-schema/SKILL.md`](schema/.claude/skills/create-schema/SKILL.md)).
     One rule to know before routing: **nobody edits the base schema in a
     contribution PR** — what base lacks is declared in the vendor package
     as a `<Vendor><Base>Base` interface extending base, and zb owners
     promote at review. The skill owns everything else.
   - Underlying model for all catalog content:
     [`.claude/docs/catalog-content-model.md`](.claude/docs/catalog-content-model.md).

---

## Windows sessions — WSL only, one session only

Everything in this org runs **only on Ubuntu**; on Windows the sole
supported path is WSL 2 end-to-end. The user walkthrough is
[`docs/WindowsWSLSetup.md`](docs/WindowsWSLSetup.md) — send Windows
users there.

- **If this session runs on native Windows** (prompt `PS C:\`, paths
  under `C:\` or `/mnt/c/...`): your ONLY job is getting WSL 2 +
  Ubuntu installed (steps 0–2 of the guide). REFUSE everything else —
  no cloning, editing, git operations, or running anything against
  these repos, and no relaying work to or from a WSL session. Point
  the user to their WSL session instead. Never ping-pong a task
  between a Windows agent and a WSL agent.
- **Offer Remote Control proactively** when the user wants to drive
  the session from the Claude desktop, web, or mobile app — that, not
  a second agent, is the supported way. Ways in: launch with
  `claude --remote-control`; `/remote-control` in a running session;
  always-on via `alias claude='claude --remote-control'` in
  `~/.bashrc`; headless host via `claude remote-control`; or combined
  with credential setup:
  `./scripts/setup-org-credentials.sh --launch --remote-control`.
- **In a WSL session: setup in the terminal, then hand off.** Logins
  and credentials are terminal work — `gh auth login`, `claude`'s
  first-run login, and `./scripts/setup-org-credentials.sh` (run by
  the user themselves, outside Claude) all need the Ubuntu terminal.
  Encourage the user to stay there until setup is green; once it is,
  suggest moving to the Claude desktop or mobile app via Remote
  Control (`/remote-control`, or relaunch with
  `claude --remote-control`) for everything after.

---

## Concepts at a glance

Route a request to the right sub-repo with
[`docs/Concepts.md`](docs/Concepts.md) and the "Repository reference"
section of [`README.md`](README.md). Two rules that live only here:

- `util/` (load-bearing libraries incl. the `zbb` Gradle plugin) and
  `devops/` (reusable GitHub Actions and workflows) — changes cascade
  across the org; coordinate first.
- `framework_test/` is an actual GitHub fork of `framework/` for CI
  validation; don't contribute compliance content there.

---

## MCP servers (when available)

Two ZeroBias MCP servers extend an agent's reach in this ecosystem.
Both require a ZeroBias account; neither is guaranteed to be
configured for the current user.

**Check availability first — then diagnose the LAUNCH, not the
registration.** Look at your tool list for the prefixes below. In
these repos the MCPs are configured by committed `.mcp.json` files
holding only `${VAR}` templates; credentials arrive from the
environment claude was launched with (a **zbb slot**). So a missing
tool, a 401, or a `MISSING_ENV_VAR` / `NOT SET` from `zb` almost
always means the session wasn't launched through a slot — not that
registration is missing. Don't silently work around it and don't
fabricate tool calls. The fix, offered to the user:

1. **One-time per org/env:** the user runs
   `./scripts/setup-org-credentials.sh` themselves in a normal
   terminal (never inside a Claude session). It finds/creates the
   slot, stores the keys, and wires `~/.npmrc` + the zb `env` profile
   (`${VAR}` placeholders).
2. **Relaunch through the slot:**
   `./scripts/setup-org-credentials.sh --launch`, or
   `zbb --slot <slot> exec claude` from a content-repo root.

**Never register these MCPs with literal keys** (`claude mcp add`
with a pasted key, at any scope): a baked key silently overrides the
slot identity of every future session — it will connect, but as the
wrong org. If the user wants user-scope coverage outside these repos,
the registration must use the same `${VAR}` template form as the
repos' `.mcp.json` (see [`docs/MCPs.md`](docs/MCPs.md)).

**Multi-org / multi-env = one zbb slot each** (`<env>-<org-prefix>`);
identity is chosen at launch time by picking the slot, and switching
means restarting claude through the other slot (env is read once at
startup). `zb profile` switching is NOT the mechanism — the active
`env` profile deliberately follows the launch environment.

### Tool-use rules

**`zb-knowledge`** (`mcp__zb-knowledge__*`, semantic code search): reach
for it *before* grepping the cloned working tree when the question is
open-ended ("how is X done across the org?"); for a targeted lookup of a
known symbol or file, plain `grep`/`Read` on the local clone is fine.

**`zb`** (`mcp__zb__zerobias_*`, the ZeroBias SDK against the live
platform) **mutates real platform state** when you call write
operations. Treat any non-`list`/`get` call as a hard-to-reverse
action and confirm with the user before executing it.

Setup details for either server: [`docs/MCPs.md`](docs/MCPs.md).

---

## CLI tools (offer to install / keep current)

Sub-repo workflows assume `zbb` (`@zerobias-org/zbb`) and
`@zerobias-com/platform-dataloader` are installed. Before running them,
check they are; if missing or stale, **offer** to install or update —
never silently work around a missing tool, and never auto-upgrade
without asking. Install/update recipes, the global-install 401 rule,
the GitHub Packages Maven token and dataloader details live in the
`/zerobias-cli-setup` skill
([`.claude/skills/zerobias-cli-setup/SKILL.md`](.claude/skills/zerobias-cli-setup/SKILL.md)).

Rules that always apply:

- **Never omit the stack.** The shared credentials (`ZB_TOKEN`,
  `ZB_API_KEY`, `ZB_ORG_ID`, …) live once per slot on the `dev` stack and
  reach content stacks by import; never `env set` them on a content stack
  (the override shadows the import and rotation stops propagating). From
  a directory without a `zbb.yaml`, ALWAYS pass `--stack` — a stackless
  launch silently gets no credentials. Universal form:
  `zbb --slot <slot> --stack <stack> exec claude`.
- **Tokens:** never paste a literal token into any `.npmrc`, and never
  ask the user to paste a token into the session.
- **Pinned versions:** if a sub-repo documents a pinned `zbb` version,
  honor it instead of `@latest`, and ask before changing it.

---

## Finding & reusing work on GitHub (`gh` CLI)

**Proactively offer** to dig through the org's GitHub whenever a user
references past work — "I had a PR for X", "there's a branch somewhere",
"did we ever try Y?" — and reuse old PRs or branches instead of starting
from scratch. Recipes: the `/github-discovery` skill and
[`docs/GitHubDiscovery.md`](docs/GitHubDiscovery.md).

---

## Working inside a sub-repo

Each sub-repo is an ordinary git clone. The meta-repo doesn't track or
pin sub-repo state — anything committed inside a sub-repo lives in
*that sub-repo's* history only. Load the sub-repo's own docs first (see
First-action checklist #3), branch, validate, and open the PR against
the sub-repo's own GitHub remote (see Editing rules).

Once the PR merges in that sub-repo, the work is done. **No follow-up
meta-repo commit is needed** (and would be a no-op, since the meta-repo
ignores sub-repo directories).

---

## Editing rules

- **Conventional commits everywhere** — `feat:`, `fix:`, `chore:`,
  `docs:`, `deps:`. Scope where it adds value (e.g.
  `feat(module): add Okta API client`).
- **Never commit on `main` or `master`** inside a sub-repo. Always
  branch first.
- **Several content repos PR against `dev`, not `main`.** Check the
  sub-repo's README before pushing.
- **Don't add LICENSE files to sub-repos** without checking what each
  already has. The meta-repo has no LICENSE — flag this to the user
  rather than picking one.
- **Don't create CONTRIBUTING.md or LICENSE in this meta-repo** unless
  the user explicitly asks. They've been intentionally deferred.
- **Never edit generated `<repo>--<skill>` dirs under `.claude/skills/`.**
  They are gitignored copies of sub-repo skills and slash commands, regenerated by
  `scripts/sync-skills.sh` (run automatically by `clone-all.sh` and
  `update_all.sh`). Each copy's header names its source — edit that
  source skill in its sub-repo instead. When following one of these
  skills, honor its execution-context header: work from the named
  sub-repo directory, and git operations target that sub-repo.

---

## Cross-repo work

Some tasks span multiple sub-repos. Common patterns to recognize and
flag to the user *before* editing:

- **New product** (`product/`) → typically needs `vendor/`,
  `segment/`, possibly `compliance_feature/` entries
- **New framework** (`framework/`) → often pairs with a `crosswalk/`
  mapping and may reference `standard/`
- **New Hub integration** (`module/`) → typically needs
  `collectorbot/` (ETL) and `schema/` (AuditgraphDB types)

When the change spans repos, list the affected sub-repos to the user
*before* editing, so they can confirm or redirect.

---

## Generated code

Several sub-repos (especially `module/`, `types/`, `schema/`) include
generated TypeScript / OpenAPI artifacts.

- Don't edit files inside `generated/` directories directly.
- The OpenAPI spec, JSON schema, or `.yml` source is the source of
  truth — edit that, then regenerate via the sub-repo's
  `npm run generate` (or equivalent).
- If unsure whether a file is generated, check the sub-repo's
  `README.md` before editing.

---

## When asked about closed-source platform pieces

This meta-repo only covers the **open-source** half of ZeroBias. If a
developer asks about:

- Authentication services (Dana / Hydra)
- The Hub server / node runtime
- The internal platform monorepo, REST/GraphQL APIs, dataloader
- Internal infrastructure (Terraform, Helm, deployment slots)

…those live in a separate, **private** organization and aren't
accessible from this repo. Be honest: tell the developer the code isn't
visible here, point at [`docs/Architecture.md`](docs/Architecture.md)
for the public contracts the open-source side must honour, and suggest
they consult their internal docs.

---

## Quick reference

- **Human-facing overview & repo inventory:** [`README.md`](README.md)
- **Domain vocabulary (deep):** [`docs/Concepts.md`](docs/Concepts.md)
- **"I want to do X" routing (deep):** [`docs/DOCUMENTATION_INDEX.md`](docs/DOCUMENTATION_INDEX.md)
- **MCP server setup (`zb-knowledge`, `zb`):** [`docs/MCPs.md`](docs/MCPs.md)
- **Find/reuse GitHub PRs, branches, code (`gh`):** [`docs/GitHubDiscovery.md`](docs/GitHubDiscovery.md)
- **Cross-repo dependency / `npm link` patterns:** [`docs/LocalDevelopment.md`](docs/LocalDevelopment.md)
- **NPM registry / `ZB_TOKEN` setup:** [`docs/RegistrySetup.md`](docs/RegistrySetup.md)
- **Hub modules deep dive:** [`docs/Modules.md`](docs/Modules.md)
- **Architecture & platform contracts:** [`docs/Architecture.md`](docs/Architecture.md)
- **Dataloader artifact types & relations:**
  [`.claude/docs/dataloader-artifact-map.md`](.claude/docs/dataloader-artifact-map.md)
  — every loadable artifact type, its manifest files and linking fields;
  interactive diagram at [`artifact-map/index.html`](artifact-map/index.html)
- **Catalog content model (enums, validation, feature wiring):**
  [`.claude/docs/catalog-content-model.md`](.claude/docs/catalog-content-model.md)
  — how vendor / product / segment / compliance_feature content is structured,
  validated (the gradle gate, **not** `npm run validate`), and wired
  (product → `segments` → segment `supports.yml` → `complianceFeature`). Read
  before authoring or reviewing any catalog PR by hand.
