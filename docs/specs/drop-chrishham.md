# Brief: replace deleted `chrishham` account references with `xamichess`

Fast path. The GitHub account `chrishham` was deleted 2026-12-04 and can be re-registered by anyone.
`install-binary.sh` downloads release binaries from `chrishham/helm-values-checker`, so a squatter
could serve arbitrary binaries to `helm plugin install` users. The repo now lives at
`github.com/xamichess/helm-values-checker` (releases v0.1.0–v0.5.1 exist there).

Change: every `chrishham` reference in tracked files becomes `xamichess`: `go.mod` module path, all Go
imports, `.goreleaser.yml` ldflags, `install-binary.sh` GITHUB_REPO, README/docs/plugin.yaml, CI.

Acceptance criteria:
- `git grep -i chrishham` returns nothing (spec file excepted).
- `go build ./...`, `go vet ./...` and `go test ./...` pass.
- `install-binary.sh` resolves its download URL to `github.com/xamichess/helm-values-checker/releases/...` (demo: run it against the real v0.5.1 release in a temp HELM_PLUGIN_DIR, or show the resolved URL and that it returns HTTP 200/302).
- No new release/tag is cut (helm plugin install uses the default branch; existing xamichess releases serve the binaries).
