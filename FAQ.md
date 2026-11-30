# FAQ & Tips

## Frequently Asked Questions

### Does this violate Twitch ToS?

Using automation tools for drop mining is a gray area. This tool mimics normal watch behavior without botting streams or faking engagement beyond what Twitch's own drop system requires. Use at your own discretion.

---

### Why aren't my drops progressing?

1. **Game account not linked**: link it at [twitch.tv/drops/campaigns](https://www.twitch.tv/drops/campaigns). Game items of unlinked campaigns wait until you link.
2. **Subscription needed**: sub drops cannot be earned by watching.
3. **No live channels**: the game may have no eligible live channel right now.
4. **Already claimed**: check **Inventory**.
5. **Watching the same account elsewhere**: close other Twitch tabs and apps on that account.

---

### The miner shows "Waiting for drops..." constantly

- All drops for your priority games may already be claimed
- The campaigns may not be live right now (check Twitch campaigns page)
- Add more games under **Settings → Games**, or switch off **Priority list only** to let the miner fall back to other games with drops

---

### Can I watch streams on the same account while mining?

Not recommended. Watching a stream on the same account can conflict with the miner's watch signals and may reset your drop progress timer.

---

### The auto-followed channels idle watch shows 0 channels

This is normal if:
- None of your followed channels are currently live
- Or the followed channels don't support channel points

The miner logs this as "Idle (followed): 0 live followed channels" — it's not an error, just no one is online right now.

---

### How do I rename my account in the bot footer?

Go to **Settings → Accounts → Twitch Accounts** → click ✏️ next to your account → enter a name → save. This name appears in all Discord notifications and embeds.

---

### The pairing code expired before I could use it

Click **Connect Discord** again under **Settings → Notifications → Discord Bot**. Each code is valid for 10 minutes and works once.

### Does the Discord bot work on a Raspberry Pi or home PC?

Yes. With **Connect Discord** the miner connects out to the bot, so no public URL or port forwarding is needed. See [Discord Bot](Discord-Bot).

### Reload vs Restart

- **Check for Drops** (Main page) searches campaigns again without restarting.
- **Restart** (**Settings → System**) restarts the miner. Use it if something seems stuck.

### Skip Game

Use **Skip Current Game** (Main page) to skip a game for this session. It is not removed from your list.

### Priority Queue Power Tips

- Put games with **time-limited** or **rare** drops at the top, or let **Auto-prioritize by campaign end date** do it
- Block single drops with the block button next to the active drop, ignore a whole campaign in **Inventory**, or blacklist the whole game there (**⛔ Blacklist game** on an ignored campaign) so its new campaigns are skipped too

### Check for Drops Shortcut

**Check for Drops** on the Main page stops idle watching and refreshes the campaigns.

### Mobile Dashboard

The dashboard adapts to phones, tablets and wide monitors. On phones and tablets the navigation and account list open from the ☰ menu in the top bar. Bookmark the URL to your home screen for quick access.

---

---

### Why did a game disappear from my Wanted Queue?

TDM removes games from the queue when all their campaigns have ended or all drops are claimed, and does not offer games with nothing left to earn. To get one back, re-add it under **Settings → Games**.

---

### How do I see what drops a campaign offers?

Click the campaign name in **Inventory** — a popup shows all drops with images, progress bars, and status. Click **▸ N drops left** to see only unclaimed drops.

---

---

### Drops show "Claim manually" or "failed integrity check"

Twitch refused the claim because of the Client-Integrity token. Check **Settings → System → Twitch integrity check**. On a Raspberry Pi or other ARM device, set up an [Integrity Helper](Integrity-Helper). Until it works, use the **Ready to claim manually** list on the Main page.

---

### I get "421 Misdirected Request"

You opened the dashboard through a domain name. Add it with `ALLOWED_HOSTS`, see [Remote Access](Remote-Access).

---

### The miner restarted by itself

A memory guard restarts it before it uses more than half your RAM (at most 2 GB), to protect the computer. If it happens often, download the logs (**Settings → System → Diagnostics**) and open an issue.

---

### macOS says the app is damaged

It is not; the app is just not notarized. See [Desktop Apps](Desktop-Apps).

---

### Windows in-app update fails (v1.8.29 to v1.8.32)

Those versions could not replace their own folder. Install v1.9.0 once by hand, see [Desktop Apps](Desktop-Apps).

---

### Which browser do I need?

Chrome, Edge, Brave or Chromium (on Windows also another Chromium-based default browser) for the apps' login, token and window. Firefox and Safari only to view the dashboard. See [Desktop Apps](Desktop-Apps).

---

### Is a campaign like the GTA VI daily chest supported?

Yes, see [Reward Campaigns](Reward-Campaigns). Badges without any campaign need [Daily Watch](Daily-Watch).

---

## Getting Help

- [GitHub Issues](https://github.com/SimpliAj/twitchdropsminer/issues)
- [Discord Support](https://discord.gg/X5YKZBh9xV)
- [Original Project](https://github.com/rangermix/TwitchDropsMiner)
