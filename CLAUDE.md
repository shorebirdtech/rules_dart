@AGENTS.md

Notes for this fork only (AGENTS.md is kept identical to upstream's).

## Fork

- This is a GitHub fork of aran/rules_dart: run `gh repo set-default shorebirdtech/rules_dart` once per clone, or `gh pr`/`gh issue` act on upstream.

## Landing a PR

No review bot runs here. Land with `--admin` (org admins only) once these hold at the head commit:

- a separate agent's adversarial review is posted as a PR comment, blockers fixed or answered;
- a maintainer has LGTM'd (`lgtm` comment, approval, or opened it). Agents never post `lgtm` or approve;
- `gh pr checks <N> --required` is green, nothing pending, no open review thread.

A PR lands with `--squash`; a sync from upstream lands with `--merge` (it must keep upstream's history):

```sh
gh pr merge <N> --admin --squash --match-head-commit <full sha>
```

## Debugging builds

- An empty `<name>.proj/src` (or any intermediate tree) in `bazel-out` after a cache hit is build-without-the-bytes, not a bug: build with `--remote_download_outputs=all` before rerunning an analyze, format or fix action by hand.
- A hung `DartModule` action: rerun its command (`bazel aquery 'mnemonic("DartModule", <target>)'`) from the execroot with `--runtime` swapped for a script that tees stdin, then replay the decoded WorkRequests into a bare `kernel_worker --persistent_worker`.
- A Starlark flag that tools built for exec read needs `scope = "universal"`: Bazel 10 resets default-scope flags in exec.
- Try a Bazel release candidate locally with `USE_BAZEL_VERSION=last_rc bazel build --lockfile_mode=off //...`.
