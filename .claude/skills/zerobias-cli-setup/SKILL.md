---
name: zerobias-cli-setup
description: "Install, update or diagnose the ZeroBias CLIs (zbb, platform-dataloader, zb) and their credentials. Use when a CLI is missing or stale, the user asks for the latest tooling, npm i -g fails with 401/E404, gradle or zbb gate fails with 401 from maven.pkg.github.com, zbb preflight exits for a missing dataloader, or you need the full zbb slot/stack env model."
---

# ZeroBias CLI tools (offer to install / keep current)

Some sub-repo workflows go through CLI tools that aren't part of the
meta-repo itself. Before running them for the user, check they're
installed — and if missing or stale, **offer to install or update**
them. Never silently work around a missing tool, and never
auto-upgrade without asking.

### `zbb` — ZeroBias slot/stack orchestrator CLI

Published as `@zerobias-org/zbb`. Powers the canonical compile /
publish / dataloader / slot workflows in `module/`, `vendor/`,
`suite/`, `product/`, `collectorbot/`, `schema/`. The sub-repo's own
docs assume `zbb` is on the user's `$PATH`.

> **Slot/stack env model — never omit the stack.** A **slot** is an
> isolated environment instance (ports, generated secrets, docker
> namespace) but holds NO user env vars of its own — only seven
> `ZB_SLOT*` identity vars. Every real var (credentials included) is
> **stack-scoped**, stored per stack inside the slot
> (`~/.zbb/slots/<slot>/stacks/<stack>/.env`). The shared connection
> credentials (`ZB_TOKEN`, `ZB_API_KEY`, `ZB_ORG_ID`,
> `ZB_PLATFORM_URL`, `KNOWLEDGE_MCP_URL`, `NPM_CONFIG_TAG`) live ONCE
> per slot on the **`dev` stack** (`@zerobias-org/dev-stack`); every
> content stack — this meta-root's included — declares
> `depends`/`imports` on it in its `zbb.yaml` and resolves the values
> transitively (the same inheritance pattern the platform and hub
> stacks use with dana). `scripts/setup-org-credentials.sh` seeds only
> the dev stack; never `env set` those vars on a content stack — a
> per-stack override shadows the import and rotation stops propagating
> there (the script detects and clears such stale overrides). A `zbb`
> command only sees stack vars with a **stack context**: `cd` into a
> repo with a `zbb.yaml`, or pass `--stack <short-name>` (e.g.
> `product`), or export `ZB_STACK`. The meta-repo root ships an
> env-only `zbb.yaml` (stack `zerobias-org`) precisely so cwd
> inference works here too: `zbb --slot <slot> exec claude` from the
> meta-root injects the credentials and the ZeroBias MCPs connect.
> From any directory WITHOUT a `zbb.yaml`, ALWAYS pass `--stack` — a
> stackless launch silently gets no credentials and every ZeroBias MCP
> fails at session start. Universal form:
> `zbb --slot <slot> --stack <stack> exec claude`; a creds-only
> session from anywhere (MCPs yes, repo gates no) is
> `zbb --slot <slot> --stack dev exec claude` (add `--continue` to
> resume a session under a different slot — sessions are keyed by
> working directory, not by slot). One slot per identity: a second
> API key for the same org gets its own named slot —
> `SLOT=<name> ZB_API_KEY=<other-key> ./scripts/setup-org-credentials.sh`
> (a preset `SLOT` skips slot reuse). With several slots holding one
> org, always pass `--slot` explicitly; auto-reuse takes the first
> match.

**Check:**

```bash
command -v zbb >/dev/null && zbb --version    # exits cleanly if installed
```

**Offer to install if missing** (no `zbb` yet means no slot yet, so the
token goes inline — the user pastes it, never you):

```bash
cp .npmrc.example ~/.npmrc                                              # once per machine
ZB_TOKEN='<prod registry key>' npm install -g @zerobias-org/zbb@latest
```

**Offer to update on demand** (when the user mentions "latest", hits a
version-skew error, or asks to refresh tooling) — through the slot,
`@latest` re-resolves to the newest published version:

