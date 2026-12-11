# Backporting upstream fixes

- Apply upstream's commit with its tests and testdata (`git show <sha> | git apply`), adjusted for our tree. Don't write your own test first.
- Use TDD only when the upstream patch doesn't apply and the fix must be re-implemented by hand. This overrides the global TDD rule.
- Don't add dependencies (e.g. `testy`) to port a test; match the package's test style.

# Project

Bugfix-only fork of golangci-lint (see README.md). No new features, linters, or config-breaking changes. Module: `github.com/flimzy/gopherlint`.

- Remotes: `origin` = flimzy/gopherlint, `upstream` = golangci/golangci-lint.
- Based on upstream v2.13.1, with fixes backported from later releases; triaged through v2.16.0. Keep the README "Based on" line and this line accurate.
- Our versions are `v1.GOMAJOR.PATCH` (v1.27.x = Go 1.27). Upstream tags are v2.x.y.
- Work on the `backport` branch; land via PRs to `main`.

# Triaging an upstream release

1. `git fetch upstream --tags` (ignore "would clobber" errors for v1.* tags; they collide with ours).
2. `git log --format='%h %s' v2.16.0..<tag>` (the last triaged release; update it, and the line above, after each triage), skipping `build(deps)`, `docs`, `chore`, `dev:`. Check CHANGELOG.md for what's already backported.
3. Per candidate: `git format-patch -1 --stdout <sha> | git apply --check -`. A failure usually means it depends on an upstream change we took differently (e.g. #6937 vs. #6762).
4. Linter bumps: compare upstream go.mod with ours and read the linter's release notes and source diff. Take bugfix bumps; skip feature bumps.
   - Rule: a backport must not add findings. Take fixes that only remove findings (false positives, panics). Skip anything that can add them (new checks, broader matching, fixes that stop masking real findings), even if it is a true positive.
   - Exception: security-related fixes (e.g. gosec) may add findings. Say so in the changelog.
   - Wording changes to diagnostics are fine.
   - Verify empirically: build baseline and candidate binaries, run both with a config enabling only that linter over this repo plus a few large modules from the module cache (copy to scratch; e.g. x/tools, x/net), and diff the output. Also run the candidate on this repo with its own `.golangci.yml`.
   - Check what the bump forces in go.mod (`go get` then `git diff go.mod`). Reject bumps that drag in x/tools or other linter bumps.
5. Report and stop; the user picks what to backport.

# Layout

- `pkg/goanalysis/`, `internal/cache/`, `pkg/commands/`: runner, cache, and CLI; most core backports land here.
- `vend/gosec/`: vendored gosec fork (`replace` in go.mod); backport gosec fixes by hand (see `git log -- vend/gosec`).
- `vend/sqlclosecheck/`: vendored fork with local fixes (nil-`Referrers()` guard, pgx).
- One commit per linter bump, e.g. "Bump paralleltest v1.0.15 → v1.0.16".
- Go version is pinned in `.github/workflows/pr-tests.yml` (`GO_VERSION`) and other workflows.

# Releasing

- Add a CHANGELOG.md section (`## v1.27.N (date)`, "Bug Fixes (backported)", linking the upstream PR).
- Pushing a CHANGELOG.md change to `main` runs `auto-tag.yml`, which tags the first `## v...` heading, whatever follows it (even `(unreleased)`). Merging a changelog edit under an already-tagged version releases nothing, so start a new `## v1.27.N` heading for each release and check `git tag` first.
- Note in the changelog when a change invalidates existing caches (see v1.27.1).

# Commands

- `make build`, `make test` (CGO_ENABLED=1), or `go test ./<pkg>/`.
- `gopherlint run ./<pkg>/`; `gopherlint fmt <file>`. Lint this repo with `gopherlint`, not `golangci-lint` (`make build` produces `./gopherlint`).
