<p align="center"><img src="../assets/logo.png" width="72" alt="Tatanka Trading logo"></p>

# Tatanka AMT Toolkit: NinjaTrader 8 Guide

Version 1.1.0 · [Tatanka Trading](https://tatankatrading.com) · Free and open source (MPL 2.0)

The Tatanka AMT Toolkit puts a complete Auction Market Theory read on one chart. This guide covers installing it, setting up the chart, loading levels, alerts and fixing common problems. For the TPO Profile, If/Then and 1hr 21 EMA, see the [other indicators guide](Other-Indicators-Guide.md).

<p align="center"><img src="images/ninjatrader-amt-toolkit.png" width="420" alt="Tatanka AMT Toolkit on a NinjaTrader ES chart"></p>

## Contents

1. [Install](#1-install)
2. [Set up the chart](#2-set-up-the-chart)
3. [What you see on the chart](#3-what-you-see-on-the-chart)
4. [Daily levels](#4-daily-levels)
5. [Alerts](#5-alerts)
6. [Settings map](#6-settings-map)
7. [Updating](#7-updating)
8. [Troubleshooting](#troubleshooting)

## 1. Install

1. Download [TatankaAmtToolkit_NT8.zip](https://tatankatrading.com/nt/amt-toolkit). **Don't unzip it.**
2. In the NinjaTrader Control Center: **Tools → Import → NinjaScript Add-On**.
3. Pick the zip and confirm. NinjaTrader compiles it and says the import succeeded.
4. Open a chart, right-click → **Indicators**, double-click **Tatanka AMT Toolkit**, then **OK**.

The first load can take a while: the Toolkit loads 1-minute, 30-minute and daily history in the background. Until that's done the chart shows *"Tatanka AMT v1.2.4 — loading chart and secondary history…"*. It also downloads the tick history of the last 5 RTH sessions for the prior day's value (below); the first time on a PC that can add up to a minute.

## 2. Set up the chart

| Setting | Value | Where |
| --- | --- | --- |
| Instrument | Any futures symbol (built for ES, NQ, CL, GC and their micros) | Chart → Data Series |
| Bars | Minute (for example 5 or 15 minute; 5 or 10 minute on gold, see [Each market's own hours](#each-markets-own-hours-v124)) | Data Series → Type / Value |
| Trading hours | ETH (the full Globex session) | Data Series → Trading hours |
| Days to load | 90 (400 if you use the yearly profile) | Data Series → Load data based on |
| Tick Replay | Off | Data Series |
| Merge policy | Merge non back adjusted | Control Center → Tools → Options → Market Data |

The Toolkit uses the prices your chart loads, so the merge policy decides where levels from before a contract roll sit. *Merge non back adjusted* keeps them at the prices that actually traded, the same as TradingView's default. *Merge back adjusted* shifts them onto the current contract. After changing it, right-click the chart → **Reload All Historical Data**.

Every session time in the Toolkit is CME exchange time (Central), written for ES's regular hours (08:30-15:00 CT). Leave those inputs at their defaults, even if you live in another time zone or chart another market. On another market they move to that market's own regular hours by themselves (**1. Global Settings → Use Instrument Hours**, on by default): on gold (GC) the IB is 07:20-08:20 and the close 12:30 (on 1-, 5- or 10-minute bars), on crude (CL) the IB is 08:00-09:00 and the close 13:30. See [Each market's own hours](#each-markets-own-hours-v124). The Toolkit shows a warning on the chart if a session time was changed (**1. Global Settings → Warn if Session Times Were Changed**).

Tip: once the chart looks right, save it as a template (right-click the chart → **Templates → Save As**) so a new ES or NQ chart opens with the same setup.

## 3. What you see on the chart

The Toolkit is organized around the questions an auction read asks every session.

**Where is value?**
- Developing volume profile for the session, week (default), month or year, with POC, VAH and VAL. Optional high-volume walls.
- Prior-day POC, VAH and VAL (RTH session) and prior-month POC, VAH, VAL, high and low.
- RTH VWAP from the RTH open, 8:30 CT on ES (off by default).

**Balanced or trending?**
- Initial Balance, the first hour of RTH (8:30–9:30 CT on ES), with an optional midpoint.
- Day type, updated through the session: Trend Day, Normal Day, Normal Variation, Neutral Day (center or extreme) or Non-Trend Day. Before the auction develops: Gap Up, Gap Down or Developing.
- 80% Rule: when the session opens outside the prior day's value area, the value area is shaded; after price holds inside it for 60 minutes, it's marked confirmed.

**Who is trapped?**
- Overnight inventory versus the prior settlement. When the whole overnight session traded on one side of settlement, the settlement line is marked **TRAP ACTIVE** and the day type shows TRAP.
- Late spike: the base of a breakout in the last 30 minutes of RTH (14:30–15:00 CT on ES).

**What is unfinished?**
- Naked POCs (daily, weekly, monthly), removed once price trades through them.
- Single prints from a 30-minute TPO profile of RTH, with tails filtered out.
- Poor highs and lows: a session extreme with two or more TPO periods at the same price.

**Which reference prices matter?**
- Overnight high and low (removed at the RTH close by default, 15:00 CT on ES), previous day, week and month high and low, the weekly open (Sunday Globex) and the RTH open.

**Dashboard** (top right by default): session, day type, pivot bias (price versus your pasted pivot), overnight inventory, open location, daily ATR and ATR used, and 80% Rule status. The header shows **Tatanka AMT v1.2.4** and tatankatrading.com.

## 4. Daily levels

### Paste box

**2. Daily Levels → Paste Levels Here** takes one line:

```
2026-10-05, 7745.25, 7758.25, 7772.00, 7786.50, 7801.25, 7818.00, 7730.25, 7718.25, 7707.25, 7690.50, 7672.75
```

The date, the pivot, then any prices. Prices above the pivot are resistance (R1 nearest) and prices below it are support (S1 nearest), so their order after the pivot doesn't matter. The three-line block (`Pivot Level:` / `Resistance Levels:` / `Support Levels:`) also works. If both are pasted, the one-line version wins.

Copying a whole Discord message works too: titles, code fences and bold markers are skipped.

Each level gets a zone (sized by daily ATR or by ticks), flips color once price passes through it by the Flip ATR Buffer, and can alert.

Checks that protect you from pasting the wrong thing:

- **STALE LEVELS** shows when the line's date is older than the chart's trading date.
- Levels are rejected if the pivot is more than 20% from the chart's price (usually another symbol's line) or a price is more than 20% from the pivot (usually a thousands separator, such as `7,745.25`).
- A rejected paste draws no levels and the chart says why. A rejected levels file keeps the last good levels on the chart.

### Levels link (Patreon members)

Run `/connect` in the Tatanka Discord. The bot sends you a private link that ends in `/{root}.txt`. Paste it, exactly as is, into **2. Daily Levels → Levels File or Link** and click **OK**. From then on every publish (8:15 AM and 4:45 PM CT) loads by itself: nothing to paste, no file to manage.

- `{root}` becomes the chart's symbol, so the same link works on ES, NQ, CL and GC charts, and micros read their parent (MES reads ES, MNQ reads NQ, MCL reads CL, MGC reads GC). Save the chart as a template and new charts have it too.
- The Toolkit asks the link once per symbol however many charts show it: every 15 seconds from 8:14 and 4:44 until the new levels are in, every 2 minutes for half an hour after that (in case of a correction), and every 30 minutes otherwise. It asks nothing while the market is closed, and a chart opened on a weekend loads the latest levels straight away.
- If the link can't be reached, the chart keeps the last good levels and says why. *Levels link is not active* means your membership lapsed or the link changed: run `/connect` again.
- Keep the link to yourself; it's personal.

### Levels file (optional)

Instead of pasting, point **Levels File or Link** at a text file containing the same line. The Toolkit re-reads it every few seconds, so a file that's replaced each morning updates the chart without reloading. `{root}` in the path works the same way as in the link. Example:

```
%USERPROFILE%\Documents\Tatanka\levels\{root}.txt
```

Leave **Levels File or Link** blank to use the paste box.

### Daily ML levels

Tatanka Trading's daily ML levels for ES, NQ, CL and GC come in exactly this one-line format with the $20/month Patreon, together with the Globex levels after the close and the afternoon review plans. See [tatankatrading.com](https://tatankatrading.com).

## 5. Alerts

- Each section has its own alert switches (for example **6. Initial Balance → Alert IB High Cross**). Level alerts are under **2. Daily Levels → Enable Level Alerts**.
- **18. Alerts → Level Alert Mode:** *Cross*, *Zone Entry* or *Both*. Zone Entry fires when price enters the band around a level.
- **Enable Alert Sound / Sound File:** plays a sound from NinjaTrader's sounds folder.
- **Alert storm cap:** limits how many alerts fire in a rolling window (30 per 60 minutes by default).
- Alerts appear in NinjaTrader's **Alerts Log** window. Add the Toolkit with alerts on only one chart per instrument, or every alert fires twice.

### Phone alerts through Discord (optional)

1. In your own Discord server: **Server Settings → Integrations → Webhooks → New Webhook**, pick the channel, **Copy Webhook URL**.
2. In the Toolkit: **19. Discord Alerts → Send Chart Alerts to Discord** on, paste the URL into **Discord Webhook URL**.
3. Turn on Discord push notifications for that channel on your phone.

Only live alerts are sent; historical loading and Playback are skipped. If Discord is unreachable, NinjaTrader's own alerts still fire.

## 6. Settings map

| Group | What's in it |
| --- | --- |
| 1. Global Settings | Profile Row Scale, tick size, Force on Top, hide all labels, price-axis tags, session-time warning, instrument hours |
| 2. Daily Levels | Levels link or file, paste box, lines, zones, labels, level alerts |
| 3. Previous Day High/Low/Open | pdHigh, pdLow, pdOpen |
| 4. Previous Day Value & 80% Rule | pdPOC, pdVAH, pdVAL, 80% Rule fill and alerts; Value Area % (a fraction: 0.68), Value From Ticks (Sessions) |
| 5. Overnight High/Low | OVN session, removal time, alerts |
| 6. Initial Balance | IB period, midpoint, extension, alerts |
| 7. RTH VWAP | Start/end time, style, alert |
| 8. Daily & Weekly Open | RTH open, weekly open |
| 9. Previous Week | pwHigh, pwLow |
| 10. Previous Month | pmVAH, pmVAL, pmPOC, pmHigh, pmLow |
| 11. Volume Profile | Period, row size, value area %, look, alerts |
| 12. Volume Profile Walls | High-volume walls |
| 13. TPO & Single Prints | TPO period, single prints, poor highs/lows |
| 14. Naked POCs | Daily, weekly, monthly nPOCs |
| 15. Settlement & Inventory | Settlement line, trap logic |
| 16. Late Spike | Spike window and base |
| 17. Dashboard | Position, size, ATR period |
| 18. Alerts | Storm cap, Level Alert Mode, sound |
| 19. Discord Alerts (Optional) | Webhook for phone alerts |
| 20. NinjaTrader Limits | Maximum rows per profile/TPO, maximum retained structures |
| About | Version and website |

Every section follows the same order: on/off switches, lines, labels, then alerts.

**Profile Row Scale** (Global Settings) is set to *Auto*: it sizes profile rows, naked POC bins and single-print blocks to the symbol's price, so NQ gets larger rows than ES without a separate mode. Pick a fixed scale (1x–100x) if a symbol loads slowly.

### Prior day's value from ticks (v1.2.0)

pdPOC, pdVAH and pdVAL come from every trade of the RTH session at one-tick rows, the way a tick volume profile builds them, for the last **5** sessions (**4. Previous Day Value & 80% Rule → Value From Ticks (Sessions)**). The Toolkit downloads that tick history as the chart loads and again at each RTH close. Older days, and any session whose tick history doesn't download or is short of its 1-minute volume, use 1-minute bars as before v1.2.0 (each minute's volume spread over its range), which on a fast day can put the POC 20 points or more away. Set it to 0 for 1-minute bars only. If the ticks arrive after the chart has loaded, the current pd lines switch to them; earlier days on the chart keep their 1-minute values until the chart reloads.

Since v1.2.1 the prior day's profile is drawn from the same ticks at one-tick rows, so its tallest row is pdPOC and its shaded value area ends at pdVAH and pdVAL. That needs **11. Volume Profile → Profile Period** on Session, its **Session Time** on the same hours as the prior day's value (08:30-15:00 CT by default) and the same **Value Area %** in groups 4 and 11. A Weekly, Monthly or Yearly profile shades the whole period's value area, which is not the prior day's. If the ticks arrive after today's session has started (the chart opened mid-session and the download finished after it loaded), today's 80% Rule starts over from that bar on the tick values and its fill so far is cleared; an 80% Rule alert already sent on the 1-minute values stays sent.

Every pd line (pdHigh, pdLow, pdOpen, pdPOC, pdVAH, pdVAL) switches to the session just closed at its close, 15:00 CT by default (12:30 on GC, 13:30 on CL; since v1.2.2), and that session's profile is redrawn from its ticks at the same moment. Live, the close's ticks take a few seconds to download: the lines and profile come from 1-minute bars until they arrive, then switch to the ticks. From the close to the 17:00 open the new lines start at the close, and the chart keeps the old ones over the day before it. Today's 80% Rule fill, the OPEN row and the day type stay measured against the value in force at today's open.

**Value Area %** in this group is a fraction: 0.68 means 68%. Set 0.70 to compare with a 70% volume profile. The **Value Area %** in *11. Volume Profile* is the developing profile's and takes a percent.

### Current profile from ticks (v1.2.2)

With **11. Volume Profile → Profile Period** on Session or Weekly (the default), the current profile, its POC and value area and the Developing POC, VAH and VAL lines come from every trade, as a tick volume profile builds them, at the Row Scale's rows. The Toolkit downloads the ticks from the start of the current session or week as the chart loads (late in the week that is millions of NQ trades, so the load is slower than before; it waits up to two minutes for them), then takes each trade live. A minute whose ticks are missing or incomplete (not downloaded, the minute or two while the chart loads, a download that took longer than two minutes) uses its 1-minute bar as before. Monthly and Yearly profiles and older weeks use 1-minute bars. **11. Volume Profile → Profile From Ticks** off: 1-minute bars only, as before v1.2.2.

### Each market's own hours (v1.2.4)

The session fields are written for ES's regular hours, 08:30-15:00 CT. With **1. Global Settings → Use Instrument Hours** on (the default), the Toolkit moves them to the regular hours of the chart's market. A time nearer the open moves with the open, a time nearer the close moves with the close, and the overnight start stays at 17:00. That covers every session field: the IB, the prior day's high, low, open and value, the overnight session and when its lines go, OVN INVENTORY and its settle, the day type, the RTH VWAP, the TPO session and its periods, the late spike, the profile's Session Time and the alert windows.

| Market | Regular hours (CT) | IB | Close and settle | Minute bars |
| --- | --- | --- | --- | --- |
| ES, NQ, YM, RTY, EMD, NKD and their micros | 08:30-15:00 | 08:30-09:30 | 15:00 | 1, 5, 10, 15 or 30 |
| CL, MCL, QM, NG, RB, HO | 08:00-13:30 | 08:00-09:00 | 13:30 | 1, 5, 10, 15 or 30 |
| GC, MGC | 07:20-12:30 | 07:20-08:20 | 12:30 | 1, 5 or 10 |
| SI, SIL | 07:25-12:25 | 07:25-08:25 | 12:25 | 1 or 5 |
| HG, MHG | 07:10-12:00 | 07:10-08:10 | 12:00 | 1, 5 or 10 |
| PL | 07:20-12:05 | 07:20-08:20 | 12:05 | 1 or 5 |
| PA | 07:30-12:00 | 07:30-08:30 | 12:00 | 1, 5, 10, 15 or 30 |
| Treasuries, SOFR and currency futures | 07:20-14:00 | 07:20-08:20 | 14:00 | 1, 5 or 10 |

Any other market keeps ES's hours: nothing moves. On ES, NQ, YM and RTY the Toolkit is the same as before v1.2.4.

TPO Profile, Gap Analysis and the Session Volume Profile have the same setting and the same hours since their v1.1.0. See [Each market's own hours](Other-Indicators-Guide.md#each-markets-own-hours) in their guide.

The Toolkit works on the chart's bars, so use a minute bar size the market's open and close fall on (the last column). On longer bars a time that falls inside a bar moves to the next bar: on a 15- or 30-minute GC chart the IB is 07:30-08:30 and the RTH open is the 07:30 bar's open.

- Leave the session fields at their defaults. They stay written in ES's hours, and the Toolkit moves them for you.
- A field you already typed in the market's own hours moves again: 0720-1230 on GC becomes 06:10-10:00. Retype it in ES's hours: the default, if it was gold's version of the default, or 0830-1000 for an IB you typed as 0720-0850.
- A field you changed on purpose moves the same way: an IB Calc Period of 0830-1000 is 07:20-08:50 on GC.
- Turn **Use Instrument Hours** off to run every field as typed on every market, as before v1.2.4. The regular hours then stay 08:30-15:00 too, and no setting changes them: on GC the settle OVN INVENTORY compares against stays the 15:00 close, and the RTH open and the day type stay on 08:30-15:00.

## 7. Updating

NinjaTrader has no auto-update. When a new version is posted:

1. Compare the dashboard header (**Tatanka AMT v1.2.4**) with the [latest release](https://github.com/TatankaTrading/tatanka-indicators/releases/latest).
2. Download the new zip from the same link and import it the same way. Accept the overwrite.
3. Reload the chart (F5). Your saved settings are kept.

## Troubleshooting

| Problem | Fix |
| --- | --- |
| Import fails with compile errors | NinjaTrader compiles every script on your PC together, so a broken script elsewhere blocks the import. Open **New → NinjaScript Editor**; the error list names the file. Fix or remove that file, then import again. |
| Red text on the chart, or nothing drawn | Check the **Log** tab in the Control Center for the Toolkit's message. Quote the version number when asking for help. |
| "loading chart and secondary history…" never clears | Your data feed needs 1-minute and daily history for the symbol. Check the connection and Days to load. |
| STALE LEVELS warning | The pasted date is older than the chart's trading date. Paste today's line. With a levels link, the next publish clears it. |
| *Levels link is not active* | Run `/connect` in the Tatanka Discord and paste the link it sends. Your last levels stay on the chart meanwhile. |
| *Levels link unreachable* | No internet, or a firewall blocks NinjaTrader. The chart keeps the last good levels and retries on its own. |
| Levels rejected (20% message) | The line is for another symbol, or a price has a thousands separator. |
| Chart is slow on NQ or another big-range symbol | Set **Profile Row Scale** higher (for example 10x), or use a shorter profile period. |
| Older profiles or structures disappear | **20. NinjaTrader Limits** removes the oldest items first so the chart never crashes. Raise the limits if your PC can handle it. |
| Alerts fire twice | The Toolkit is on two charts of the same instrument with alerts on. Turn alerts off on one. |
| IB, pd lines or settle at odd times on GC or CL | Leave the session fields at their defaults with **Use Instrument Hours** on. A field typed in the market's own hours (0720-1230 on GC) moves again: retype it in ES's hours. On 15- or 30-minute GC bars the IB starts at 07:30: use 5- or 10-minute bars. |

## License

Open source under the [Mozilla Public License 2.0](../LICENSE). Copyright (c) 2026 Tatanka Trading LLC.

*Trading futures involves substantial risk of loss. The Toolkit is an analysis tool. It gives no buy/sell signals and no trade recommendations.*