```bash
zbb --slot <slot> --stack dev exec npm i -g @zerobias-org/zbb@latest
```

> **Global installs — the rule (applies to every ZeroBias CLI).** All of
> them are private packages on `pkg.zerobias.org`; none exist on public
> npm, so always use the full scoped name (`@zerobias-org/zbb`, never
> `zbb`). `npm i -g` **ignores the project `.npmrc`** (npm ≥ 7 reads only
> `~/.npmrc` in global mode) and interpolates `${ZB_TOKEN}` from the
> shell at run time — a plain terminal after setup has NO `ZB_TOKEN`
> (it lives in the slot), so a bare `npm i -g` fails with 401 / `E404`.
> Diagnose with `cd ~ && npm config get @zerobias-com:registry -g`
> (must print `https://pkg.zerobias.org`) and `echo ${ZB_TOKEN:+set}`.
> Fix: wrap in `zbb --slot <slot> --stack dev exec …` or pass the token
> inline; never paste a literal token into any `.npmrc`. Full rule +
> table of globals: [`docs/RegistrySetup.md`](docs/RegistrySetup.md#global-cli-installs).

> **Second credential — GitHub Packages Maven.** Every `zbb gate` /
> `./gradlew` first resolves the `zb.*` gradle plugins from
> `maven.pkg.github.com/zerobias-org/util`, which returns 401 to anonymous
> reads. `settings.gradle.kts` takes the first SET of `READ_TOKEN`,
> `NPM_TOKEN`, `GITHUB_TOKEN` from the shell; it must be a GitHub token
> with `read:packages` (`ZB_TOKEN` cannot substitute). It is personal and
> is NOT in the slot — the user exports it in their shell profile, and
> `zbb exec` passes it through. Symptom: gradle fails at plugin resolution
> with `401 Unauthorized` from `maven.pkg.github.com` (a machine with a
> locally-published build-tools in `~/.m2` is silently exempt). Diagnose
> with the curl probe in
> [`docs/RegistrySetup.md`](docs/RegistrySetup.md#github-packages-maven-gradle-plugins);
> fix = export a `read:packages` token (classic PAT, or
> `gh auth refresh -s read:packages && export GITHUB_TOKEN="$(gh auth token)"`),
> then relaunch. Never ask the user to paste the token into the session.

> ⚠️ Some sub-repos pin a specific `zbb` version in their docs (e.g.
> `module/`'s validate step). If a pin is documented in the sub-repo,
> honor it instead of `@latest`, and ask before changing a pinned
> version.

> Note: there is intentionally no `zbb workspace clone/update`
> shortcut. The bootstrap/refresh flow isn't slot-scoped, so it
> doesn't fit `zbb`'s slot+stack model — the bash scripts in
> `scripts/` are the canonical (and only) path.

### Other CLIs to be aware of

- **`@zerobias-com/platform-dataloader`** (binaries `dataloader`,
  `datasync`) — global; **`zbb` preflight hard-requires it** (`require:`
  in every content repo's `zbb.yaml`, ≥ 1.0.87): `gate`, `dataloader`,
  `publishOrg`, any lifecycle command exits 1 at preflight without it,
  printing the `install:` hint — `zbb` never installs it.
  `setup-org-credentials.sh` installs it when missing and reports when it
  is behind the registry; update with the same slot-wrapped
  `npm i -g …@latest` form as `zbb` above. Freshness checks inside a slot
  must spell `npm view <pkg>@latest version` — the dev stack's
  `NPM_CONFIG_TAG` makes a bare `npm view` resolve a dist-tag the CLIs
  don't have. Reading the installed version: the global `package.json`
  (`dataloader --version` boots the app and dials a DB first, ~5 s).
- **`@zerobias-com/zerobias-mcp`** (binary `zb`) — global; installed by
  `setup-org-credentials.sh`, updated with the same slot-wrapped form.
- **`gh`** — required by `scripts/clone-all.sh` to enumerate the org's
  public repos. The script self-checks and prints install instructions
  if it's missing; you don't need to pre-check.
- **`claude` CLI** — assumed (you're inside it). No version check needed.
