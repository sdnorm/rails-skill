---
name: hatchbox-go
description: |
  Deploy and operate a Go web application on Hatchbox — covering both Native
  Ubuntu clusters (`.hatchbox/build`) and Docker clusters (`Dockerfile`), SQLite
  persistence in `shared/`, dynamic `$PORT`, Caddy + SSE streaming, `GOMEMLIMIT`
  tuning, and `hatchbox` CLI workflows. Use whenever setting up a Go app on
  Hatchbox, writing `.hatchbox/build` for Go, troubleshooting `command not found`
  or `dl.google.com` 404 errors during a Hatchbox Go deploy, or running multiple
  low-RAM Go apps on one Hatchbox server.
---

# Hatchbox + Go

Deploy Go apps to Hatchbox with ~15–30 MB runtime RAM per instance. Works on both **Hatchbox Native clusters** (Capistrano-style releases + systemd) and **Hatchbox Docker clusters**.

For SQLite persistence rules and backups on single-server Hatchbox deployments, also see [hatchbox-sqlite](../hatchbox-sqlite/SKILL.md).

## 1. End-to-End Setup Checklist (First Deploy on Native Hatchbox)

Hatchbox Native servers do **not** come with Go preinstalled (they ship with `asdf` + Ruby by default). Follow this exact sequence to get a Go app live from scratch:

1. **Commit `.hatchbox/build` to your repo** (script below, `chmod +x .hatchbox/build`) and push `main`. This installs Go automatically on the server during deploy — no SSH or `sudo` needed.
2. **Create the app in Hatchbox:**
   - Select your cluster, GitHub repo, branch (`main`), and `production` environment.
   - Use a **lowercase app name** (e.g. `homebase`, not `Homebase`) — Hatchbox uses it for `/home/deploy/<app>` and the default subdomain.
   - Ignore the **"No Gemfile.lock at the root of main"** and **"Processes: none detected"** banners. That is expected for Go repos.
3. **Add the web process:** Under **App → Processes**, add a `server` (or `web`) process with command:
   ```bash
   ./bin/<app> serve
   ```
4. **Add Environment Variables:** Under **App → Environment**, set `ENV`, `<APP>_SECRET_KEY`, `DATABASE_PATH`, `APP_HOST`, `TRUST_PROXY=true`, and `GOMEMLIMIT=48MiB` (see Section 4). Leave `PORT` unset — Hatchbox injects it automatically.
5. **Add your domain & DNS:** Under **App → Domains**, add `<app>.example.com` and point its DNS `A` record to the server's IP (Hatchbox manages SSL via Caddy automatically).
6. **Deploy:** Click **Deploy** or run `hatchbox deploy`. The first deploy installs Go and compiles dependencies (~2–3 min if using `modernc.org/sqlite`); every deploy after that uses the shared cache and takes seconds.
7. **Seed & verify:** Run your one-time bootstrap (`hatchbox run -- ./bin/<app> seed`), confirm `https://<app>.example.com/up` returns `200 OK`, and check live RAM (`ps -o pid,rss,cmd -C <app>`).

### Checking Cluster Type (`native` vs `docker`)

Run `hatchbox info` on an existing app to see which cluster type you're targeting:

```bash
hatchbox info
```

- `ops (native)` → Use **Section 2 (`.hatchbox/build`)** below.
- `ops (docker)` → Use **Section 3 (`Dockerfile`)** below.

---

## 2. Getting Go Installed & Building on a Native Cluster

### Recommended: Automatic Go Install in `.hatchbox/build`

Hatchbox Native clusters automatically run `.hatchbox/build` from the repo root during deploy. Commit an executable `.hatchbox/build` script (`chmod +x .hatchbox/build`) that downloads and caches the exact Go version from `go.mod` under `$DIR/shared/go-<version>`:

```bash
#!/usr/bin/env bash
set -euo pipefail

RELEASE_DIR="${RELEASE_DIR:-$(pwd)}"
DIR="${DIR:-$(cd "$RELEASE_DIR/../.." && pwd)}"
SHARED_DIR="$DIR/shared"

cd "$RELEASE_DIR"

GO_VERSION="$(awk '/^go / {print $2; exit}' go.mod)"
if [[ -z "$GO_VERSION" ]]; then
  echo "Error: could not read Go version from go.mod" >&2
  exit 1
fi

case "$(uname -m)" in
  x86_64|amd64) GOARCH="amd64" ;;
  aarch64|arm64) GOARCH="arm64" ;;
  *)
    echo "Error: unsupported architecture $(uname -m)" >&2
    exit 1
    ;;
esac

GO_ROOT="$SHARED_DIR/go-${GO_VERSION}"
if [[ ! -x "$GO_ROOT/bin/go" ]]; then
  echo "==> Installing Go ${GO_VERSION} (linux-${GOARCH}) into ${GO_ROOT}"
  TARBALL="go${GO_VERSION}.linux-${GOARCH}.tar.gz"
  TMP_DIR="$(mktemp -d "${SHARED_DIR}/go-install.XXXXXX")"
  trap 'rm -rf "$TMP_DIR"' EXIT

  # Force IPv4 (-4): dl.google.com intermittently returns 404 over IPv6 on VPS hosts.
  curl -4 -fsSL "https://dl.google.com/go/${TARBALL}" -o "${TMP_DIR}/${TARBALL}"

  # Pin SHA-256 checksums for the Go version(s) in go.mod (update when bumping Go).
  EXPECTED_SHA=""
  case "${GO_VERSION}:${GOARCH}" in
    "1.26.12:amd64") EXPECTED_SHA="625e6b3f7170876645a980a9c5813c1bba8b3182ba2d06f002b8dcbb599b9f1f" ;;
    "1.26.12:arm64") EXPECTED_SHA="f9d17b1a3568a74cf5ff519f43de64dd6b90460fb0fc875324b3df8aba991428" ;;
  esac
  if [[ -n "$EXPECTED_SHA" ]]; then
    echo "${EXPECTED_SHA}  ${TMP_DIR}/${TARBALL}" | sha256sum -c -
  fi

  tar -C "$TMP_DIR" -xzf "${TMP_DIR}/${TARBALL}"
  rm -rf "$GO_ROOT"
  mv "${TMP_DIR}/go" "$GO_ROOT"
  rm -rf "$TMP_DIR"
  trap - EXIT
fi

export PATH="$GO_ROOT/bin:$PATH"
export GOCACHE="$SHARED_DIR/gocache"
export GOMODCACHE="$SHARED_DIR/gomodcache"
export GOTOOLCHAIN=local

mkdir -p "$SHARED_DIR/data"
chmod 700 "$SHARED_DIR/data"

echo "==> Building binary with $(go version)"
mkdir -p "$RELEASE_DIR/bin"
CGO_ENABLED=0 GOOS=linux GOARCH="$GOARCH" go build -trimpath -ldflags="-s -w" -o "$RELEASE_DIR/bin/<app>" ./cmd/<app>
ls -lh "$RELEASE_DIR/bin/<app>"
```

### Why each detail matters
- **No `sudo` needed:** Installs Go under `$DIR/shared/go-<version>` as `deploy` and atomically moves it into place.
- **`curl -4` to `dl.google.com/go/`:** On some Ubuntu VPSes (including DigitalOcean), `dl.google.com` returns `HTTP 404` over IPv6 while returning `200 OK` over IPv4. Always pass `-4`.
- **`GOCACHE` & `GOMODCACHE` in `$DIR/shared/`:** First deploy compiles everything (especially pure-Go `modernc.org/sqlite`, which takes ~2–3 min and ~350 MB RAM briefly). Every subsequent deploy reuses the cache and finishes in seconds.
- **Process command:** Set Hatchbox **Processes → `server`** (or `web`) to:
  ```bash
  ./bin/<app> serve
  ```
  Do **not** install a global symlink in `.asdf/shims` or `/usr/local/bin` — using `./bin/<app>` keeps `hatchbox rollback` atomic per release.
- **SQLite directory:** `.hatchbox/build` creates `$DIR/shared/data` with `chmod 700`. Point `DATABASE_PATH` to `/home/deploy/<app>/shared/data/<app>.sqlite3`.

### Alternative: Installing Go Globally via `asdf` on the Server

Hatchbox Native servers ship with `asdf` preinstalled and already put `/home/deploy/.asdf/shims` on every systemd unit's `PATH`. If you want `go` available interactively over SSH or shared across multiple apps on the same box:

```bash
hatchbox ssh
asdf plugin add golang
asdf install golang 1.26.12
asdf set -u golang 1.26.12   # or `asdf global golang 1.26.12` on older asdf
```

Even if you install Go via `asdf`, prefer the self-contained `.hatchbox/build` script above so each app pins its own `go.mod` version and deploys cleanly to a brand-new server with zero manual provisioning.

