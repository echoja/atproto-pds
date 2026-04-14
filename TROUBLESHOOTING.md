# Troubleshooting

## Stack overview

- **PDS**: Docker container `pds` (image `ghcr.io/bluesky-social/pds:0.4`), bound to host `localhost:3000`. Compose file in this directory.
- **Cloudflare Tunnel**: user-level LaunchAgent at `~/Library/LaunchAgents/com.cloudflare.cloudflared.plist`. Reads `~/.cloudflared/config.yml` which maps `pds.echoja.com` and `*.pds.echoja.com` → `http://localhost:3000`. Tunnel UUID `2521553e-c23b-4708-9625-50a9fd65fb49`.
- **Colima**: brew-services LaunchAgent (`~/Library/LaunchAgents/homebrew.mxcl.colima.plist`). Provides the Docker daemon.
- **DNS**: `pds.echoja.com` and `*.pds.echoja.com` are CNAMEs to `<tunnel-uuid>.cfargotunnel.com` (managed in Cloudflare zone `echoja.com`).

Auto-login is enabled, so on boot all three LaunchAgents start without manual intervention.

## Quick health check

```
curl -sS https://pds.echoja.com/xrpc/_health
# expected: {"version":"0.4.x"}
```

If this fails, work down the list below.

## Common Cloudflare errors

### Error 1033 ("Argo Tunnel error" / "no tunnel registered")

The Cloudflare edge has no live cloudflared connector for this hostname. Cause is almost always **the local cloudflared process is not running** or **lost its connection to CF**.

Check:
```
launchctl list | grep cloudflare              # PID column non-zero?
pgrep -af cloudflared                          # process actually running?
tail ~/Library/Logs/cloudflared.err.log        # connection errors?
```

Fix:
```
launchctl kickstart -k gui/$(id -u)/com.cloudflare.cloudflared
```

### HTTP 503 from `pds.echoja.com` even though the tunnel is connected

The tunnel is up but has **no ingress mapping** for the hostname. This happens if cloudflared was installed with a **token** (remote-managed mode) — in that mode the local `config.yml` is ignored and ingress must be configured in the Cloudflare Zero Trust dashboard.

Check the LaunchAgent's `ProgramArguments`:
```
plutil -p ~/Library/LaunchAgents/com.cloudflare.cloudflared.plist
```

Bad (token mode):
```
ProgramArguments => [..., "tunnel", "run", "--token", "eyJh..."]
```

Good (local-config mode):
```
ProgramArguments => [..., "--config", ".../config.yml", "--no-autoupdate", "tunnel", "run"]
```

If it's in token mode, rewrite the plist (see `~/Library/LaunchAgents/com.cloudflare.cloudflared.plist` for the working version) and reload:
```
launchctl bootout gui/$(id -u) ~/Library/LaunchAgents/com.cloudflare.cloudflared.plist
launchctl bootstrap gui/$(id -u) ~/Library/LaunchAgents/com.cloudflare.cloudflared.plist
```

### `cloudflared tunnel route dns` fails with "An A, AAAA, or CNAME record with that host already exists"

Cloudflare imported a DNS record from the previous registrar (e.g. an apex A record). The `--overwrite-dns` (`-f`) flag works for **CNAME** conflicts but **not** when an A/AAAA record is at the apex. Either:

1. Delete the record manually in CF dashboard → DNS → Records, then retry.
2. Use a subdomain instead of the apex (e.g. `pds.echoja.com` instead of `echoja.com`).

Current setup uses option 2.

## Common cloudflared service install gotchas

`cloudflared service install` (no token) writes a plist with **no tunnel arguments** — the daemon runs but does nothing. Recent cloudflared versions only accept token-mode auto-installs. For local-config mode, write the plist by hand (this is what we did).

`~` does not expand inside plist `<string>` values — always use absolute paths like `/Users/echoja/.cloudflared/config.yml`.

## Restart commands

```
# Cloudflare Tunnel
launchctl kickstart -k gui/$(id -u)/com.cloudflare.cloudflared

# PDS container
cd ~/works/atproto-pds && docker compose restart pds

# Colima (kills Docker daemon — only do this if Docker itself is broken)
brew services restart colima
```

## Where everything lives

| File | Purpose |
|---|---|
| `~/works/atproto-pds/compose.yaml` | PDS container definition |
| `~/works/atproto-pds/pds.env` | PDS secrets + config (`PDS_HOSTNAME`, admin password, JWT secret, PLC rotation key) — **not in git** |
| `~/works/atproto-pds/data/` | PDS SQLite DB, blobstore, account records — **not in git** |
| `~/.cloudflared/config.yml` | Tunnel ingress mappings |
| `~/.cloudflared/<tunnel-uuid>.json` | Tunnel credentials (private key + tunnel ID) |
| `~/.cloudflared/cert.pem` | Origin certificate from `cloudflared tunnel login` (used for `cloudflared tunnel route dns` etc.) |
| `~/Library/LaunchAgents/com.cloudflare.cloudflared.plist` | LaunchAgent that runs the tunnel at login |
| `~/Library/Logs/cloudflared.{out,err}.log` | Tunnel logs |
