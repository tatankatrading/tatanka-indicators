<p align="center"><img src="../assets/logo.png" width="72" alt="Tatanka Trading logo"></p>

# Tatanka AMT Toolkit: TradingView Guide

Version 1.2.4 · [Tatanka Trading](https://tatankatrading.com) · Free and open source (MPL 2.0)

The Tatanka AMT Toolkit puts a complete Auction Market Theory read on one chart. On TradingView it's a free, public, open-source script that runs on the free TradingView plan.

<p align="center"><img src="images/tradingview-amt-toolkit.png" width="560" alt="Tatanka AMT Toolkit on a TradingView ES chart"></p>

## Contents

1. [Add it to your chart](#1-add-it-to-your-chart)
2. [Set up the chart](#2-set-up-the-chart)
3. [What you see on the chart](#3-what-you-see-on-the-chart)
4. [Daily levels](#4-daily-levels)
5. [Alerts](#5-alerts)
6. [Settings map](#6-settings-map)
7. [Updates](#7-updates)
8. [Troubleshooting](#troubleshooting)
9. [The other free Tatanka indicators](#9-the-other-free-tatanka-indicators)

Also: [Each market's own hours](#each-markets-own-hours-v124) and [What TradingView can't do](#what-tradingview-cant-do).

## 1. Add it to your chart

1. Open the [Tatanka AMT Toolkit script page](https://tatankatrading.com/tv/amt-toolkit).
2. Click **Add to favorites**.
3. On your chart, open **Indicators** (or press `/`), go to **Favorites**, and click **Tatanka AMT Toolkit: Auction Market Structure**.

On the chart it's labeled **Tatanka AMT**.

## 2. Set up the chart

- **Symbol:** a CME futures symbol such as ES1!, NQ1!, CL1! or GC1! (or their micros). The Toolkit works on other symbols too.
- **Timeframe:** a minute chart, for example 5 or 15 minutes. On gold use 1, 5 or 10 minutes (see [Each market's own hours](#each-markets-own-hours-v124)).
- **History:** scroll back far enough for the profile period you use. A yearly profile needs a long history.
- **Time zone:** every session time in the Toolkit is CME exchange time (Central), written for ES's regular hours (08:30-15:00 CT). Leave those inputs at their defaults, even on another market: the Toolkit moves them to that market's hours (below). To see your local time, change the chart's time zone instead (bottom-right corner of the chart). If a session input is changed, the Toolkit shows a red warning label on the chart.
- **Back-adjustment (B-ADJ):** the Toolkit follows the chart's B-ADJ setting (bottom-right corner of the chart). Off, the default, keeps every level at the price that actually traded. On, levels from before a contract roll shift onto the current contract.

### Each market's own hours (v1.2.4)

The session fields are written for ES's regular hours, 08:30-15:00 CT. With **1. Global Settings → Use Instrument Hours** on (the default), the Toolkit moves them to the regular hours of the chart's market, by the same rules and table as on NinjaTrader. A time nearer the open moves with the open. A time nearer the close moves with the close. The overnight start stays at 17:00.

That covers every session field: the IB, the prior day's high, low, open and value, the overnight session and when its lines go, OVN INVENTORY and its settle, the day type, the RTH VWAP, the RTH open line, the TPO periods behind single prints and poor highs and lows, the late spike, the profile's Session Time and the alert windows.

| Market | Regular hours (CT) | IB | Minute bars |
| --- | --- | --- | --- |
| ES, NQ, YM, RTY and their micros | 08:30-15:00 | 08:30-09:30 | 1, 5, 10, 15 or 30 |
| CL, MCL, QM, NG, RB, HO | 08:00-13:30 | 08:00-09:00 | 1, 5, 10, 15 or 30 |
| GC, MGC | 07:20-12:30 | 07:20-08:20 | 1, 5 or 10 |
| SI, SIL | 07:25-12:25 | 07:25-08:25 | 1 or 5 |

Copper, platinum, palladium, Treasuries, SOFR and currency futures move too. The full table is in the [NinjaTrader guide](NinjaTrader-Guide.md#each-markets-own-hours-v124). Any other market keeps ES's hours: nothing moves.

- Leave the session fields at their defaults. They stay written in ES's hours, and the Toolkit moves them for you. The session-time warning checks the fields as typed, so it stays quiet.
- A field you already typed in the market's own hours moves again: 0720-1230 on GC becomes 0610-1000. Retype it in ES's hours.
- The Toolkit works on the chart's bars. Use a bar size the market's open and close fall on (the last column). On a 15- or 30-minute GC chart the IB and the RTH open start at 07:30.
- Turn **Use Instrument Hours** off to run every field as typed on every market, as in v1.2.2.
- A TradingView alert keeps the settings it was created with. After changing this setting, delete the alert and create it again.

## 3. What you see on the chart

**Where is value?**
- Developing volume profile for the session, week (default), month or year, with POC, VAH and VAL. Optional high-volume walls.
- Prior-day POC, VAH and VAL (RTH session) and prior-month POC, VAH, VAL, high and low.
- RTH VWAP from the RTH open, 8:30 CT on ES and the market's own open elsewhere (off by default).

**Balanced or trending?**
- Initial Balance (8:30-9:30 CT on ES; 07:20-08:20 on GC, 08:00-09:00 on CL) with an optional midpoint.
- Day type, updated through the session: Trend Day, Normal Day, Normal Variation, Neutral Day (center or extreme) or Non-Trend Day. Before the auction develops: Gap Up, Gap Down or Developing. It waits for today's IB, whatever **IB Calc Period** you set. Until the IB is complete it uses the overnight range.
- 80% Rule: when the session opens outside the prior day's value area, the value area is shaded; after price holds inside it for 60 minutes, it's marked confirmed.

**Who is trapped?**
- Overnight inventory versus the prior settlement. When the whole overnight session traded on one side of settlement, the settlement line is marked **TRAP ACTIVE** and the day type shows TRAP.
- Late spike: the base of a breakout in the last 30 minutes of RTH (14:30-15:00 CT on ES, 12:00-12:30 on GC).

**What is unfinished?**
- Naked POCs (daily, weekly, monthly), removed once price trades through them.
- Single prints from a 30-minute TPO profile of RTH, with tails filtered out.
- Poor highs and lows: a session extreme with two or more TPO periods at the same price.

**Which reference prices matter?**
- Overnight high and low (removed at the close by default: 15:00 CT on ES, 12:30 on GC, 13:30 on CL), previous day, week and month high and low, the weekly open (Sunday Globex) and the RTH open (**Show RTH Open**, a line from the market's own open).

**Dashboard** (top right by default): session, day type, pivot bias (price versus your pasted pivot), overnight inventory, open location, daily ATR and ATR used, and 80% Rule status. The header shows **Tatanka AMT** and the version.

### What TradingView can't do

The TradingView Toolkit follows the NinjaTrader one where Pine allows it. These parts are NinjaTrader-only:

- **Profiles from every trade.** On TradingView the prior day's value (pdPOC, pdVAH, pdVAL and the 80% Rule) and the current Session and Weekly profile come from 1-minute bars. NinjaTrader builds them from every trade (tick data). On a fast NQ day the two POCs can sit 20 points or more apart.
- **Levels file or link.** Pine can't read files or web links, so the Patreon levels link and the `{root}` levels file work on NinjaTrader only. On TradingView you paste the levels, and re-create the alert after each paste.
- **Discord alerts on any plan.** NinjaTrader posts alerts to Discord itself. On TradingView they go through the alert's webhook, which needs a paid plan: see [Alerts in Discord](#alerts-in-discord). App, pop-up, sound and email notifications work on every plan.
- **Any number of alerts in a burst.** TradingView stops an alert that triggers more than 15 times in 3 minutes. NinjaTrader keeps sending. The storm cap can keep a TradingView alert under that: see [Alerts](#5-alerts).
- **Spacing Discord posts.** NinjaTrader spaces its Discord posts out. TradingView sends each alert the moment it fires, and Pine can't delay one, so in a burst Discord can turn some away: see [Alerts in Discord](#alerts-in-discord).
- **Unlimited drawings.** TradingView allows 500 lines, 500 boxes and 500 labels per script and removes the oldest first.

## 4. Daily levels

1. Double-click the Toolkit on the chart (or click its gear icon) to open the settings.
2. Under **2. Daily Levels**, paste into **Paste Levels Here**:

```
2026-10-05, 7745.25, 7758.25, 7772.00, 7786.50, 7801.25, 7818.00, 7730.25, 7718.25, 7707.25, 7690.50, 7672.75
```

3. Click **OK**.

The line is the date, the pivot, then any prices. Prices above the pivot are drawn as resistance (R1 nearest) and prices below it as support (S1 nearest). The three-line block (`Pivot Level:` / `Resistance Levels:` / `Support Levels:`) also works; if both are pasted, the one-line version wins. Write prices without thousands separators.

The Toolkit checks the paste as NinjaTrader does (v1.2.4), with the same messages. It rejects:

- a price that isn't a number, such as `7745.25x`, or an empty one after a trailing comma.
- a price more than 20% from the pivot. A thousands separator splits 7,745.25 into two prices, 7 and 745.25.
- a `Pivot Level:` line with more than one price (a comma in it).
- two paste lines.
- a price equal to the pivot, or a paste line with no price above or no price below the pivot.
- more than 50 prices on one side of the pivot, or in one `Resistance Levels:` or `Support Levels:` line.
- a three-line block that is missing a line or has one twice.
- a `Date:` line that isn't a date, two of them, or one that differs from the paste line's date.
- two `Symbol:` lines, or one for another market (a micro reads its parent's).
- a pivot more than 20% from the chart price: these look like another symbol's levels.
- text with no levels in it ("No levels found").

Titles, notes, lines starting with `#` and If/Then rows are skipped, so a whole copied Discord message works. Rejected levels draw nothing and fire no alerts, and PIVOT on the dashboard shows "---". The reason shows at the bottom of the chart. Levels dated before the chart's trading date show **STALE LEVELS** there instead. From 17:00 CT the chart's trading date is the next day's. A date after the chart's is fine: the 4:45 PM publish carries the next trading date.

There is no levels file or link on TradingView: paste the levels each day.

Each level gets a zone (sized by daily ATR or by ticks) and flips color once price passes through it by the Flip ATR Buffer.

Tatanka Trading's daily ML levels for ES, NQ, CL and GC come in exactly this one-line format with the $20/month Patreon, together with the Globex levels after the close and the afternoon review plans. See [tatankatrading.com](https://tatankatrading.com).

## 5. Alerts

1. Turn on the alerts you want in the Toolkit's settings (each section has its own alert switches; level alerts are under **2. Daily Levels → Enable Level Alerts**).
2. Open **Create Alert** (`Alt + A`).
3. **Condition:** Tatanka AMT, then **Any alert() function call**.
4. Pick how you want to be notified and click **Create**.

One TradingView alert covers every alert you switched on in the Toolkit. As on NinjaTrader (v1.2.4):

- Each event is its own alert, such as "RES1 Cross Up @ 7758.25" or "PIVOT Cross Down @ 7745.25". A bar that moves through RES1 and RES2 sends two.
- Crosses and Zone Entry compare each price update with the one before it. Price that crosses a level and comes back inside one bar sends both crosses.
- Each event alerts at most once a bar, and only on live data.
- An alert storm cap limits how many fire in a rolling window (30 per 60 minutes by default). Each alert counts once.
- TradingView stops an alert that triggers more than 15 times in 3 minutes, and nothing more arrives until you restart it. NinjaTrader has no such limit. A busy open can get there, for example with Level Alert Mode on *Both* and the RTH VWAP, the Developing POC and PIVOT a few ticks apart. To rule it out, leave the storm cap on, set **Max Alerts per Window** to 10 (7 on a seconds chart) and **Window (minutes)** to 5, or to your bar size if longer, then re-create the alert. The cap's warnings count as alerts too, so these stay under 15.

**18. Alerts → Level Alert Mode** (v1.2.4): *Cross* (the default, as before), *Zone Entry* or *Both*. Zone Entry fires when price moves from outside a band around a level to inside it, for example "IBH Zone Entry @ 6812.25 (±1.00)". It covers every level-cross alert: IB, OVN, RTH VWAP, the prior day's, week's and month's highs and lows, the Weekly Open, the pd and pm value, the Developing POC, VAH and VAL, and the daily levels.

- **Structure Alert Zone Half-Width (ticks):** the band on each side of a structural level, 4 ticks by default.
- The daily levels use their own zone (**2. Daily Levels → Zone Size Mode**).
- A level is compared with the update before, so it gives no alert at the first live update, when it first appears (such as the IB as it completes), when its alert switches on, or when a fixed level changes price. The RTH VWAP and the Developing POC, VAH and VAL are compared as they move.
- Touch, inventory and 80% Rule alerts keep their own behavior. The 80% Rule alerts when its bar closes.

**Important:** a TradingView alert keeps the settings, including the pasted levels, from the moment you created it. After pasting new levels, or changing Level Alert Mode, the half-width, Use Instrument Hours or Alert Message Format, delete the alert and create it again. Every other Toolkit alert updates on its own.

The free TradingView plan limits how many alerts you can have active at once.

### Alerts in Discord

NinjaTrader posts alerts to a Discord channel itself. On TradingView, the alert's webhook posts them. Webhooks need a paid TradingView plan and two-factor authentication on your TradingView account.

1. In your Discord server: **Server Settings → Integrations → Webhooks → New Webhook**, pick the channel, **Copy Webhook URL**.
2. In the Toolkit: **18. Alerts → Alert Message Format** → *Discord JSON*.
3. Create the alert as above. Under **Notifications**, turn on **Webhook URL** and paste the Discord URL.
4. Turn on Discord push notifications for that channel on your phone.

Each alert then posts the message NinjaTrader posts, with TradingView's symbol name, for example `[ES1!] IBH Cross Up @ 6812.25 | close 6812.50 | 2026-11-13 09:45:00 CT`. TradingView sends a message that is valid JSON as JSON, which is what Discord needs, so leave the format on *Plain text* for alerts without a Discord webhook. Mentions are off, so no alert pings anyone. The alert's other notifications (app, pop-up, email) show the JSON text.

TradingView sends each alert the moment it fires. NinjaTrader spaces its posts at least half a second apart and tries once more when Discord asks it to wait. When more than about 5 alerts fire within 2 seconds, for example price moving through the RTH VWAP and the Developing POC with Level Alert Mode on *Both*, Discord can turn some away. They still show in TradingView's alert log and its other notifications.

## 6. Settings map

| Group | What's in it |
| --- | --- |
| 1. Global Settings | Profile Row Scale, tick size, Force on Top, hide all labels, price-axis tags, session-time warning, Use Instrument Hours |
| 2. Daily Levels | Paste box, lines, zones, labels, level alerts |
| 3. Previous Day High/Low/Open | pdHigh, pdLow, pdOpen |
| 4. Previous Day Value & 80% Rule | pdPOC, pdVAH, pdVAL, 80% Rule fill and alerts |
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
| 18. Alerts | Alert storm cap, Level Alert Mode, Structure Alert Zone Half-Width, Alert Message Format |

**Profile Row Scale** (Global Settings) is set to *Auto*: it sizes profile rows, naked POC bins and single-print blocks to the symbol's price, so NQ gets larger rows than ES without a separate mode. Pick a fixed scale (1x–100x) if a symbol loads slowly.

## 7. Updates

TradingView delivers updates to published scripts; there's nothing to download. The version shows in the dashboard header. If it still shows the old version after reloading the page, remove the Toolkit from the chart and add it again from Favorites.

- A chart that already has the Toolkit keeps its saved settings. New settings start at their defaults (**Use Instrument Hours** on, **Level Alert Mode** Cross, **Alert Message Format** Plain text).
- Alerts created before an update keep running the old version. Delete them and create them again.

## Troubleshooting

| Problem | Fix |
| --- | --- |
| Script times out or loads slowly | Set **Profile Row Scale** higher (for example 10x), or pick a shorter profile period. |
| Red warning about session times | A session input was changed. Reset it to the default (right-click the input or use **Defaults → Reset settings**). Use the chart's time zone for local time instead. |
| Levels don't draw | Check the line format: date first, then prices, comma-separated, no thousands separators. If the paste was rejected, the reason shows at the bottom of the chart. |
| STALE LEVELS at the bottom of the chart | The pasted date is before the chart's trading date. Paste today's line. |
| IB, pd lines or settle at odd times on GC or CL | Leave the session fields at their defaults with **Use Instrument Hours** on. A field typed in the market's own hours (0720-1230 on GC) moves again: retype it in ES's hours. On 15- or 30-minute GC bars the IB starts at 07:30: use 5- or 10-minute bars. |
| Older lines or labels disappear | TradingView allows 500 lines, 500 boxes and 500 labels per script and removes the oldest first. Turn off sections you don't use. |
| Profiles look shifted around a contract roll | On continuous symbols (ES1!), profiles switch to the new front contract once it out-trades the old one. During a roll week, TradingView's continuous symbol can still follow the expiring contract. |
| A naked POC or other level sits where price never traded (for example above the all-time high) | B-ADJ is on, so levels from before a roll are back-adjusted. Turn B-ADJ off (bottom-right corner of the chart) to use the prices that actually traded. |
| Level alerts fire on yesterday's levels | Delete the alert and create it again after pasting new levels. |
| Nothing reaches Discord | Set **18. Alerts → Alert Message Format** to *Discord JSON*, then delete the alert and create it again with the Discord webhook URL under Notifications. Webhooks need a paid TradingView plan and two-factor authentication. |
| "Too many indicators" | The free plan limits how many indicators fit on one chart. Remove one, or use a second chart. |

## 9. The other free Tatanka indicators

Also free and open source on TradingView and NinjaTrader:

- [TPO Profile](https://tatankatrading.com/tv/tpo)
- [If/Then](https://tatankatrading.com/tv/ifthen): paste the afternoon review's if/then block and it shows the bias for the zone price is in.
- [1hr 21 EMA](https://tatankatrading.com/tv/21ema)
- [Gap Analysis](https://www.tradingview.com/script/ZrLxeLZK-Gap-Analysis/): each RTH opening gap, shaded until price fills it.

Setup for all four is in the [other indicators guide](Other-Indicators-Guide.md). TPO Profile and Gap Analysis have **Use Instrument Hours** on TradingView too (v1.1.0, futures only).

All of them are listed at [tatankatrading.com/indicators](https://tatankatrading.com/indicators/).

## License

Open source under the [Mozilla Public License 2.0](../LICENSE). Copyright (c) 2026 Tatanka Trading LLC.

*Trading futures involves substantial risk of loss. The Toolkit is an analysis tool. It gives no buy/sell signals and no trade recommendations.*
