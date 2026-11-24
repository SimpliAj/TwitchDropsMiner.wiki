# Channel Points

## Auto-Claim Bonus Chests

While the miner is watching a channel (for drops or idle watch), it automatically claims the bonus chest when it appears (**Settings → Points & Bets → Channel Points → Auto-claim bonus channel points**).

---

## Live Balance

The **Main** page shows the points balance of the channel being watched, updated live.

---

## History

**Analytics → Channel Points** keeps a history of your balances per channel (and the "Points Over Time" graph). It is stored in `channel_points.json` and `channel_points_ts.json` in your data folder and survives restarts. Channel names link to the Twitch channel.

---

## Idle Watch & Points

When no drop campaigns are active, the miner can continue watching channels to earn channel points via **Idle Watch**:

1. Go to **Settings → Points & Bets → Idle Watch**.
2. Enable idle watch.
3. Either add channels to a manual list (drag to reorder; the order is the watch priority), or tick **Auto: use followed channels** to watch live channels you follow.
4. **Parallel idle** watches all of them at the same time.

> Idle watch earns channel points from bonus chests. It does not affect drop eligibility — drops resume automatically when campaigns become active.

---

## Discord Channel Points Counter

The Discord bot tracks a **total earned** counter (`cp_total_earned`) per account, which accumulates the net channel points earned through the miner. This is shown in the `/dashboard` embed as "Channel Points Earned" — it reflects actual earnings, not the current Twitch balance.

---

Betting with points: see [Predictions](Predictions).
