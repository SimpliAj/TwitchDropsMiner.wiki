# Drop Mining

TwitchDropsMiner sends the same watch heartbeats Twitch's player sends, but never loads video. It finds live channels with an active drop campaign, "watches" them, and claims each drop when it is earned.

## Auto mode

1. Loads the campaigns you can earn.
2. Picks the first game in your list that has an earnable drop.
3. Finds a live channel for it and watches it.
4. Switches channel if the stream goes offline (after repeated failed watches it checks whether the channel is still live).
5. Moves on to the next drop, then the next game.

## Games: Settings → Games

- **Selected Games** (drag to reorder): your priority list.
- **Auto-prioritize by campaign end date**: the soonest deadline comes first, whatever the reward type.
- **Preferred Games**: watched whenever they have an active drop campaign; they wait until one appears and are never removed automatically.
- **Priority list only** (on by default): when switched off, the miner also mines any other game with an earnable campaign (soonest end first) when nothing on your lists is live. Your list always comes first.
- Games with nothing left to earn are not offered, and finished games are cleaned out of the queue automatically.

The category name must match Twitch exactly. For example Battlefield REDSEC is its own category, separate from Battlefield 6.

## Filters: Settings → Mining

- **Mining Benefits**: choose which reward types to mine: Item, Badge, Emote, Other. **Other** is also what lets sitewide [Reward Campaigns](Reward-Campaigns) be mined.
- **Reward Type Priority** (off by default): mine games grouped by your chosen reward-type order (badges first by default); earlier deadlines break ties. When off, your game order from Settings → Games is used exactly.
- **Prefer followed channels** (off by default): when a channel you follow is live with drops for the game being mined, it is watched before other channels of that game. It is picked at the next channel choice, it doesn't switch away from a channel already being watched.
- **Mine unverified links**: also mine campaigns for which Twitch no longer reports whether your account is linked. Only enable it for games you really linked. Such games get a "LINK UNVERIFIED" flag in Selected Games.
- **Drop Name Blacklist** and **Blacklisted Drop IDs**: skip drops by keyword or by exact ID (use the block button next to an active drop). A blocked drop is not claimed, except when a wanted drop needs it first.
- **Blacklisted Games**: a blacklisted game is never mined — none of its campaigns, **including new ones that appear later** — and is never auto-added to Games to Watch.
- **Ignore one campaign**: click **🚫 Ignore** on its card in **Inventory**. Only that campaign is skipped; the game and its other campaigns keep going.
- **Blacklist the whole game**: once a campaign is ignored, its card also shows **⛔ Blacklist game**. Click it to skip the game for good, including future campaigns. The card then shows **GAME BLACKLISTED**; **↩ Unblacklist game** (or removing it under **Settings → Games → Blacklisted Games**) mines it again. Blacklisting removes the game from Games to Watch; unblacklisting doesn't add it back.

## Manual mode, skip, pause (Main page)

- Pick a game manually to force the miner onto it. Manual mode stays until you go back to auto mode.
- **Skip Current Game** skips the game for this session only.
- **Check for Drops** stops idle watching and searches campaigns again.
- **Pause** can be timed: 10 minutes, 1 hour, until midnight (host timezone) or until resumed. Timed pauses are not kept across restarts. Already earned drops are still claimed.

## Claiming

Drops are claimed automatically by default. You can switch this off globally, per game or per campaign; the most specific setting wins: **campaign → game → global**.

- **Global**: **Settings → Mining → Automatically claim rewards**. When off, earned drops stay in your Twitch inventory for you to claim yourself.
- **Per game / per campaign**: click a campaign name in **Inventory**. At the top of the popup:
  - **Game claim mode**: applies to every campaign of this game, including future ones.
  - **Campaign claim mode**: applies only to this campaign and overrides the game setting.
  - **Inherit (…)**: no own setting; uses the next level up. The text in brackets shows what that currently is.
- **Exceptions list**: under the global switch you can list games that behave the other way — e.g. "auto-claim everything except these games".

A drop held for manual claiming shows **Ready to claim on Twitch**; claim it in your Twitch drops inventory. TDM keeps mining the next drops of the campaign. Drops that need an earlier drop claimed first show **Waiting for a prerequisite to be claimed** until you claim that one.

If Twitch refuses a claim, the drop appears in **Ready to claim manually** on the Main page with a button that opens your Twitch drops inventory; TDM retries it later and, if Twitch accepts, claims it itself. Rejected claims are usually an integrity-token problem, see [Integrity Helper](Integrity-Helper) and the FAQ. Drops you claim by hand are counted in the drop history.

## Limits

- Twitch allows watching up to 199 channels at once; larger streams are chosen first.
- Twitch's public campaign feed allows one request per 5 minutes per IP; instances on one machine share a cache.
