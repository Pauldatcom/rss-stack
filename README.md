# rss-stack

Personal reading hub: self-hosted [FreshRSS](https://freshrss.org/) on a Raspberry Pi, deployed with Docker Compose. Curated subscriptions live in `feeds/reading.opml`. Later: email newsletters via kill-the-newsletter, and migration to a NAS — the compose file uses named volumes and no host-specific paths so data moves easily.

## Prerequisites

- Raspberry Pi with Raspberry Pi OS Lite 64-bit flashed via Raspberry Pi Imager (enable SSH in the Imager settings).
- Docker Engine and the Compose plugin installed on the Pi.

## Bootstrap the Pi

Short manual steps, done once:

1. Flash Raspberry Pi OS Lite 64-bit with Raspberry Pi Imager, with SSH enabled and a hostname/user of your choice.
2. SSH in: `ssh <user>@<pi-host>`.
3. Install Docker Engine with the official convenience script, then confirm the Compose plugin:

   ```bash
   curl -fsSL https://get.docker.com | sh
   sudo usermod -aG docker $USER
   docker compose version
   ```

   Log out and back in for the group change to apply.

## Deploy

```bash
git clone git@github.com:Pauldatcom/rss-stack.git
cd rss-stack
cp .env.example .env
# edit .env: TZ, FRESHRSS_PORT
docker compose up -d
```

Open `http://<pi-host>:<port>` (default `8080`) and complete the FreshRSS first-run wizard to create the admin account and set the language.

## Subscribe the curated feeds

In FreshRSS, go to **Subscription management → Import/Export → OPML** and import `feeds/reading.opml`. Verify the feeds appear and refresh. The OPML is organized in folders:

- **Reading** — Human Coders News, Evil Martians, The Pragmatic Engineer, Simon Willison's Weblog
- **Tech** — Lobste.rs
- **Systems** — Julia Evans, null program, Dan Luu, LWN
- **Python** — Real Python
- **Security** — Google Project Zero, Trail of Bits
- **AI** — Hugging Face Blog, Latent Space
- **Web** — Overreacted
- **Hardware** — Jeff Geerling, Raspberry Pi News

## Remote and mobile access

Outside the home network, the recommended option is a VPN — Tailscale (simplest) or WireGuard. Alternative: a reverse proxy with HTTPS. The choice is settled at deploy time; this repo ships neither configuration.

## Backup and restore

The FreshRSS data lives in the named volume `freshrss_data` (SQLite database, user config, cached feeds). Back it up regularly:

```bash
mkdir -p backups
docker run --rm -v freshrss_data:/data -v "$PWD/backups":/backup alpine \
  tar czf /backup/freshrss-data-$(date +%F).tar.gz -C /data .
```

Restore (stops FreshRSS first, replaces the volume content):

```bash
docker compose stop freshrss
docker run --rm -v freshrss_data:/data -v "$PWD/backups":/backup alpine \
  sh -c 'rm -rf /data/* /data/.[!.]* ; tar xzf /backup/freshrss-data-YYYY-MM-DD.tar.gz -C /data'
docker compose start freshrss
```

Second safety net: export the subscriptions as OPML from **Subscription management → Import/Export** and keep the file alongside the volume archive. Spent archives can be deleted; keep `backups/` out of git.

## Upgrade

```bash
docker compose pull
docker compose up -d
```

## Out of scope / next

- Email newsletters via kill-the-newsletter — next story.
- NAS migration — later, separate project.

## License

MIT — see `LICENSE`.