---

## 3. Docker Cluster Setup (Alternative)

If deploying to a Hatchbox **Docker Cluster**:
1. Ship a multi-stage `Dockerfile`: build static binary (`CGO_ENABLED=0`) in `golang:1.26-alpine`, copy into `alpine:3.21` running as non-root `USER 1000:1000` with `ca-certificates` and `tzdata`.
2. Mount a persistent volume at `/data` and set `DATABASE_PATH=/data/<app>.sqlite3`.
3. Set the web process command to `<app> serve`.
4. **Tiny VPS tip (512 MB–1 GB RAM):** Building `modernc.org/sqlite` on-server spikes compile RAM to ~350–500 MB. If packing multiple apps on a small server, either ensure 1–2 GB swap is enabled and deploy sequentially, or build once in GitHub Actions → GHCR and pull the prebuilt image.

---

## 4. Hatchbox Environment, Port & Caddy

### Required Environment Variables
Set under **App → Environment** (replace `<app>` and `<domain>`):

```dotenv
ENV=production
<APP>_SECRET_KEY=<output of: openssl rand -hex 32>
DATABASE_PATH=/home/deploy/<app>/shared/data/<app>.sqlite3
APP_HOST=<app>.example.com
TRUST_PROXY=true
GOMEMLIMIT=48MiB
```

- **Do NOT set `PORT`:** Hatchbox automatically injects `PORT` (e.g. `9010`) into `.hatchbox.env` and configures Caddy to proxy to it. Your Go binary should read `os.Getenv("PORT")` and bind `":" + port`.
- **Don't leave seed passwords in env vars:** Pass one-time bootstrap credentials inline with `hatchbox run` instead of saving plaintext passwords in `.hatchbox.env`.

### Health Check & SSE Behind Caddy
- Expose `GET /up` returning `200 OK` after verifying SQLite (`SELECT 1`). Exempt `/up` from `APP_HOST` Host-header checks so localhost probes from Caddy/systemd succeed.
- For SSE (`/events`), set `Content-Type: text/event-stream`, `Cache-Control: no-cache`, `X-Accel-Buffering: no`, and emit `: keepalive\n\n` every 25s so Caddy/Cloudflare stream events immediately without dropping idle connections.

---

## 5. Day-2 Operations (`hatchbox` CLI)

```bash
hatchbox info                                   # App, cluster type, processes, domain
hatchbox deploy                                 # Deploy main and stream status
hatchbox logs                                   # Tail systemd logs for app processes
hatchbox status                                 # Latest deploy + process placement
hatchbox rollback                               # Roll back to previous release

# One-off seed or import against the live environment
hatchbox run -- ./bin/<app> seed
hatchbox run -- env APP_EMAIL=... APP_PASSWORD=... ./bin/<app> seed

# Check live RAM (RSS in KB) and local health probe
hatchbox run -- bash -lc 'curl -fsSI http://127.0.0.1:$PORT/up; ps -o pid,rss,cmd -C <app>'
```

---

## 6. Troubleshooting

| Symptom | Cause | Fix |
|---------|-------|-----|
| `bash: line 1: <app>: command not found` | Native cluster ran without `.hatchbox/build` or process command missing `./bin/` | Add executable `.hatchbox/build` and set process command to `./bin/<app> serve`. |
| `curl: (22) 404` downloading Go tarball | `dl.google.com` returning 404 over server's IPv6 address | Use `curl -4 -fsSL https://dl.google.com/go/go${GO_VERSION}.linux-${GOARCH}.tar.gz`. |
| First deploy sits on `Building on <server>` for 2–3 min | Cold compile of `modernc.org/sqlite` (~360 MB RAM) | Wait for first build to finish; `GOCACHE` in `$DIR/shared/gocache` makes future deploys ~3–5s. |
| App boots then fails health check / `400` on `/up` | `APP_HOST` check rejecting `127.0.0.1:$PORT` probe or hardcoded port | Bind `":" + os.Getenv("PORT")` and exempt `/up` from `Host` header validation. |
| Data resets after deploy | `DATABASE_PATH` points inside release dir (`storage/...`) | Set `DATABASE_PATH=/home/deploy/<app>/shared/data/<app>.sqlite3`. |
| SSE updates stall behind Caddy/Cloudflare | Proxy buffering or missing keepalives | Add `X-Accel-Buffering: no`, `Cache-Control: no-cache`, and 25s `: keepalive\n\n` pings. |
