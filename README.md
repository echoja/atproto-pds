# atproto-pds

Self-hosted Bluesky / AT Protocol PDS running on macOS via Colima + Docker, exposed publicly through a Cloudflare Tunnel. No port forwarding, no static IP, no Linux VPS.

## Stack

- **PDS**: official `ghcr.io/bluesky-social/pds`
- **Container runtime**: Colima (Docker daemon)
- **TLS / public reachability**: Cloudflare Tunnel (named tunnel, local-config mode)
- **DNS**: Cloudflare zone, CNAMEs for `pds.<domain>` and `*.pds.<domain>` → tunnel

Federates with public Bluesky infra (`plc.directory`, `api.bsky.app`, `bsky.network`).

## Setup

1. Copy env template and fill in secrets:
   ```
   cp pds.env.example pds.env
   # generate the three secrets per comments inside pds.env.example
   ```
2. Set `PDS_HOSTNAME` to your public hostname.
3. Bring up the container:
   ```
   docker compose up -d
   ```
4. Set up a Cloudflare Tunnel pointing `PDS_HOSTNAME` (and its wildcard) at `http://localhost:3000`. See `TROUBLESHOOTING.md` for the macOS LaunchAgent recipe.

## Files

- `compose.yaml` — PDS container definition (port 3000, bind mount `./data:/pds`)
- `pds.env.example` — env template; copy to `pds.env` (gitignored) and fill in secrets
- `data/` — persistent PDS state (gitignored) — accounts, repos, sequencer
- `TROUBLESHOOTING.md` — Cloudflare / launchd / DNS gotchas

## Backup

The minimum to restore this PDS elsewhere:
- `data/` (entire directory)
- `pds.env` (especially `PDS_PLC_ROTATION_KEY_K256_PRIVATE_KEY_HEX` — losing it is unrecoverable)
