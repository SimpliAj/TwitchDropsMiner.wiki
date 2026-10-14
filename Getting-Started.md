# Getting Started

## Prerequisites

- Python 3.12+ installed (or Docker, see the README)
- Google Chrome (or Edge) — on a PC with a desktop TDM opens it for the login; on a headless server the bundled Chromium plus `xvfb` is used for Twitch's integrity check
- PM2 (optional, for background running)
- A Twitch account with drop campaigns linked

---

## Installation

### From Source (Recommended)

```bash
git clone https://github.com/SimpliAj/twitchdropsminer.git
cd twitchdropsminer
pip install -e .
playwright install chromium
```

On a headless Linux server also install `xvfb` and `procps` (`sudo apt-get install -y xvfb procps`).

### Run

```bash
# Single account
python main.py

# With custom port
TDM_PORT=8080 python main.py

# With PM2 (background)
pm2 start "python main.py" --name twitchdrops
```

---

## First Login

1. Open the dashboard at `http://localhost:8080` (or your server's address)
2. **TDM runs on this PC:** a normal browser window opens on the Twitch login page by itself — log in there (2FA/CAPTCHA included).
3. **TDM runs on a server/VPS:** the **Login** panel on the Main page shows a ready-made command with your dashboard's address filled in. Run it on your own PC (needs Python 3 and Google Chrome or Edge):

   ```bash
   python -c "import urllib.request as u;exec(u.urlopen('https://your-tdm.example/login-helper.py').read())" https://your-tdm.example
   ```

   A browser window opens, you log in to Twitch, and if the dashboard has a password you're asked for it in the terminal. On Windows use `py`, on macOS/Linux `python3` if `python` isn't found.
4. The Login panel shows your Twitch name when the login succeeded.

> Twitch rejects remote-controlled browsers, so the login always happens in an ordinary browser window. The old device-code login was removed.

> The session is saved to `cookies.jar`. As long as this file exists, you won't need to log in again.

---

## Link Your Game Accounts

Before drops can be earned, you must link the game account to your Twitch account:

1. Go to [twitch.tv/drops/campaigns](https://www.twitch.tv/drops/campaigns)
2. Find a campaign for a game you want
3. Click **Connect** and follow the game's linking flow
4. Return to the dashboard — the campaign will appear in the **Main** tab

---

## Configure Priority Games

The miner follows a priority queue. Games listed higher are mined first.

1. Go to **Settings → Games to Watch**
2. Add games in order of preference
3. The miner will focus on the highest-priority game that has active drops

---

## Monitor Progress

The navigation sits in the sidebar on the left (on phones and tablets: tap ☰ to open it).

| Page | What you see |
|-----|-------------|
| **Main** | Live status, stats, controls, drop progress, channels, wanted queue |
| **Inventory** | All campaigns + drop status |
| **Settings** | All configuration, incl. the **System** section (instances, diagnostics, password) |
| **Analytics** | Claimed drops history, channel points, predictions |
| **Help** | This documentation, in-app |

---

## Next Steps

- [Multi-Account Setup](Multi-Account) — run two accounts in parallel
- [Discord Bot](Discord-Bot) — get notified and control from Discord
- [Remote Access](Remote-Access) — access dashboard from anywhere
