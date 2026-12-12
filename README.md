# regula

Shared CI and dependency policy for my projects.

These are [Renovate shareable presets](https://docs.renovatebot.com/config-presets/).
They are not applied by any tool in this repo — Renovate fetches them at run time
from repositories whose `.github/renovate.json` extends them:

```json
{
    "$schema": "https://docs.renovatebot.com/renovate-schema.json",
    "enabled": true,
    "dependencyDashboard": { "enabled": false },
    "extends": [
        "github>jheddings/regula",
        "config:recommended",
        "github>jheddings/regula:typescript"
    ]
}
```

Renovate resolves `github>jheddings/regula:typescript` to `typescript.json` in
this repository's root. The `.json` extension is never written in the reference.
A reference with no preset name — `github>jheddings/regula` — resolves to
`default.json`.

`default` is listed first on purpose. Renovate evaluates `packageRules` in
order and a later match wins, so the baseline has to sit ahead of the ecosystem
preset for the ecosystem preset to be able to override it. The Python runtime
holdback in `python` depends on this.

## Presets

| Preset | Applies to | What it does |
| --- | --- | --- |
| `default` | Every repository | Baseline labels, automerge policy, and range strategy |
| `typescript` | npm projects | Groups `typescript` with the typescript-eslint family |
| `golang` | Go modules | Groups `golang.org/x/**`; rewrites import paths on major updates |
| `python` | Python projects | Holds back Python runtime major and minor updates |
| `boiler` | Repositories the Boiler serves | Tracks `.boiler/station.toml`; moves each Station tool with its other pins; turns automerge off |

**`default`** also pins `semanticCommits` to `enabled` rather than leaving it
at `auto`. Renovate auto-detects the convention by scoring the last 20
non-merge commits — plus one for each that parses as `type(scope): subject`,
minus one for each that does not — and enables semantic titles only when the
score is positive. A repository whose history is mostly generated commits
therefore scores negative and gets unprefixed Renovate titles, even though the
convention here is Conventional Commits everywhere. Pinning it skips the vote.

**`default`** is the policy that used to live only in the self-hosted bot's
`config.js`, where the Renovate GitHub App could not see it: the `dep:*`
ecosystem labels, automerge for CI dependencies and stable-major patches,
`rangeStrategy: "bump"`, and `lockFileMaintenance`. Moving it here lets either
bot apply the same policy. Credentials cannot follow — `hostRules` stays in the
self-hosted config, and the App needs the equivalent registry secrets set in its
own dashboard.

**`typescript`** exists to fix a recurring stall. `@typescript-eslint/*` declares
a `peerDependencies` range on `typescript`, so a new TypeScript major cannot
install until typescript-eslint widens it, and the upgrade PR sits red with
`ERESOLVE` until someone notices it went green. TypeScript 6 was blocked this way
for 36 days. Grouping the packages means the enabling typescript-eslint release
lands in the same PR as the major, so the upgrade resolves atomically.

**`golang`** groups `golang.org/x/**`, which release in lockstep.

**`golang`** also enables `gomodUpdateImportPaths`. Without it, a major update
to a module with a `/vN` path suffix only adds the new module to `go.mod`
beside the old one and leaves every import where it was. The code still builds
against the old major, CI passes, and the PR changes nothing until someone
migrates the imports by hand. With the option on, Renovate rewrites the imports
and tidies `go.mod`, so the PR builds against the new major and a breaking API
change fails CI where it belongs.

**`golang`** also enables `gomodTidy`. `gomodUpdateImportPaths` runs
`go mod tidy` only on major updates, so a minor or patch update adds the new
version's `go.sum` lines and never removes the old ones. Those stale lines pile
up on `main` and fail any `go mod tidy -diff` check in CI. With the option on,
every Go update leaves `go.mod` and `go.sum` tidy.

**`python`** holds back major and minor updates to the Python runtime; those
moves are made deliberately. Dev tooling (`ruff`, `pytest` and the like) is
labelled `dep:ci` and automerged by `default`, so every repository gets it.

**`boiler`** points the `mise` manager at `.boiler/station.toml`, the Station's
tool declaration. Renovate finds the lock beside it, `.boiler/mise.lock`, and
regenerates it by running `mise lock` from `.boiler/`. Because the file is not
named like a mise config, that run cannot find it unless `.boiler/` also holds a
`.miserc.toml` that names it:

```toml
override_config_filenames = ["station.toml"]
```

Without that file every Station bump arrives with a stale or broken lock, which
the Boiler's `mise install --locked` refuses after merge. The preset also groups
each Station tool with the same tool elsewhere in the repository: Go with the
`go` directive, Node with `setup-node` and the `node` image, uv with `setup-uv`
and the uv image, and just with `rust-just` pins in workflows.

**`boiler`** also turns automerge off for every update type. The Boiler merges
these repositories' updates once its Inspection, and a Proof where one is asked
for, has passed judgement; Renovate's automerge sees only GitHub's checks and
could merge first. List `boiler` after `default` and any ecosystem preset so
its rule wins over their automerge rules:

```json
"extends": [
    "github>jheddings/regula",
    "config:recommended",
    "github>jheddings/regula:golang",
    "github>jheddings/regula:boiler"
]
```

A repository that extends `boiler` only to track its Station's tools can turn
automerge back on in its own `packageRules`. The Boiler's labels —
`boiler:inspect`, `boiler:merge`, `boiler:proof` — stay in each repository's
config: they are per-project choices, and a label added by a preset cannot be
taken off.

## Notes

These file paths are load-bearing. The reference string is committed into every
consuming repository, so renaming this repo or any preset file breaks Renovate
for each one — as a fatal config error, not a degraded run.

Repository settings, labels, and the consuming repos' `.github/renovate.json`
files are managed declaratively by [kodex](https://github.com/jheddings/kodex).
