---
name: go
description: |
  Conventions and security/memory patterns for building lean Go web applications:
  single static binary with `embed.FS`, pure-Go SQLite (`modernc.org/sqlite`),
  in-process SSE and background tickers (no Redis or separate worker processes),
  explicit web security hardening (CSRF, signed cookies, rate limiting, sanitized
  Markdown, security headers), low-RAM tuning (`GOMEMLIMIT`, SQLite pragmas,
  bcrypt), and local CI with `govulncheck`, `gosec`, and `gh-signoff`. Use whenever
  scaffolding, modifying, auditing, or setting up CI for a Go web app.
---

# Go Web App Skill

Conventions for building low-memory, single-binary Go web applications that can run 5–10 isolated instances on a modest VPS (~15–30 MB RSS each).

## Architecture

### Single Static Binary, Zero Sidecars
- Compile with `CGO_ENABLED=0` and `-trimpath -ldflags="-s -w"`.
- Embed templates, static assets, and SQL migrations via `embed.FS` so deployments ship one file (`./bin/<app>`).
- Use pure-Go SQLite (`modernc.org/sqlite`) for single-server apps — no CGo toolchain required and almost all memory allocations stay visible to Go's `GOMEMLIMIT`.
- Replace Redis / Action Cable / Solid Queue with in-process primitives:
  - **Live updates:** in-memory SSE pub/sub broker (`text/event-stream` + 25s `: keepalive\n\n` pings + `X-Accel-Buffering: no`).
  - **Periodic jobs:** `time.Ticker` goroutine tied to the server's graceful shutdown `context.Context`.
- Keep the dependency tree tiny (prefer Go stdlib; aim for ~4–6 direct modules).

### Toolchain Management (`mise`)
Manage Go locally with `mise` and pin the exact patch version in `go.mod` (`go 1.26.12`):

```bash
mise use -g go@1.26
```

---

## Security Checklist (Explicit in Go)

Go does not enable Rails-style web protections automatically. Wire every item below in middleware/config and cover it with tests:

- **Secrets:** Require an app secret key (`>= 32` random bytes, e.g. `openssl rand -hex 32`) in production; fail closed at startup if missing or short. Never log secrets, cookies, passwords, or tokens.
- **Passwords:** Use `golang.org/x/crypto/bcrypt` at cost **12** (~4 KB RAM per login). Avoid Argon2id on low-RAM hosts (16–64 MB RAM per concurrent check can trigger OOM/GC thrashing under `GOMEMLIMIT=48MiB`).
- **Sessions:** Store session rows in SQLite and send an HMAC-SHA256–signed cookie (`HttpOnly`, `SameSite=Lax`, `Secure` when `ENV=production` or `TRUST_PROXY=true`). Verify signatures with `crypto/subtle.ConstantTimeCompare`.
- **API / MCP bearer tokens:** Generate with `crypto/rand` (`>= 240` bits entropy), store only the hex SHA-256 digest, show plaintext once on creation.
- **CSRF:** Use Go stdlib `http.CrossOriginProtection` on unsafe methods; exempt **only** requests authenticating via `Authorization: Bearer` (never cookies).
- **Rate limiting:** Apply per-IP `golang.org/x/time/rate` limits on login and password-reset endpoints (respect `X-Forwarded-For` only when `TRUST_PROXY=true`).
- **Host validation:** Check the `Host` header against `APP_HOST` in production (exempt `/up` health checks) to prevent host-header poisoning.
- **XSS & Markdown:** Render HTML with `html/template`; render Markdown via `goldmark` (raw HTML off) filtered through `bluemonday.UGCPolicy()`.
- **SQL injection:** 100% parameterized `?` queries. Never interpolate user input into SQL.
- **HTTP server limits:**
  - Set `ReadHeaderTimeout: 5 * time.Second` and `IdleTimeout: 60 * time.Second`.
  - Wrap request bodies with `http.MaxBytesReader` (e.g. `2 MiB` default; higher cap only on explicit upload endpoints).
  - Do **not** set a short global `WriteTimeout` if serving long-lived SSE `/events` streams — use `http.ResponseController` per-handler deadlines instead.
- **Response headers:** Set `Content-Security-Policy`, `X-Content-Type-Options: nosniff`, `X-Frame-Options: DENY`, `Referrer-Policy: strict-origin-when-cross-origin`, and `Strict-Transport-Security` (when `TRUST_PROXY=true` or TLS).
- **Panic recovery:** Wrap the root HTTP mux in `recover()` middleware so a single request panic logs the stack trace and returns `500` instead of crashing the entire process.

---

## Low-Memory & SQLite Tuning

### `GOMEMLIMIT`
- Set `GOMEMLIMIT=48MiB` in production (keep **>= 2x headroom** above normal live heap, typically ~15–20 MiB).
- Leave `GOGC` at its default (`100`). Lowering `GOGC` shrinks idle RAM slightly at the cost of much more frequent GC cycles.
- Never set `GOMEMLIMIT` below ~2x live heap or Go will GC-thrash under imports/bursts. Verify with `GODEBUG=gctrace=1` if CPU spikes.

