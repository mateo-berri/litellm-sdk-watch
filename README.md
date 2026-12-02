# Provider SDK watch

An agent that reads new releases of the OpenAI, Anthropic and Google GenAI Python SDKs, decides which ones need a LiteLLM change, makes the change with a test, and opens a PR in BerriAI/litellm with a video of the test failing on main and passing with the fix. It runs every day from this repo's `.github/workflows/sdk-watch.yml`, never from LiteLLM's own CI, and calls its models through a LiteLLM proxy

Each run checks out LiteLLM's `main`, puts this repo next to it in `.sdk-watch/`, and works on that checkout. It pushes its PR branches to the `mateo-berri/litellm` fork and opens the PRs from there into BerriAI/litellm. A manual run can point at another repository, branch and fork with the `repository`, `ref` and `fork` inputs

## How it works

The run is a LangGraph graph with four stages, and each stage only runs when the one before it found something

1. `fetch` reads each SDK's CHANGELOG.md and keeps the releases from the chosen day, or by default the releases of the last 7 days that no earlier scheduled run checked
2. `triage` drops chores, docs and other sections that never need a LiteLLM change, then asks the model which entries do (a new model, request param, response or usage field, endpoint, or behavior change)
3. `dedupe` skips a change when its branch exists or any PR, open or closed, was ever opened from that branch, so a bot PR a maintainer closed is never opened again. Otherwise it searches PR titles for the change's terms and the bot's own PRs for the release, keeps the open ones, the ones merged since the release and the bot's closed ones, and asks the model which of them, if any, makes this same change. A title that only shares a word with the change does not count
4. `implement` hands each remaining change to a deepagents agent that works in the checkout. It can read and edit files, read the SDK commit diff with `fetch_sdk_diff`, run test files with `run_tests`, and run the lint checks of the required `lint passed` CI check with `run_lint`, whose type check covers only the files the agent changed and reports only the errors they gained over the base commit. It may only write under `litellm/` (not `litellm/scripts/`), `tests/` and the cost map, and it returns `not_needed` instead of guessing a price or limit it cannot see. A change that still fails lint when the agent stops counts as failed and gets no PR. It takes at most `--max-implementations` changes per run, and a scheduled run hands the rest to the next one

The workflow then runs three more jobs

1. `watch` runs the graph and uploads a PR draft (patch, title, walkthrough, test files) for each change
2. `verify` runs with no secrets. It records the draft's tests on main and with the fix under asciinema, and turns the recording into a GIF with agg
3. `open-pr` never runs the patch. It applies it, refuses any path outside the allowed ones, pushes the branch to `fork` with github-actions[bot] as the commit author, opens the PR with the walkthrough and the GIF (deleting the branch again if GitHub refuses the PR, and keeping it when GitHub times out or errors, since the PR may exist), and posts a Slack message when `SDK_WATCH_SLACK_WEBHOOK_URL` is set

The agent writes code in the same job as the provider key, so that job starts the proxy from a pinned LiteLLM image in Docker and then removes the runner user's sudo and Docker access. Code the agent writes never runs as the runner user. Its tests and the lint checks run as a separate `sdkwatch-tests` user through sudo (`--test-user`), and lint works in that user's own clone of the change at its base commit, since the lint gates build and import the code they check. That user cannot read the runner's environment or `RUNNER_TEMP`, so it never sees the proxy key, the GitHub token or the Actions runtime token that writes caches and artifacts, and without the key it cannot use the proxy. The agent's own model calls go through the proxy, whose config caps Anthropic spend at $20 per run (a real run with one change cost $0.48), so a runaway loop fails with a 429 instead of spending more. The jobs that run the agent's code never save a cache, so that code cannot reach a later main build. The only cache they write is the scheduled run's history, which the runner user writes and which lists the releases it checked and the changes it left for the next run. A change the agent failed on, or that opened no PR, is tried again on each scheduled run while its release is inside the 7-day window, until its branch or PR exists or the agent says it is not needed

## Secrets

| Secret | Used by | Without it |
| --- | --- | --- |
| `SDK_WATCH_ANTHROPIC_API_KEY` | `watch` | The run fails |
| `SDK_WATCH_GITHUB_TOKEN` | `open-pr` | No PR is opened. Use a fine-grained token whose resource owner is BerriAI, with access to BerriAI/litellm only and read and write on Pull requests only, so it cannot push code there |
| `SDK_WATCH_PUSH_TOKEN` | `open-pr` | No PR is opened when `fork` differs from `repository`. Use a fine-grained token whose resource owner is the fork's owner, with access to the fork only and write on Contents and Workflows. Workflows is there because a branch cut from a newer LiteLLM main carries workflow changes the fork has not seen yet |
| `SDK_WATCH_SLACK_WEBHOOK_URL` | `open-pr` | No Slack ping |

