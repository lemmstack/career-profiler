# Agent Instructions (career-profiler)

- **Commit identity:** commit as `lemm <8107687+lemmstack@users.noreply.github.com>`. Never include personal real names or private email addresses in code, docs, or commit history.
- **Change delivery:** land all changes via pull requests on feature branches. Never push directly to `main` or merge your own PR — the repository owner reviews and merges.
- **Local verification:** run `node tests/selftest.mjs` before opening a PR.
- **Live evals:** Manual only, disabled until intentionally enabled. Set up the `live-eval` GitHub environment with required reviewers, restrict workflow dispatch to the default branch, and use the environment-only secret `LIVE_EVAL_ANTHROPIC_API_KEY`. Set environment variables `LEMMSTACK_LIVE_EVAL_READY=true` and `CLAUDE_CODE_VERSION` to a reviewed exact CLI release. Dispatch against a reviewed 40-character SHA and, for a PR, its number. Reviewers approve that exact target before secrets are released. The current runner’s default cost ceiling is $100; no automatic paid calls.
