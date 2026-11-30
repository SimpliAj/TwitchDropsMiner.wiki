# Discord Bot

Get drop, channel point, bet and campaign notifications in Discord, and control your miner with a live dashboard card.

Works from anywhere: a Raspberry Pi, a home PC, Docker or the Windows/macOS app. **No public URL, no port forwarding.** The miner connects out to the bot (like your browser does), and the bot sends commands back over that same connection.

[➕ Add the bot to your server](https://discord.com/oauth2/authorize?client_id=1513555081218359506&permissions=84992&integration_type=0&scope=bot)

---

## Connect (recommended)

1. Update TwitchDropsMiner to the latest version.
2. In the dashboard open **Settings → Notifications → Discord Bot** and click **Connect Discord**.
3. A code like `DROPS-7K2Q9M` appears (valid for 10 minutes). In Discord, in a server that has the bot, run:
   ```
   /link code:DROPS-7K2Q9M
   ```
4. The dashboard switches to **Connected to Discord ✓** within a few seconds.

Optional: `/link code:DROPS-7K2Q9M name:pc` gives the miner its own name, if you link more than one.

### More miners on the same computer

Once one miner is connected, the other miners on the **same computer** join your link by themselves, each under its own name: the extra instances on a Raspberry Pi, or the parallel accounts of the Windows/macOS app. The bot sends you a DM for every miner that joins. A miner you disconnect on purpose stays disconnected until you click **Connect Discord** again.

---

## Commands

| Command | What it does |
|---------|--------------|
| `/link code:<code>` | Connect a miner (code from **Connect Discord**) |
| `/unlink [name]` | Disconnect a miner |
| `/dashboard [name]` | Post a live card with buttons: Pause/Resume, Switch Mode, Campaigns, Last Drops, Refresh |
| `/setchannel drops\|points\|bets\|campaigns` | Post that kind of notification in this channel |
| `/unsetchannel ...` | Stop notifications in this channel |

Buttons on the dashboard card only work for the person who linked the miner. A command (for example Pause) reaches the miner on its next check-in: the bot answers right away with "sent to your miner", and the card updates a few seconds later.

---

## What the bot gets

The miner sends its status, drop history, campaigns, wanted items and prediction results to the bot every 15 seconds (the bigger parts every 5 minutes). That's what notifications and the dashboard card are built from. The bot can only run these commands on your miner: pause, resume, switch the idle channel, and report today's channel points. Nothing else, and never your Twitch login.

To stop sharing: click **Disconnect** in the dashboard, or run `/unlink` in Discord.

---

## Live stats

The public stats card adds up all linked miners: drops and channel points (today and total), prediction results and how many miners are online. Miners that go offline keep counting with their last known totals.

---

## Advanced: link with a public URL

If your dashboard is reachable from the internet (reverse proxy with a domain), the old way still works: under **Settings → Notifications → Discord Bot → Advanced: link with a public URL** click **Generate code**, then run `/link code:<code> url:https://your-dashboard`. A LAN address like `http://192.168.x.x:8080` can't be reached by the bot; use **Connect Discord** instead.

---

## Troubleshooting

- **"Code not found or expired"**: codes last 10 minutes and work once. Click **Connect Discord** again.
- **Dashboard says connected, but the card shows nothing**: wait 15 seconds after linking, then click **Refresh** on the card.
- **Got a DM that your link stopped working**: the bot couldn't reach a dashboard linked the old way (by URL). Update and use **Connect Discord**.