## Run it locally

1. Make a throwaway LiteLLM checkout next to this repo: `git clone https://github.com/BerriAI/litellm.git ../litellm-throwaway && (cd ../litellm-throwaway && make bootstrap)`. The agent resets and cleans its checkout between changes and refuses one with uncommitted work, so never point it at the checkout you work in
2. In this repo: `uv sync --group dev --group demo`
3. In another terminal in the LiteLLM checkout, start a proxy: `LITELLM_MASTER_KEY=sk-local ANTHROPIC_API_KEY=<key> uv run litellm --config ../litellm-sdk-watch/proxy_config.yaml --port 4000`
4. Check one release: `LITELLM_PROXY_URL=http://127.0.0.1:4000 LITELLM_PROXY_KEY=sk-local GITHUB_TOKEN=$(gh auth token) uv run python -m sdk_watch watch --repo ../litellm-throwaway --out /tmp/sdk-watch --sdk anthropic --version 0.105.0`
5. Record a draft's tests: `uv run asciinema rec -c "uv run python -m sdk_watch demo --repo ../litellm-throwaway --change /tmp/sdk-watch/<branch> --python ../litellm-throwaway/.venv/bin/python --verdict /tmp/sdk-watch/<branch>/verdict.json" /tmp/sdk-watch/<branch>/demo.cast`

Use `--day YYYY-MM-DD` to check one day, and `--history <file>` to skip what an earlier run checked. Pass `--test-user <user>` to `watch` and `demo` to run the agent's tests and lint as a user you can sudo to without a password, as CI does. To replay an old release, check out a commit from before LiteLLM supported it in a separate worktree and pass `--skip-dedupe`. In CI, a manual run with `ref` set to such a commit and `skip_dedupe` checked does the same

## Limits

The PRs open as the owner of `SDK_WATCH_GITHUB_TOKEN`, and fine-grained tokens expire, so both token secrets need new tokens before their expiry dates. The GIF is committed in the PR branch and deleted in the next commit, so the PR body can show it while the merged tree never holds it. A new model whose price the agent cannot find in the SDK diff or the repo comes back as `not_needed`

## Friction found while building it

The agent first lived in LiteLLM's own CI. The team asked to keep agents out of LiteLLM CI, so it moved to this repo. From here the workflow's `GITHUB_TOKEN` can neither push to LiteLLM nor open a PR there, so it needs its own tokens. A fine-grained token covers one owner, so one token pushes to the fork and a second, BerriAI-owned token that can only open PRs opens them in BerriAI/litellm. The bot's branches stay out of BerriAI/litellm, so PR checks on them run the way they do for any fork PR, without the repo's secrets. A shallow checkout of LiteLLM pushes to the fork in seconds, since GitHub forks share objects with the repo they came from

The repo variable `LITELLM_API_BASE` still points at gateway.litellm-sandbox.ai, which no longer resolves, so `issue_classifier.yml` and `duplicate_issue_check.yml` fail before calling a model. The gateway that replaced it is on a private network a GitHub runner cannot reach, so this workflow starts its own proxy from the LiteLLM image instead

The repo has no `ANTHROPIC_API_KEY` secret. `e2e_record_replay.yml` already reads one and its record job gets an empty value, so this workflow reads its own `SDK_WATCH_ANTHROPIC_API_KEY`. Adding the shared name would turn that job on with this workflow's key

claude-opus-5-5 rejects forced tool use (`tool_choice` of `any` or `tool`). LangChain's default `with_structured_output` and deepagents' default `response_format` both force a tool call, so the agent asks for JSON schema output instead (`method="json_schema"` and `ProviderStrategy`). deepagents only picks that strategy on its own when it recognizes the model name, and a LiteLLM alias like `sdk-watch` is not one it knows

LiteLLM's type check gate runs basedpyright over the whole repo with 4 threads, which peaked near 17 GB in a local run, more than the 16 GB a GitHub-hosted runner has, so the runner lost the job partway through. `run_lint` type checks only the changed files instead, against a basedpyright baseline of the same files at the base commit, in about 15 seconds and 0.6 GB per pass, and the PR's own CI still runs the full gate

GitHub has no API for the image uploads a PR body normally uses, which is why the GIF goes through a commit

agg publishes no checksum file next to its release binaries, so the workflow pins a SHA-256 computed from the v1.9.0 download