### SQLite Pragmas & Connection Pool
Apply on open and set `db.SetMaxOpenConns(1)` for single-writer predictability (prevents `SQLITE_BUSY` storms and stops SQLite's per-connection cache from multiplying across idle connections):

```sql
PRAGMA journal_mode = WAL;
PRAGMA synchronous = NORMAL;
PRAGMA busy_timeout = 5000;
PRAGMA foreign_keys = ON;
PRAGMA cache_size = -2000;   -- ~2 MB page cache per connection
PRAGMA mmap_size = 0;        -- avoid large mmap page-cache spikes
PRAGMA temp_store = FILE;    -- keep temp tables out of RAM
```

### Streaming Large Payloads
Use `json.NewDecoder` for imports/exports instead of `os.ReadFile` + `json.Unmarshal` so large files never double-allocate in RAM.

---

## Error Handling & Monitoring

- Go errors (`if err != nil`) are explicit values — handle them cleanly; `500` responses only happen if your handler explicitly writes `500` or panics.
- Wrap handlers in `recover()` middleware to log panics with stack traces (and optionally forward them to Honeybadger/Sentry).
- If adding an error tracker (e.g. `honeybadger-io/honeybadger-go`), report both recovered panics (via middleware) and unexpected `5xx` errors (`honeybadger.Notify(err)`).

---

## Local CI with `gh-signoff`

Run the full test + security suite locally via `bin/ci` and gate `main` with [basecamp/gh-signoff](https://github.com/basecamp/gh-signoff).

### Setup

```bash
gh extension install basecamp/gh-signoff
gh signoff install

# Install Go security tools into $(go env GOPATH)/bin
go install golang.org/x/vuln/cmd/govulncheck@latest
go install github.com/securego/gosec/v2/cmd/gosec@latest
```

### `bin/ci`

```bash
#!/usr/bin/env bash
set -euo pipefail

# Resolve GOPATH/bin directly so mise shims from older Go versions don't shadow
# freshly installed govulncheck / gosec binaries.
GOPATH_BIN="$(go env GOPATH)/bin"
GOVULNCHECK="${GOPATH_BIN}/govulncheck"
GOSEC="${GOPATH_BIN}/gosec"

echo "==> gofmt"
unformatted="$(gofmt -s -l .)"
if [[ -n "$unformatted" ]]; then
  echo "Unformatted Go files:" >&2
  echo "$unformatted" >&2
  exit 1
fi

echo "==> go vet"
go vet ./...

echo "==> go test -race"
go test -race -count=1 ./...

echo "==> release build check"
TMP_BIN="$(mktemp)"
trap 'rm -f "$TMP_BIN"' EXIT
CGO_ENABLED=0 go build -trimpath -ldflags="-s -w" -o "$TMP_BIN" ./cmd/<app>

echo "==> govulncheck"
[[ -x "$GOVULNCHECK" ]] || { echo "Install: go install golang.org/x/vuln/cmd/govulncheck@latest" >&2; exit 1; }
"$GOVULNCHECK" ./...

echo "==> gosec"
[[ -x "$GOSEC" ]] || { echo "Install: go install github.com/securego/gosec/v2/cmd/gosec@latest" >&2; exit 1; }
"$GOSEC" -quiet ./...

echo "==> All local CI checks passed!"

if [[ -z "$(git status --porcelain)" ]] && git rev-parse --verify --quiet '@{push}' >/dev/null 2>&1; then
  if [[ "$(git rev-parse HEAD)" == "$(git rev-parse '@{push}')" ]]; then
    echo "==> Running gh signoff"
    gh signoff
  else
    echo "==> Skipping gh signoff (commit not pushed yet). Push, then run 'gh signoff'."
  fi
else
  echo "==> Skipping gh signoff (uncommitted changes or no upstream). Commit & push, then run 'gh signoff'."
fi
```

### Gotchas
- **`mise` shim shadowing after Go upgrades:** After upgrading Go (e.g. `1.25` → `1.26`), `mise` shims can still point `govulncheck`/`gosec` at the old Go version and fail with `is not provided by the active go@1.26`. Invoking `$(go env GOPATH)/bin/govulncheck` directly in `bin/ci` avoids this permanently.
- **`gh signoff` from a git worktree or dirty checkout:** If `@{push}` doesn't resolve or untracked local artifacts exist in another checkout, push `main` and run `gh signoff --commit <sha>` from a clean worktree.
- **Weekly CVE sweep:** Keep a lightweight GitHub Actions workflow on a weekly `cron` (`govulncheck`, `gosec`, plus `trivy` if shipping a `Dockerfile`) and `.github/dependabot.yml` for `gomod`, `docker`, and `github-actions` so new CVEs surface even when the repo is idle.
