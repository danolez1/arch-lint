# arch-lint

Lint, format and check the architecture of a JavaScript or TypeScript project from one npm package, with a single `check` command that fails your CI build on problems. In a Python project, `check` also runs whichever of ruff and mypy the project configures, and a separate command writes a report on the whole codebase.

Guides are on the [arch-lint docs site](https://danolez1.github.io/arch-lint/).

One install that gives a project ESLint, Prettier, architecture lint rules and headless CodeFlow analysis.

Read the [arch-lint docs site](https://danolez1.github.io/arch-lint/) for setup, detectors, configuration, commands, and integrations.

## Install

```sh
npm i -D @danolez/arch-lint        # or: bun add -d @danolez/arch-lint
npx arch-lint init
npm run check
```

You need Node 20.9 or newer. With pnpm 11, read [Installing with pnpm](#installing-with-pnpm) too.

`init` adds these `package.json` scripts and writes `arch-lint.config.json` if the project has none:

| Script                   | What you get                               |
| ------------------------ | ------------------------------------------ |
| `lint`, `lint:fix`       | ESLint results, with fixes on request      |
| `format`, `format:write` | A Prettier check, or a rewrite             |
| `arch-lint`              | The architecture rules                     |
| `arch-lint:graph`        | The dependency graph checks                |
| `check`                  | Lint, format and rules, with one exit code |
| `codeflow`               | A codebase analysis in `.codeflow/`        |

Scripts you already have are kept unless you pass `--force` to `init`. If `check` is one of yours, run `npx arch-lint check` to get the one described here.

A new config turns on four rules: `no-any`, `no-empty-catch`, `no-console` and `no-narration-comments`.

ESLint, Prettier, typescript-eslint, the React hooks plugin, `eslint-config-next` and the organize-imports Prettier plugin come with the package. `eslint-config-next` also needs your project's own `next` install.

The package is published as `@danolez/arch-lint` (npm refuses the unscoped name as too similar to an existing package); the command it installs is `arch-lint`.

After `init` the usual commands work:

```sh
bun lint                  # npm run lint also works
bun run lint:fix
bun run format            # prettier check
bun run format:write      # prettier write
bun run arch-lint         # architecture rules
bun run check             # lint + format + architecture rules, one exit code for CI
bun run codeflow          # headless CodeFlow analysis into .codeflow/
```

ESLint, Prettier, typescript-eslint, the React hooks plugin, `eslint-config-next` and the organize-imports Prettier plugin ship as dependencies of this package. Nothing else needs installing for JavaScript and TypeScript. Node 20.9 or newer is enough, Bun is not required.

## Architecture rules

Pick the rules for your project in `arch-lint.config.json`:

```json
{
  "extends": ["preset:nextjs"],
  "scan": ["src"],
  "layers": { "backend": ["src/server/"] },
  "rules": { "no-raw-throw": "error" }
}
```

A layer is a named group of paths that a rule can be limited to. There are 99 rules, covering:

- errors, types, logging and environment access
- UI code, such as hard-coded colors, inline styles and touch target size
- database access, transactions and migration safety
- file names, comments and test scripts
- complexity, unused code and repeated code
- the import graph, including cycles and layer boundaries
- Flutter projects written in Dart
- logging of patient data and other sensitive text

You can extend these presets: `recommended`, `nestjs`, `nextjs`, `express`, `react`, `vue` and `angular`. All but `recommended` are framework presets, which add circular-dependency and unused-export checks to it. Vue single-file components (`.vue`) are not scanned.

To adopt a rule in a codebase that already breaks it, record today's findings with `arch-lint arch --update-baseline`. Later runs fail only on new findings. Baselines apply to architecture rules only. ESLint and Prettier problems fail `check` as usual.

[Configuration](docs/CONFIG.md) explains layers, exemptions, baselines and rules written into architecture decision records. See also the [rule list](docs/RULES.md), [rule options](docs/RULE-OPTIONS.md) and the [conventions the rules enforce](docs/CONVENTIONS.md).

## Commands

| Command                                                        | What it does                                                     |
| -------------------------------------------------------------- | ---------------------------------------------------------------- |
| `arch-lint lint [paths]`                                       | ESLint, plus `ruff check` and mypy where each is configured      |
| `arch-lint format [paths]`                                     | Prettier `--check`, plus `ruff format --check` with ruff set up  |
| `arch-lint format:write`                                       | Prettier `--write`, plus `ruff format` with ruff set up          |
| `arch-lint fix`                                                | `lint --fix`, then `format:write`                                |
| `arch-lint check`                                              | `lint`, `format` and `arch` in turn (`--skip-arch`, `--graph`)   |
| `arch-lint arch`                                               | The architecture rules                                           |
| `arch-lint staged`                                             | Lint and format checks on staged files, then the rules           |
| `arch-lint commit-msg <file>`                                  | A conventional commit message check                              |
| `arch-lint hooks install`                                      | Git hooks for pre-commit, pre-push and commit-msg                |
| `arch-lint hooks status`                                       | Exit code 1 when a hook is missing, changed or inactive          |
| `arch-lint init`                                               | The scripts and starter config (`--force`, `--ci`, `--hooks`)    |
| `arch-lint codeflow analyze`                                   | The codebase analysis                                            |
| `arch-lint codeflow verify --envelope <file>`                  | A re-check of dead code and structure findings against the files |
| `arch-lint codeflow audit --envelope <file> --verdicts <file>` | A written audit from an analysis and its verdicts                |
| `arch-lint mcp`                                                | A server for Model Context Protocol (MCP) clients                |

Add `--cwd <dir>` to run a command against another project. Extra flags on `lint` pass to ESLint, for example `--max-warnings 0`.

`arch-lint arch` also takes:

- `--rule a,b` to run selected rules, and `--list` to print every rule
- `--all` to show baselined findings
- `--graph` for the dependency graph checks, and `--watch` to re-run on changes
- `--format text|json|sarif|github|gitlab|metrics|mermaid`
- `--config <file>` to read another config
- `--journal` for the database migration check before a push (add `--base-absent` when the remote has no release branch yet)

## Commands

| Command                       | What it does                                                                                                                                                                    |
| ----------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `arch-lint lint [paths]`      | ESLint, plus `ruff check` and mypy where each is configured. Extra flags pass to ESLint (`--fix`, `--max-warnings 0`).                                                                |
| `arch-lint format [paths]`    | Prettier `--check`, plus `ruff format --check` where ruff is configured.                                                                                                                                 |
| `arch-lint format:write`      | Prettier `--write`, plus `ruff format` where ruff is configured.                                                                                                                                         |
| `arch-lint fix`               | `lint --fix`, then `format:write`.                                                                                                                                              |
| `arch-lint arch`              | The architecture rules. `--rule a,b`, `--all`, `--update-baseline`, `--journal`, `--list`, `--config`.                                                                          |
| `arch-lint mcp`               | Starts the architecture MCP server over standard input and output.                                                                                                              |
| `arch-lint check`             | `lint`, `format` and `arch` in sequence. `--skip-arch` leaves the rules out.                                                                                                    |
| `arch-lint codeflow analyze`  | Headless CodeFlow: analysis, full report, blast radii, churn hotspots, duplicate-code groups and candidate unused functions. Writes into `.codeflow/`.                          |
| `arch-lint codeflow verify`   | Re-checks CodeFlow's dead code and structure findings against the files on disk.                                                                                                |
| `arch-lint codeflow audit`    | Turns an analysis and its verdicts into a written audit.                                                                                                                        |
| `arch-lint staged`            | The lint and format checks on the staged files only, then the rules. `--fix` rewrites, `--no-arch` skips rules, `--allow-partial` checks files that also have unstaged changes. |
| `arch-lint commit-msg <file>` | Checks a commit message: conventional commits, scope warnings, optional banned trailers.                                                                                        |
| `arch-lint hooks install`     | Writes pre-commit, pre-push and commit-msg hooks into `.githooks/` (`--husky` for `.husky/`). `hooks status` compares and exits 1 if anything is off.                           |
| `arch-lint init [--force]`    | Adds the scripts above and an `arch-lint.config.json`. `--ci` writes a GitHub Actions workflow, `--hooks` installs the git hooks.                                               |

`--cwd <dir>` runs any command against another project directory.

The git hooks, the commit message check and the CI workflow are covered in [docs/HOOKS.md](docs/HOOKS.md).

`--no-python` leaves Python out of `lint`, `format`, `format:write`, `fix`, `check` and `staged`.
`--python-only` runs only the Python tools in those same commands.

Python projects (a `ruff.toml`, `.ruff.toml`, `mypy.ini` or `.mypy.ini`, a `setup.cfg` with `[mypy`, or a `pyproject.toml` with `[tool.ruff` or `[tool.mypy`) are found by scanning the tree. ruff and mypy are not bundled, since they come from Python: they are used from `.venv/bin`, `PATH` or `uv`, and a missing one fails the command unless `"python": { "required": false }` is set, which skips it with a message. See [docs/LANGUAGES.md](docs/LANGUAGES.md).

## Your ESLint, Prettier and Biome config

An `eslint.config.*` or Prettier config in your project, or in a parent directory, is used as it is. Without one you get the bundled setup. It adds Next.js or React rules when `next` or `react` is in your `package.json`. Settings from a `biome.json` or `biome.jsonc` are [translated for the bundled tools](docs/BIOME.md).

To build on the bundled configs:

```js
// eslint.config.mjs
import { createConfig } from "@danolez/arch-lint/eslint";
export default await createConfig({ ignores: ["generated/**"], rules: {} });
```

```js
// prettier.config.mjs
export { default } from "@danolez/arch-lint/prettier";
```

To report architecture findings through ESLint, use the plugin:

```js
// eslint.config.mjs
import { createConfig } from "@danolez/arch-lint/eslint";
import archlint from "@danolez/arch-lint/eslint-plugin";

export default [
  ...(await createConfig()),
  { plugins: { archlint }, rules: { "archlint/architecture": "error" } },
];
```

## Configuration

- ESLint: a project `eslint.config.*` (this directory or a parent) is used as is. Otherwise the bundled config applies. It detects `next` in `package.json` and switches to `eslint-config-next`, and adds the React hooks rules when `react` is a dependency.
- Prettier: a project config (`.prettierrc*`, `prettier.config.*`, a `prettier` key; this directory or a parent) wins. Without one the bundled config applies (double quotes, semicolons, width 80, ES5 trailing commas, organize-imports).
- Biome: a project with a `biome.json` (or `biome.jsonc`) gets that file mapped onto the bundled configs, whether it uses them directly or wraps `createConfig` in its own config (`biome: false` opts out): formatter options become Prettier options, rule levels and overrides become ESLint rules and blocks, and ignore patterns reach both. Settings with no equivalent are printed once to stderr. See [docs/BIOME.md](docs/BIOME.md).
- Architecture rules: `arch-lint.config.json`. Built-in presets include `recommended`, `nestjs`, `nextjs`, `express`, `react`, `vue` and `angular`; each framework preset extends `recommended` with circular-dependency and unused-export checks. The opt-in `code-clone` rule finds exact repeated TypeScript and JavaScript statement runs, and `dead-symbols` finds unreferenced private values. Baselines match stable finding identities when rules provide them. `baselineMode: "worsening"` stores raw numeric metrics for findings that provide them. A new metric, a changed worsening direction, or a value moving in the configured worse direction becomes a new finding. Baseline updates write version 5 and record the selected mode. See [docs/CONFIG.md](docs/CONFIG.md) for the format, [docs/RULES.md](docs/RULES.md) for the full rule list and [docs/RULE-OPTIONS.md](docs/RULE-OPTIONS.md) for their options. [docs/CONVENTIONS.md](docs/CONVENTIONS.md) is the guide the rules enforce.
- MCP clients can run configured checks, inspect dependency and call graphs, analyze a file or change, and read rule descriptions. See the [integrations guide](https://danolez1.github.io/arch-lint/integrations/) for the available tools and finding fields.
- To extend the bundled lint configs from your own files:

```js
// eslint.config.mjs
import { createConfig } from "@danolez/arch-lint/eslint";
export default await createConfig({ ignores: ["generated/**"], rules: {} });
```

```js
// prettier.config.mjs
export { default } from "@danolez/arch-lint/prettier";
```

## Python and Dart

Each Python tool runs only where your project configures it:

- ruff, with a `ruff.toml`, a `.ruff.toml` or a `[tool.ruff]` table in `pyproject.toml`
- mypy, with a `[tool.mypy]` table in `pyproject.toml`, or a `[mypy` section in `mypy.ini`, `.mypy.ini` or `setup.cfg`

Install the tools you configure. A configured tool that can't be found fails the command, unless your config has `"python": { "required": false }`.

`--no-python` and `--python-only` work with `lint`, `format`, `format:write`, `fix`, `check` and `staged`. Dart files are checked by the architecture rules only, and [language support](docs/LANGUAGES.md) covers both languages.

## Git hooks and CI

```sh
npx arch-lint hooks install      # writes .githooks/ and points git at it
npx arch-lint init --ci          # writes .github/workflows/arch-lint.yml
```

Use `--husky` to write the hooks into `.husky/`. Your own build and test commands go in the `hooks` section of the config. See the [hooks guide](docs/HOOKS.md) for what each hook runs.

## Editors and coding agents

`arch-lint mcp` serves over standard input and output. From a connected client you can run the architecture rules, explore the dependency and call graphs, analyze a file or a change, and read rule descriptions. See the [integrations guide](https://danolez1.github.io/arch-lint/integrations/) for the list of tools.

## Codebase analysis

`arch-lint codeflow analyze` writes a report to `.codeflow/` with blast radii (what a change to a file can affect), churn hotspots, duplicate code and functions that may be unused. Check each of those functions before you delete it. For `verify` and `audit`, pass the `.codeflow/<name>.json` file from that report as `--envelope`. Save the output of `verify` with `--out <file>` and pass it to `audit` as `--verdicts`.

The analysis is built on [CodeFlow](https://github.com/braedonsaunders/codeflow) and reads more languages than the lint commands do.

## Installing with pnpm

pnpm 11 stops with `ERR_PNPM_IGNORED_BUILDS` when you haven't approved an install script, and the dependency `esbuild` has one. `check` runs without that script. To skip it, add this to `pnpm-workspace.yaml` and install again:

```yaml
allowBuilds:
  esbuild: false
```

### Installing with pnpm

pnpm 11 stops with `ERR_PNPM_IGNORED_BUILDS` (and exits 1 on every later `pnpm install`) when a dependency has an install script the project has not approved. `esbuild` has one, and `unrs-resolver` had one up to version 1.12.2 (1.13.0 has none). Neither script is needed, because the platform binaries come as separate packages, so tell pnpm to skip them in `pnpm-workspace.yaml`:

```yaml
allowBuilds:
  esbuild: false
  unrs-resolver: false
```

Checked with pnpm 11.6.0: `lint`, `format`, the architecture rules and `check` all work with both scripts off. `pnpm add --ignore-scripts` also avoids the error. Other pnpm versions are untested. npm and Bun only print a notice and exit 0.

## Platform support

On Ubuntu, the tests for version 0.1.1 pass with Node 22 and 24. With Node 20, one test of the ESLint plugin's file watching fails.

Treat Windows as unsupported. Its CI job is allowed to fail, and the git hooks need the `sh` that comes with Git for Windows.

Until 1.0, rule ids, option names and config keys are kept, and a renamed one keeps its old name as an alias.

## Status

Early. The architecture rules come from several separate projects and were merged into the one engine in `src/arch/`. The merged rules are tested against the original test suites, but a few behaviors were tightened on purpose (comment lines starting with `/*` or `*` are skipped, some patterns gained word boundaries), and options restore the older matching where it matters; see [docs/RULE-OPTIONS.md](docs/RULE-OPTIONS.md). Until 1.0, rule ids, option names and config keys are not removed; a rename keeps the old name as an alias.

Tested on macOS and Linux with Node 20, 22 and 24. On `windows-latest` (Node 22) typecheck, lint and format pass, and 842 of the 925 tests pass in the version 0.1.1 CI run; 62 of the 81 failures are in the git hooks and Python tests, whose generated scripts and test stand-ins assume `sh`, and the other 19 are in the command line, Biome, ESLint plugin, graph and CodeFlow tests. Treat Windows as unsupported for now, and expect the hooks to need Git for Windows' `sh`. Reports from Windows users are welcome.

Linted languages: JavaScript, TypeScript and the other formats Prettier supports through ESLint and Prettier, Python through ruff and mypy, and Dart through the architecture rules only. CodeFlow itself reads many more languages. See [docs/LANGUAGES.md](docs/LANGUAGES.md).

## Developing arch-lint

```sh
npm ci
npm test                  # CLI, rule and CodeFlow tests
npm run typecheck
npm run lint
npm run format
npm run docs:rules        # regenerates docs/RULES.md from the rule registry
npm run release:check     # the gate before publishing
```

| Path                                          | Contents                           |
| --------------------------------------------- | ---------------------------------- |
| `src/bin.mjs`, `src/cli.mjs`, `src/commands/` | The command line                   |
| `src/configs/`, `src/presets/`                | Bundled configs and rule presets   |
| `src/arch/`                                   | Rule engine, graphs and MCP server |
| `src/eslint/`                                 | ESLint plugin                      |
| `src/codeflow/`                               | Codebase analysis                  |
| `docs/`                                       | Reference guides and the docs site |
| `tests/`                                      | CLI, rule and CodeFlow tests       |

[How arch-lint works](docs/ARCHITECTURE.md) follows a run through the engine, and [writing rules](docs/WRITING-RULES.md) shows how to add one.

## Layout

```
src/                     everything that runs
  bin.mjs cli.mjs commands/ util.mjs   the CLI
  configs/ presets/            bundled ESLint and Prettier configs, rule presets
  arch/                        architecture rules, dependency graph, call graph and MCP server
  codeflow/                    headless CodeFlow: analyzer core, headless/ (analyze, report, hotspots, verify, audit)
docs/                    reference guides and the multi-page site in docs/index.html
tests/                   CLI, rule and CodeFlow tests
```

## Contributing

Issues and pull requests are welcome. See the [contributing guide](CONTRIBUTING.md), [code of conduct](CODE_OF_CONDUCT.md), [security policy](SECURITY.md) and [changelog](CHANGELOG.md).

## License

MIT, see [LICENSE](LICENSE). CodeFlow is MIT licensed, copyright 2026 Braedon Saunders, and its license is in [src/codeflow/LICENSE](src/codeflow/LICENSE).
