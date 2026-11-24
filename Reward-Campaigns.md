# Reward Campaigns

Some Twitch events are not normal Drops campaigns. They are sitewide **reward campaigns**: you watch a category for some minutes and Twitch grants a reward, often once per day. v1.9.0 can mine these (ported from upstream 2.7.0).

## Example: GTA VI Launch Celebration

A daily chest for watching Grand Theft Auto VI. To mine it:

1. **Settings → Games**: add the category **Grand Theft Auto VI** to Selected Games.
2. **Settings → Mining → Mining Benefits**: make sure **Other** is ticked (it is by default).

Then the miner treats it like any other drop.

## What you will see

- The campaign appears in **Inventory**, with progress and the daily window.
- **Times earned: N** on the reward shows how often you have received it.
- Claims and history entries work like normal drops, and each grant is announced once.
- Once the day's goal is done the miner waits for the next daily window; if the next window cannot finish before the campaign ends, the last grant counts as done.

## Limits

- If Twitch stops crediting progress, the miner pauses that goal for up to 6 hours and then tries again.
- Reward campaigns that need a subscription are not supported.
- Reward campaigns tied to one specific game are not supported.
- If the reward is only a viewership badge with no campaign at all, use [Daily Watch](Daily-Watch) instead.
