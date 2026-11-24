# Getting Started

## Pick an install

| Install | Good for | Details |
|---------|----------|---------|
| Windows or macOS app | A normal PC, no Docker or Python | [Desktop Apps](Desktop-Apps) |
| Docker | A server, NAS or Raspberry Pi | below |
| From source | Development, or no Docker | below |

You need a Twitch account. Drops are only earned for games whose account you have linked (see below).

### Docker

```yaml
# docker-compose.yml
services:
  twitch-drops-miner:
    image: gitsimpliaj/twitch-drops-miner:latest
    container_name: twitch-drops-miner
    init: true
    stop_grace_period: 30s
    shm_size: 256m
    ports:
      - "8080:8080"
    volumes:
      - ./data:/app/data
    environment:
      - TZ=Europe/Vienna
      - WEB_PASSWORD=yourpassword   # optional, recommended when reachable from outside
    restart: always
```

```bash
docker compose up -d
```

The image is also on GHCR: `ghcr.io/simpliaj/twitchdropsminer:latest`. The port comes from `TDM_PORT`, then `PORT`, then 8080; if you change it, change both sides of `ports:`. Update with `docker compose pull && docker compose up -d`.

### From source

Python 3.12+:

```bash
git clone https://github.com/SimpliAj/twitchdropsminer.git
cd twitchdropsminer
pip install -e .
playwright install chromium
python main.py
```

On a headless Linux server also install `xvfb` and `procps`. Use `TDM_PORT=8081 python main.py` for another port. PM2 works too: `pm2 start "python main.py" --name twitchdrops`.

---

## First login

Open the dashboard at `http://localhost:8080` (or your server's address).

- **TDM runs on your PC:** a normal browser window opens on the Twitch login page by itself. Log in there, including 2FA.
- **TDM runs on a server, NAS or in Docker:** the **Login** panel on the Main page shows a ready-made command with your dashboard's address. Run it on your own PC (needs Python 3 and Chrome or Edge):

  ```bash
  python -c "import urllib.request as u;exec(u.urlopen('https://your-tdm.example/login-helper.py').read())" https://your-tdm.example
  ```

  A browser window opens, you log in, and the session is sent to TDM. If the dashboard has a password, the command asks for it. On Windows use `py`, on macOS/Linux `python3` if `python` is not found.

The Login panel then shows your Twitch name. The session is saved, so you only log in again when Twitch ends it.

Twitch rejects remote-controlled browsers, so the login always happens in an ordinary browser window. The old device-code login no longer exists.

---

## Link your game accounts

1. Open [twitch.tv/drops/campaigns](https://www.twitch.tv/drops/campaigns).
2. Pick a campaign and click **Connect**, then follow the game's linking steps.
3. Back in the dashboard the campaign shows up under **Inventory**.

---

## Choose games

Go to **Settings → Games**. Move games from **Available Games** to **Selected Games** and drag them into order: the miner mines the first game that has an earnable drop. See [Drop Mining](Drop-Mining) for the details.

---

## The dashboard

The navigation is in the sidebar (on phones and tablets: the menu button in the top bar).

| Page | What you see |
|------|--------------|
| **Main** | Status, controls, current drop, channels, wanted queue, drops waiting to be claimed by hand |
| **Inventory** | All campaigns with filters |
| **Settings** | Tabs: Games, Mining, Points & Bets, Notifications, Accounts, System |
| **Analytics** | Claimed drops, channel points, predictions history |
| **Help** | Short in-app help |

Do not watch Twitch on the same account while the miner runs; it can disturb drop progress.

## Updating

When a new version is out, the dashboard shows an update window once per version (later via the footer link). What the button does depends on how you installed:

- **Windows/macOS app**: installs the update and restarts. See [Desktop Apps](Desktop-Apps).
- **git clone**: runs `git pull` (fast-forward only), reinstalls dependencies if `pyproject.toml` changed, and restarts. If the pull fails (local changes), nothing is changed.
- **Zip download (no git)**: opens the latest release; replace the program files and keep your `data/` folder.
- **Docker**: `docker compose pull && docker compose up -d`.

