# arch-lint

Lint, format and check the architecture of a JavaScript or TypeScript project from one npm package, with a single `check` command that fails your CI build on problems. In a Python project, `check` also runs whichever of ruff and mypy the project configures, and a separate command writes a report on the whole codebase.

Guides are on the [arch-lint docs site](https://danolez1.github.io/arch-lint/).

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

| Command                       | What it does                                                     |
| ----------------------------- | ---------------------------------------------------------------- |
| `arch-lint lint [paths]`      | ESLint, plus `ruff check` and mypy where each is configured      |
| `arch-lint format [paths]`    | Prettier `--check`, plus `ruff format --check` with ruff set up  |
| `arch-lint format:write`      | Prettier `--write`, plus `ruff format` with ruff set up          |
| `arch-lint fix`               | `lint --fix`, then `format:write`                                |
| `arch-lint check`             | `lint`, `format` and `arch` in turn (`--skip-arch`, `--graph`)   |
| `arch-lint arch`              | The architecture rules                                           |
| `arch-lint staged`            | Lint and format checks on staged files, then the rules           |
| `arch-lint commit-msg <file>` | A conventional commit message check                              |
| `arch-lint hooks install`     | Git hooks for pre-commit, pre-push and commit-msg                |
| `arch-lint hooks status`      | Exit code 1 when a hook is missing, changed or inactive          |
| `arch-lint init`              | The scripts and starter config (`--force`, `--ci`, `--hooks`)    |
| `arch-lint codeflow analyze`  | The codebase analysis                                            |
| `arch-lint codeflow verify`   | A re-check of dead code and structure findings against the files |
| `arch-lint codeflow audit`    | A written audit from an analysis and its verdicts                |
| `arch-lint mcp`               | A server for Model Context Protocol (MCP) clients                |

Add `--cwd <dir>` to run a command against another project. Extra flags on `lint` pass to ESLint, for example `--max-warnings 0`.

`arch-lint arch` also takes:

- `--rule a,b` to run selected rules, and `--list` to print every rule
- `--all` to show baselined findings
- `--graph` for the dependency graph checks, and `--watch` to re-run on changes
- `--format text|json|sarif|github|gitlab|metrics|mermaid`
- `--config <file>` to read another config
- `--journal` for the database migration check before a push (add `--base-absent` when the remote has no release branch yet)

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
import archlint from "@danolez/arch-lint/eslint-plugin";

export default [
  { plugins: { archlint }, rules: { "archlint/architecture": "error" } },
];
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

`arch-lint codeflow analyze` writes a report to `.codeflow/` with blast radii (what a change to a file can affect), churn hotspots, duplicate code and functions that may be unused. Check each of those functions before you delete it. This analysis is built on [CodeFlow](https://github.com/braedonsaunders/codeflow) and reads more languages than the lint commands do.

## Installing with pnpm

pnpm 11 stops with `ERR_PNPM_IGNORED_BUILDS` when you haven't approved an install script, and the dependency `esbuild` has one. `check` runs without that script. To skip it, add this to `pnpm-workspace.yaml` and install again:

```yaml
allowBuilds:
  esbuild: false
```

## Platform support

On Ubuntu, the tests for version 0.1.1 pass with Node 22 and 24. With Node 20, one test of the ESLint plugin's file watching fails.

Treat Windows as unsupported. Its CI job is allowed to fail, and the git hooks need the `sh` that comes with Git for Windows.

Until 1.0, rule ids, option names and config keys are kept, and a renamed one keeps its old name as an alias.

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

## Contributing

Issues and pull requests are welcome. See the [contributing guide](CONTRIBUTING.md), [code of conduct](CODE_OF_CONDUCT.md), [security policy](SECURITY.md) and [changelog](CHANGELOG.md).

## License

MIT, see [LICENSE](LICENSE). CodeFlow is MIT licensed, copyright 2026 Braedon Saunders, and its license is in [src/codeflow/LICENSE](src/codeflow/LICENSE).
