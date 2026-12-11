# Changelog

## v1.27.4 (2026-12-11)

### Bug Fixes (backported)

- **cache**: Hash `CompiledGoFiles` and `IgnoredFiles` separately ([golangci-lint#6919](https://github.com/golangci/golangci-lint/pull/6919)). Both lists were hashed identically, so a file moving between them (for example when a build constraint changes) did not change the package hash and stale cached results could be reused. This release invalidates existing cache entries once.
- **cache**: Include `GOOS`, `GOARCH` and `CGO_ENABLED` in the cache salt ([golangci-lint#6918](https://github.com/golangci/golangci-lint/pull/6918)). Previously, running with a different target platform or cgo setting could reuse cached results from another configuration. This release invalidates existing cache entries once.
- **cache**: Stop copying the facts of dependencies into each analysis action ([golangci-lint#6937](https://github.com/golangci/golangci-lint/pull/6937)). Facts are now read from the dependency's action when needed. In a comparison with every linter enabled over this repository, `golang.org/x/tools` and `golang.org/x/net`, findings were identical, with cold and warm caches.
- **nolintlint**: Remove the empty line left behind when `--fix` deletes an unused `//nolint` directive ([golangci-lint#6877](https://github.com/golangci/golangci-lint/pull/6877)). When the directive starts at column 1, the whole line is now removed. Indented directives, such as those inside functions, still leave an empty line (upstream marks these cases as known bugs).
- **teamcity**: Fix malformed TeamCity output in two cases ([golangci-lint#6876](https://github.com/golangci/golangci-lint/pull/6876), [golangci-lint#6900](https://github.com/golangci/golangci-lint/pull/6900)). The `file` attribute is now escaped like the message, so paths containing TeamCity special characters are reported correctly. Truncating a long value no longer cuts in the middle of an escape sequence, which left a dangling `|`.
- **bodyclose**: Fix two false positives ([timakin/bodyclose@8bb60b19bea4](https://github.com/timakin/bodyclose/commit/8bb60b19bea4)). `http.Client.Head` responses no longer need their body closed, and passing a body to `gzip.NewReader` now counts as handling it. Packages that previously reported these now lint cleanly; no new findings are expected.
- **recvcheck**: Exclude `UnmarshalJSONFrom` from the mixed-receiver check ([v0.3.2](https://github.com/raeperd/recvcheck/releases/tag/v0.3.2)). Like the other `Unmarshal*` methods it must use a pointer receiver, so reporting it was a false positive. The `disable-builtin` documentation in the reference configs now lists the methods recvcheck actually excludes ([golangci-lint#6907](https://github.com/golangci/golangci-lint/pull/6907)).
- **usetesting**: Fix a nil dereference when analyzing a function without a body ([v0.5.1](https://github.com/ldez/usetesting/releases/tag/v0.5.1)).
- **x/tools**: Bump `golang.org/x/tools` v0.51.0 → v0.53.0 (required by recvcheck and usetesting, above), along with `golang.org/x/mod`, `golang.org/x/sync` and `golang.org/x/sys`. This updates the analyzers from `golang.org/x/tools` (`govet`, `modernize`). In a comparison with every linter enabled over this repository, `golang.org/x/tools` and `golang.org/x/net`, no new findings were reported. `modernize` reports fewer: it no longer suggests the `max` rewrite when the variable is not used after the `if` statement, and it dropped nine `slicesbackward` reports in `golang.org/x/net`; `--fix` output changes accordingly.
- **gosec**: Backport nine fixes from v2.27.0 to v2.30.0 into the vendored copy, each taken from upstream (eight verbatim, and the G702 fix applied by hand). In a comparison with gosec enabled over this repository, `golang.org/x/tools` and `golang.org/x/net`, no new findings were reported; one G703 finding and one G702 finding disappeared.
  - G407: stop an unbounded walk when a named result is stored back into its own allocation, which never terminated ([securego/gosec#1761](https://github.com/securego/gosec/pull/1761)).
  - G115: fix false positives for `min`/`max` combinations such as `uint8(max(0, min(MaxUint8, x)))` ([securego/gosec#1697](https://github.com/securego/gosec/pull/1697)).
  - G202: a `strings.Builder` built from constants is no longer reported ([securego/gosec#1707](https://github.com/securego/gosec/pull/1707)).
  - G204 and G202: constants reached through a package selector, a conversion or parentheses are treated as resolved, so calls using them are no longer reported ([securego/gosec#1792](https://github.com/securego/gosec/pull/1792)).
  - G203: named constants and concatenations of constants passed to template types are treated like literals ([securego/gosec#1770](https://github.com/securego/gosec/pull/1770)).
  - G112: a `ReadHeaderTimeout` or `ReadTimeout` assigned to the server variable after the `http.Server` literal is honored ([securego/gosec#1781](https://github.com/securego/gosec/pull/1781)).
  - G112: the same applies when the server is held in a struct field, as in `a.srv.ReadHeaderTimeout = 5 * time.Second` ([securego/gosec#1798](https://github.com/securego/gosec/pull/1798)). This was taken together with the G112 security fix below, which it builds on.
  - G702: a context derived from a tainted source, such as `r.Context()`, no longer makes `exec.CommandContext` calls with a constant command and arguments be reported; only the command name and arguments are checked ([securego/gosec#1730](https://github.com/securego/gosec/pull/1730)).
  - `#nosec` suppression: each directive keeps its own range instead of being merged into an enclosing one, so suppression no longer depends on the order directives are encountered ([securego/gosec#1741](https://github.com/securego/gosec/pull/1741)). This was taken together with [securego/gosec#1673](https://github.com/securego/gosec/pull/1673) (parsing error positions for paths containing a colon), which it builds on and which gopherlint does not otherwise use.
- **gosec (security)**: Backport six fixes from v2.27.0 to v2.30.0 that make rules report real issues they previously missed. Unlike the other backports, these can add findings; they are taken under the security exception to the no-new-findings rule. Each fix was verified to add no findings in a comparison with gosec enabled over this repository, `golang.org/x/tools` and `golang.org/x/net`, apart from one new G102 finding in `golang.org/x/net` (an example that binds to `[::]`). Four were taken verbatim from upstream; the G402 and G403 fixes were applied by hand, with the same production code.
  - G102: `net.Listen("tcp", "[::]:8080")` is reported as binding to all interfaces, like `0.0.0.0` and `:8080` ([securego/gosec#1760](https://github.com/securego/gosec/pull/1760)).
  - G112: a `ReadHeaderTimeout` or `ReadTimeout` explicitly set to zero or a negative duration is reported, since `net/http` treats it as no timeout ([securego/gosec#1797](https://github.com/securego/gosec/pull/1797)).
  - G402: `InsecureSkipVerify`, `MinVersion` and `MaxVersion` assigned through a `*tls.Config`, such as `cfg := &tls.Config{}; cfg.InsecureSkipVerify = true`, are reported. A `MinVersion` or `MaxVersion` assignment also no longer leaks into the next `tls.Config` literal and gets reported there instead ([securego/gosec#1769](https://github.com/securego/gosec/pull/1769)).
  - G403: constant RSA key sizes, such as named constants and `1<<10`, are checked ([securego/gosec#1751](https://github.com/securego/gosec/pull/1751)).
  - G407: a zeroed, partly filled or overwritten buffer passed to `AEAD.Seal` is no longer treated as already filled by `Seal` itself ([securego/gosec#1762](https://github.com/securego/gosec/pull/1762)).
  - G407: an array IV or nonce, such as `var iv [16]byte`, is checked like one from `make([]byte, 16)` ([securego/gosec#1763](https://github.com/securego/gosec/pull/1763)).

## v1.27.3 (2026-11-17)

### Bug Fixes

- **version**: `gopherlint --version` now reports `gopherlint` instead of `golangci-lint`.

## v1.27.2 (2026-10-23)

### Bug Fixes (backported)

- **env**: Fix `GOCACHE`/`GOROOT` discovery being silently discarded ([golangci-lint#6857](https://github.com/golangci/golangci-lint/pull/6857)). `Env.Discover` used a value receiver, so the discovered values were never stored and lookups fell back to empty when the process environment did not set them.
- **cache**: Fix cached facts referencing discarded types ([golangci-lint#6810](https://github.com/golangci/golangci-lint/pull/6810)). When a package was reloaded from source after its facts had been loaded from cache, the facts still pointed at the replaced `types.Package`. They are now reloaded against the new types, falling back to analysis from source if that fails.
- **fix**: Ignore suggested-fix text edits that fall outside the analyzed file ([golangci-lint#6816](https://github.com/golangci/golangci-lint/pull/6816)). Edits for other files (for example from `modernize` when changes are split across files) are skipped instead of being applied to the wrong file ([golangci-lint#6671](https://github.com/golangci/golangci-lint/issues/6671)).
- **custom**: Include plugin module versions in the custom binary's version string ([golangci-lint#6827](https://github.com/golangci/golangci-lint/pull/6827)). Previously, changing only the version of a module-based plugin did not change the built binary's version.
- **paralleltest**: No longer requires `t.Parallel()` in tests that call `t.Chdir()` ([v1.0.16](https://github.com/kunwardeep/paralleltest/releases/tag/v1.0.16)). Such tests cannot run in parallel, so reporting them was a false positive. This also updates `golang.org/x/text` v0.40.0 → v0.41.0 (indirect), which fixes a panic parsing crafted input in `secure/precis` ([GO-2026-6629](https://pkg.go.dev/vuln/GO-2026-6629)); gopherlint does not call that code.
- **staticcheck**: Fix nilness and IR construction bugs ([v0.8.2](https://github.com/dominikh/go-tools/releases/tag/v0.8.2)). Includes more accurate nil tracking (constants of unconstrained type parameters are not always nil, global provenance is propagated across branches), correct evaluation order for single-case receives, `goto` vs. `continue` in range-over-func loops, receiver instantiation of nested functions in generic code, and selectors on instantiated generic types. Findings from SA4023 and other nilness-based checks may change.
- **x/tools**: Fix typecheck failures on Go 1.27.2 and newer by bumping `golang.org/x/tools` v0.49.0 → v0.51.0 (v0.50.0 added support for the new format; v0.51.0 is required by staticcheck v0.8.2, below). Go 1.27.2 began emitting version 5 of the unified export-data format, which v0.49.0 cannot read, so every package failed with `export data version 5 is greater than maximum supported version 4`. The bump also updates analyzers from `golang.org/x/tools` (`govet`, `modernize`), so some reports and `--fix` output may differ; for example `modernize`'s `testingcontext` fix now preserves trailing comments and no longer rewrites `context.WithCancel(context.TODO())`.

## v1.27.1 (2026-08-31)

### Bug Fixes (backported)

- **cache**: Reuse cached results across module locations ([golangci-lint#6762](https://github.com/golangci/golangci-lint/pull/6762)). Cache keys and cached issue positions embedded absolute paths, so a module checked out at a different path — CI runners, containers, renamed worktrees — never hit the cache. Paths are now stored relative to the module directory. This release invalidates existing cache entries once.
- **staticcheck**: Fix two SA4023 false positives introduced in v1.27.0 ([v0.8.1](https://github.com/dominikh/go-tools/releases/tag/v0.8.1)). Unconstrained generics are no longer treated as never-nil ([#1736](https://github.com/dominikh/go-tools/issues/1736)), and comparisons not involving typed nils are no longer flagged ([#1737](https://github.com/dominikh/go-tools/issues/1737)) — `errors.New("") == nil` and similar defensive checks.
- **unparam**: Fix panic on type parameters used by closures ([mvdan/unparam#2fa3d84](https://github.com/mvdan/unparam/commit/2fa3d841b0c8)). Packages that previously crashed now lint normally, so new findings may appear in generic code. Parameters of zero-sized generic types with phantom type parameters are no longer reported, matching `unparam`'s zero-size skip rule.

## v1.27.0 (2026-08-20)

Rebased onto `golangci-lint` v2.13.1, targeting Go 1.27. This pulls forward everything from
v2.11.0 through v2.13.1, including go1.27 support, new linters (`clickhouselint`, `exhaustruct_v5`,
`gomodguard_v2`), and the switch to an embedded JSON schema for `config verify`.

### Notes

- **config verify**: Upstream now embeds the JSON schema in the binary instead of fetching it by
  URL, which made gopherlint's custom schema-URL patch (from v1.26.0) obsolete; it has been dropped.
- **sqlclosecheck**: The vendored fork was rebased onto upstream v0.6.0 (new `NewDeferOnlyAnalyzer`
  API) with gopherlint's two local fixes reapplied: the nil-`Referrers()` guard and the pgx
  interface-method-dispatch fix for `Close()` detection.

## v1.26.3 (2026-05-04)

### Bug Fixes (backported)

- **gopherlint custom**: Filter env vars when cloning the repository in custom build ([golangci-lint#6515](https://github.com/golangci/golangci-lint/pull/6515))
- **godot**: Correct auto-fix replacement offset for inline comments ([v1.5.5](https://github.com/tetafro/godot/releases/tag/v1.5.5))
- **godot**: Prevent panic when slicing source lines on files with `//line` directives ([v1.5.6](https://github.com/tetafro/godot/releases/tag/v1.5.6))
- **sqlclosecheck**: Recognize `Close()` called via interface method dispatch on pgx target types ([golangci/sqlclosecheck#1b5fadb](https://github.com/golangci/sqlclosecheck/commit/1b5fadbb85650600cf4e972692888780f5344148))
- **gosec**: Fix G115 false positives for guarded int64-to-byte conversions ([securego/gosec#1578](https://github.com/securego/gosec/pull/1578))
- **gosec**: Per-package rule instantiation eliminates concurrent map crash in G304 ([securego/gosec#1589](https://github.com/securego/gosec/pull/1589))
- **gosec**: Skip SSA analysis on ill-typed packages to prevent panic ([securego/gosec#1607](https://github.com/securego/gosec/pull/1607))

## v1.26.2 (2026-03-23)

### Bug Fixes (backported)

- **fatih/color**: Fix nil os.Stdout panic on Windows services, fix escape code byte counts in Fprint/Fprintf ([v1.19.0](https://github.com/fatih/color/releases/tag/v1.19.0))
- **sqlclosecheck**: Fix nil pointer panic when Referrers() returns nil ([golangci-lint#6439](https://github.com/golangci/golangci-lint/issues/6439))

## v1.26.1 (2026-03-12)

### Bug Fixes (backported)

- **gosec**: Fix panic on float constants in overflow analyzer ([securego/gosec#1505](https://github.com/securego/gosec/pull/1505))
- **gosec**: Fix panic when scanning multi-module repos from root ([securego/gosec#1504](https://github.com/securego/gosec/pull/1504))
- **gosec**: Fix G407 incorrect detection of fixed IV ([securego/gosec#1509](https://github.com/securego/gosec/pull/1509))
- **gosec**: Fix G115 false positives and false negatives ([securego/gosec#1518](https://github.com/securego/gosec/pull/1518))
- **gosec**: Fix G602 false positive for array element access ([securego/gosec#1499](https://github.com/securego/gosec/pull/1499))
- **gosec**: Fix G704 false positive on const URLs ([securego/gosec#1551](https://github.com/securego/gosec/pull/1551))
- **gosec**: Fix Sonar report schema compliance ([securego/gosec#1507](https://github.com/securego/gosec/pull/1507))
- **gosec**: Fix SARIF output invalid null relationships ([securego/gosec#1569](https://github.com/securego/gosec/pull/1569))
- **unqueryvet**: Fix false positives on constants, prepared statements, and broad name patterns ([v1.5.4](https://github.com/MirrexOne/unqueryvet/releases/tag/v1.5.4))

## v1.26.0 (2026-02-19)

Initial release. Based on `golangci-lint` v2.10.1, targeting Go 1.26.
