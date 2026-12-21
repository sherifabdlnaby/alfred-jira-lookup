# AGENTS.md

## Toolchain (mise)

This project uses [**mise**](https://mise.jdx.dev) to pin tools, expose tasks, and wire git hooks. `mise.toml` is the source of truth. Don't install tools by hand or add ad-hoc scripts; add a mise tool or task instead.

**Setup** (once, and per new worktree): `mise run setup`. The `enter` hook warns when the setup is stale: run it again, never work around it.

**Run via mise.** The git hooks run `mise run check` and the tests; run them by hand only outside the hooks. A few examples, not the full list:

```sh
mise run check          # all linters/formatters/validators (alias: lint); add --fix to auto-fix
mise run build          # zip src/ into the .alfredworkflow (--version vX.Y.Z stamps info.plist)
mise run test           # run the workflow scripts against a seeded cache (no Jira calls)
mise tasks              # discover every task
mise run <task> --help  # a task's flags
```

Prefer `mise run <task>` over calling the tool directly, so local, hooks, and CI stay in sync.

## Git hooks (hk)

`mise run setup` installs the hooks (through `mise install`). On Git 2.54+ they live in git config, not `.git/hooks/`, so an empty `.git/hooks/` does not mean no hooks.

Commits run [hk](https://hk.jdx.dev) commit gates on staged files, and a push runs the push gates and the tests; CI runs the gates as `mise run check`, so a green commit is not yet a green CI. Fix failures with `mise run check --fix`. For a shorter loop, target steps with `mise run check --step <name>` (or skip one with `--skip-step <name>`). Don't disable steps to push a commit through; `git commit --no-verify` skips hooks for a WIP commit.

## Releases

Merging to `main` with a bump label (`major` / `minor` / `patch`) tags, builds the `.alfredworkflow`, attests provenance, and publishes a GitHub Release. Use `skip-release` when the change should not cut a version. Category labels (`feature`, `bug`, `docs`, `ci`, …) only group the generated notes. Manual RC: Actions → Release → `prerelease: true`.

## Project notes

- The workflow source lives in `src/`: `index.js` (cached search), `search-live.js` (live Jira API), `update-data.js` (cache refresh), `utils/`, and `info.plist` (the real Alfred workflow definition — the root `info.plist` is an unrelated stub).
- JS deps install into `src/node_modules` (gitignored). `mise.toml` puts `src/node_modules/.bin` on `PATH` so `eslint`/`prettier`/`run-node` resolve. `mise run build` vendors those deps into the `.alfredworkflow` bundle.
- **ESLint** uses a flat config at `src/eslint.config.mjs` (`@eslint/js` recommended + node globals); formatting is owned by **Prettier** via the root `.prettierrc.json`. hk's `eslint` step points at `src/eslint.config.mjs` so plugins resolve from `src/node_modules`.
- `src/info.plist` carries a placeholder version (`1.0.0`); `mise run build --version vX.Y.Z` stamps the real version into a throwaway copy at build time, then restores the placeholder.
- `mise run clean` removes `build/` and `src/node_modules/`.

## Extending the setup

Changing tools, tasks, env, or hooks? Edit the config, don't bolt on scripts, then run `mise run check`. Where things live:

- **`mise.toml`**: the source of truth for `[tools]`, `[tasks]`, `[env]`/`[vars]`, `[settings]`, `[hooks]`, and `[doctor]` (prerequisites mise can't install; `mise run setup` runs `mise doctor project` before it writes the stamp).
- **`mise.lock`**: resolved versions plus checksums. Commit it; regenerate with `mise lock` after a `[tools]` change (the commit hook fails until you do). Run `mise fmt` after each edit of `mise.toml`.
- **`.config/mise/`**: project-local state, like the gitignored setup stamp that `setup` writes and the `enter` hook reads. `.config/mise/tasks/shared.toml` holds the tasks that are the same in every repo (`mise.toml` links to it): do not edit it. A new task goes in `mise.toml`; a task longer than a few lines is an executable file task in `.config/mise/tasks/` (like `build`).
- **`.config/hk.pkl`**: the pre-commit and `check` pipeline (linters and formatters, in Pkl). Add a lint step to the commit or push gates here; linter configs live beside it in `.config/` (plus `.github/zizmor.yml`). JS lint/format config is in `src/eslint.config.mjs` and `.prettierrc.json`.

For tool, task, and hook syntax, see the [mise](https://mise.jdx.dev) and [hk](https://hk.jdx.dev) docs.
