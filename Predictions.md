# Predictions (Auto-Bet)

TDM can bet channel points on Twitch predictions for you. It is off by default. Betting can lose points: only use it with points you do not need.

**Settings → Points & Bets → Auto-Bet**, tick **Enable Auto-Bet**.

## Strategies

| Strategy | Bets on | Skips |
|----------|---------|-------|
| **SMART** (default) | The crowd favourite (most voters) | Predictions where the lead over the runner-up is below **Bet Gap %** |
| **PERCENTAGE** | The outcome with the most points wagered | Predictions nobody has wagered on |
| **HIGH_ODDS** | The outcome that pays the most per point (least points wagered, but some) | Predictions nobody has wagered on |
| **MOST_VOTED** | The outcome the most individual users picked | Predictions nobody has voted on |

## Settings

| Setting | Meaning |
|---------|---------|
| Bet % of balance | Share of your balance on that channel to wager |
| Max points per bet | Hard cap per bet |
| Min balance to bet | No betting below this balance |
| Delay before lock (s) | Place the bet this many seconds before the prediction locks, never later than 3 s before. If the voting window is shorter, the bet goes in right away |
| Bet Gap % (SMART) | Needed lead of the favourite, in percentage points of the vote |

Twitch's minimum bet is 10 points.

**Recommended:** SMART, 5 %, max 5000, gap 20, min balance 1000. The default max bet is 5000.

You can limit betting to certain channels (**Channel Whitelist**, empty means all) and set different values per channel (**Per-Channel Overrides**; empty fields use the global value).

## Results

**Analytics → Predictions History** lists every bet with its result:

- **WIN / LOSE**: normal outcome. Net result is shown overall and per channel.
- **REFUNDED**: Twitch cancelled the prediction and returned your points. Counted separately, not as a win or loss.
- **UNKNOWN**: TDM did not see the result (restart, disconnect, channel went offline). Open bets stay subscribed for up to 24 hours so results are not lost; after that the bet is marked UNKNOWN. Unknown bets are shown with the points staked and are not part of the net result.
