# Agent Instructions (career-profiler)

- **Commit identity:** commit as `lemm <8107687+lemmstack@users.noreply.github.com>`. Never include personal real names or private email addresses in code, docs, or commit history.
- **Change delivery:** land all changes via pull requests on feature branches. Never push directly to `main` or merge your own PR — the repository owner reviews and merges.
- **Local verification:** run `node tests/selftest.mjs && node --test 'tests/unit/*.test.mjs'` before opening a PR.
- **Live evals:** live evals are manual and uncapped. When `live_eval.enabled: true` in `.lemmstack/ci.yml`, run **Actions -> Live Eval -> Run workflow** against the PR before merging so `live-eval-proof` passes.
