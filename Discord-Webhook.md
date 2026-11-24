# Discord Webhook

Get notified in Discord when drops are claimed or channel points are earned — no bot required.

---

## Setup

**Step 1** — In Discord: Channel Settings → Integrations → Webhooks → **New Webhook**

Copy the webhook URL.

**Step 2** — In the dashboard: **Settings → Notifications → Discord Webhooks**

Paste the URL into:
- **Drop Claimed Webhook**: fires when a drop is claimed. It also posts "Drop needs manual claim" once when Twitch refuses a claim.
- **Channel Points Webhook**: fires when channel points are earned
- **Health Alert Webhook**: health warnings, and one message per version when a new TDM version is out

They can be the same URL (posts to the same channel) or different URLs (different channels).

**Step 3** — Use the **Test** button next to the field to verify it.

---

## Notification Content

### Drop Notification
- Game name and drop name
- Drop image/thumbnail
- Account name in footer (from the account label)
- Timestamp

### Channel Points Notification
- Channel name and points amount
- Account name in footer
- Timestamp

---

## Footer Account Name

The footer shows the **account label** set in **Settings → Accounts → Twitch Accounts**. For multi-account setups, configure a different label per account (e.g. "Main", "Alt") to distinguish notifications.

---

## Webhook vs Bot

| Feature | Webhook | Bot |
|---------|---------|-----|
| Drop notifications | ✅ | ✅ |
| Points notifications | ✅ | ✅ |
| Live dashboard embed | ❌ | ✅ |
| Control buttons | ❌ | ✅ |
| Setup complexity | Low | Medium |

Use webhooks for simple notifications, the Discord bot for full control and live stats.
