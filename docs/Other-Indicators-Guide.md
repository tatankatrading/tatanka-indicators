<p align="center"><img src="../assets/logo.png" width="72" alt="Tatanka Trading logo"></p>

# TPO Profile, If/Then, 1hr 21 EMA, Gap Analysis, Level Lines and Volume Profiles: Guide

Version 1.0.0 · [Tatanka Trading](https://tatankatrading.com) · Free and open source (MPL 2.0)

Free indicators that sit beside the [Tatanka AMT Toolkit](NinjaTrader-Guide.md). TPO Profile, If/Then, 1hr 21 EMA and Gap Analysis are on NinjaTrader 8 and TradingView; Level Lines and the three volume profiles are NinjaTrader 8 only.

| Indicator | TradingView script | NinjaTrader download | NinjaTrader name |
| --- | --- | --- | --- |
| TPO Profile | [TPO Profile](https://tatankatrading.com/tv/tpo) | [TatankaTPO_NT8.zip](https://tatankatrading.com/nt/tpo) | TPO Profile |
| If/Then | [If/Then Bias Table](https://tatankatrading.com/tv/ifthen) | [TatankaIfThen_NT8.zip](https://tatankatrading.com/nt/ifthen) | If/Then Bias Table |
| 1hr 21 EMA | [HTF EMA (1H 21 by default)](https://tatankatrading.com/tv/21ema) | [Tatanka21EMA_NT8.zip](https://tatankatrading.com/nt/21ema) | HTF EMA (1H 21 by default) |
| [Gap Analysis](#gap-analysis) | [Gap Analysis](https://www.tradingview.com/script/ZrLxeLZK-Gap-Analysis/) | [TatankaGapAnalysis_NT8.zip](https://github.com/TatankaTrading/tatanka-indicators/releases/latest/download/TatankaGapAnalysis_NT8.zip) | Tatanka Gap Analysis |
| Level Lines | NinjaTrader only | [TatankaLevelLines_NT8.zip](https://github.com/TatankaTrading/tatanka-indicators/releases/latest/download/TatankaLevelLines_NT8.zip) | Level Lines |
| [Session Volume Profile](#session-volume-profile) | NinjaTrader only | [TatankaSessionVolumeProfile_NT8.zip](https://github.com/TatankaTrading/tatanka-indicators/releases/latest/download/TatankaSessionVolumeProfile_NT8.zip) | TatankaSessionVolumeProfile |
| [Periodic Volume Profile](#periodic-volume-profile) | NinjaTrader only | [TatankaPeriodicVolumeProfile_NT8.zip](https://github.com/TatankaTrading/tatanka-indicators/releases/latest/download/TatankaPeriodicVolumeProfile_NT8.zip) | TatankaPeriodicVolumeProfile |
| [Auto Anchored Volume Profile](#auto-anchored-volume-profile) | NinjaTrader only | [TatankaAutoAnchoredVolumeProfile_NT8.zip](https://github.com/TatankaTrading/tatanka-indicators/releases/latest/download/TatankaAutoAnchoredVolumeProfile_NT8.zip) | TatankaAutoAnchoredVolumeProfile |

The AMT Toolkit, TPO Profile, If/Then and 1hr 21 EMA also come in one zip: [TatankaAll_NT8.zip](https://tatankatrading.com/nt/all). Gap Analysis, Level Lines and the volume profiles are separate downloads.

## Install

**TradingView:** open the script page, click **Add to favorites**, then on your chart open **Indicators → Favorites** and click the script.

**NinjaTrader 8:** download the zip (don't unzip it), then **Tools → Import → NinjaScript Add-On** and pick the zip. Add the indicator from the chart's **Indicators** window.

## Each market's own hours

TPO Profile, Gap Analysis and the Session Volume Profile have the AMT Toolkit's **Use Instrument Hours** setting on NinjaTrader (since v1.1.0 of each). TPO Profile and Gap Analysis have it on TradingView too (v1.1.0), on futures only. It is on by default. Their session times are written for ES's regular hours, 08:30-15:00 CT. On another market they move to that market's own regular hours. A time nearer the open moves with the open. A time nearer the close moves with the close. A time before 07:00 or from 16:00 (the overnight) stays.

| Indicator | Setting | What moves |
| --- | --- | --- |
| TPO Profile | **Session → Use Instrument Hours** | **Session Time**, in your chart's time zone (NinjaTrader) or the script's **Timezone** setting (TradingView) |
| Gap Analysis | **01. Gap Settings → Use Instrument Hours** (NinjaTrader), **Gap Settings → Use Instrument Hours** (TradingView) | **RTH start** and **RTH end** (the two ends of **RTH Session** on TradingView), each on its own |
| Session Volume Profile | **01. Session → Use Instrument Hours** (NinjaTrader only) | **Session start** and **Session end**, in the Session time zone |

The hours are the AMT Toolkit's. The full table is in the AMT guide: [Each market's own hours](NinjaTrader-Guide.md#each-markets-own-hours-v124). On gold (GC, MGC) 08:30-15:00 runs 07:20-12:30. On crude (CL, MCL) it runs 08:00-13:30. On silver (SI) it runs 07:25-12:25. ES, NQ, YM and RTY keep 08:30-15:00, so nothing changes there. Micros use their parent's hours. A market not in the table keeps ES's hours.

- In Central time, leave the session times at their defaults. They stay written in ES's hours, and the indicator moves them for you. In another time zone (TPO Profile's chart time zone, or its **Timezone** setting on TradingView, and the Session Volume Profile's Session time zone), type ES's hours in that zone, 09:30-16:00 on Eastern (0930-1600 in TPO Profile), and the indicator moves them: on GC that runs 08:20-13:30 (07:20-12:30 CT). Gap Analysis' RTH times are always in Chicago time, on both platforms, so leave them at their defaults in any zone.
- A time you typed in the market's own hours moves again: 0720-1230 on GC becomes 0610-1000. Retype it in ES's hours (0830-1500, the default), or turn the setting off.
- A short window either side of 11:45 whose two ends would meet or cross moves as a whole in TPO Profile and the Session Volume Profile, as in the AMT Toolkit: 11:00-12:00 is 10:30-11:30 on CL. Gap Analysis shows a message on the chart instead. Enter other times there, or turn the setting off.
- TPO Profile and Gap Analysis work on the chart's bars. Use a bar size the market's open and close fall on: 1, 5 or 10 minutes on GC, 1 or 5 on SI. The Session Volume Profile uses every tick, so any bar size works.
- On TradingView the setting moves the times on futures only. Stocks and other symbols keep them as typed.
- Turn **Use Instrument Hours** off to run every time as typed on every market, as before v1.1.0.

## TPO Profile

TPO (Market Profile) letters for each 30-minute period of the session, with the POC, the value area and a heatmap gradient from the open to the close. Recent days get full letter detail; older days get an outline.

Settings worth knowing:

- **Session Time / Filter by Time (RTH Only):** the session the profile is built from. On NinjaTrader this is in your **chart's time zone** (0830-1500 is RTH for Central time; use 0930-1600 for Eastern). On TradingView it is in the script's **Timezone** setting: Chicago (the default), New York, UTC or London. A bar belongs to the session by its close time: on a 1-minute chart the 08:30-08:31 bar is the first and the 14:59-15:00 bar the last. With Filter by Time off, each of the chart's trading sessions gets one profile (17:00-16:00 CT on CME futures).
- **Use Instrument Hours** (v1.1.0 on NinjaTrader and TradingView): on by default. Session Time moves to the chart's market: 0830-1500 runs 0720-1230 on GC and 0800-1330 on CL. Session Time stays in its time zone (your chart's on NinjaTrader, the **Timezone** setting on TradingView), and it moves in any zone. On Eastern time type ES's hours as 0930-1600: on GC that runs 0820-1330 (07:20-12:30 CT). On NinjaTrader the chart label shows the session it uses. On TradingView it moves futures only. See [Each market's own hours](#each-markets-own-hours).
- **Block Size (Minutes):** 30 by default, one letter per block, from 5 to 240. Letters count from the session open.
- **Auto Row Height / Target Rows Per Day:** sizes each day's rows from the last closed day's daily ATR, so ES and NQ both look right without changing settings. Each day keeps its own row height. Turn Auto off to set **Row Height (Ticks, Manual)**, whole ticks from 1 to 100.
- **Days with Letter Detail / Max Polyline Days:** how many days get letters (3 by default) and how many get outlines. Lower them if the chart is slow.
- **Show Value Area, Extend POC Through Next RTH Session, Show Developing:** the value area lines, carrying the POC into the next session, and the live session's profile. All three are off by default. A bar counts once it has closed, so the live profile doesn't show the bar still forming.

**On TradingView** (v1.1.0) the profile follows NinjaTrader's v1.1.0: the same rows, sessions, letters, defaults and colors. What differs:

- TradingView draws at most 500 boxes. The developing day is drawn first, then the letter days, newest first. A day whose boxes don't fit is drawn as an outline instead, and so are the older days, even with **Show Polyline Outlines** off. A developing day that needs more than 500 boxes is always an outline. That is likely with Filter by Time off and Show Developing on, a small Block Size or many Target Rows. NinjaTrader draws them all in letters.
- Auto Row Height reads the symbol's whole daily history, so the ATR height applies from the chart's first bar. NinjaTrader reads only the loaded days and uses the manual height for its first 10. Row heights early in the chart can differ.
- A chart that already had the script keeps its saved settings, including the old defaults (Box Transparency 75, Show Developing on, 2 days with letters), until you change or reset them. A saved Row Height with a fraction (such as 2.5) or over 100 ticks, or a Block Size over 240 minutes, needs entering again.

## If/Then

Turns the afternoon review's if/then plan into a live table on the chart. Each band is a price range with its bias and plan; the band price is in right now is highlighted, and a line is drawn at each band's bottom (LO).

Paste the review's block into **If/Then block → Rows** (NinjaTrader opens a multi-line editor), one band per line, top band first:

```
BIAS|LO|HI|TEXT
```

- **LO / HI:** the band's bottom and top. `0` means no bottom; `9999999` means no top.
- **TEXT:** the plan for that band. A literal `\n` (backslash, n) starts a new line in the box. A `|` inside the text is kept as part of the text, and so are double spaces and empty lines.
- **BIAS:** the letter the afternoon review uses for that band; it sets the band's color.

Settings worth knowing:

- **Plot boundary lines on chart, Label boundary lines:** on by default. Each band's bottom gets a solid line, width 2, labeled with its price and plan (**Line label content** *Price + Text*).
- **Line/label color:** *Bias* (the default) colors each line by its band's bias; *Position* colors it by where it sits versus price (above = resistance in red, below = support in green, within a daily-ATR band = neutral in yellow).
- **Plot ATR zones around lines / Zone ATR %:** shaded zones sized by daily ATR, 2% on each side by default. The daily ATR runs through the previous session, so it holds still all day.
- **Table position, Text size, Show table:** where the table sits and whether it shows. The table is off by default; the lines and labels carry the plan.

The TradingView and NinjaTrader versions have the same settings, defaults, parsing and table. Prices show at most two decimals. A chart that already had the TradingView script keeps its saved values.

The afternoon review's if/then blocks come with the $20/month Patreon, along with the daily ML levels. See [tatankatrading.com](https://tatankatrading.com).

## 1hr 21 EMA

The 21-period EMA from the 1-hour chart, drawn on any chart timeframe. Change **Source timeframe** and **EMA length** for a different higher-timeframe EMA.

**Mode:**

- **Live:** the developing 1-hour EMA: one EMA step from the last closed hour's EMA at the chart's price, so it moves with price.
- **Exact:** the EMA through the last closed hour. It steps once an hour, at the first chart bar after the hour closes, and holds still while the hour forms. A reload draws what you saw live.
- **Smooth:** an EMA on your chart's timeframe with a scaled length (21 x 12 = 252 on a 5-minute chart), so the line curves smoothly. It can drift slightly from the true 1-hour value. The default on both platforms.

Exact and Live work this way on a live chart since v1.0.1, on NinjaTrader and TradingView. In v1.0.0 they used the forming hour's EMA in realtime: Exact moved with every tick and drew differently after a reload, and Live counted the price twice. The TradingView version computes the EMA as NinjaTrader does, and rounds Smooth's length the same way (10 on a 2-hour chart).

## Gap Analysis

Finds the gap between one RTH session's close and the next RTH open, shades it, and tracks it until price fills it. The default session is 08:30–15:00 Chicago time. Another futures market uses its own hours (07:20-12:30 on GC, 08:00-13:30 on CL; see [Each market's own hours](#each-markets-own-hours)). On NinjaTrader it's labeled **Tatanka Gap Analysis**.

<p align="center"><img src="images/tradingview-gap-analysis.png" width="480" alt="Gap Analysis on a TradingView ES 10-minute chart: an unfilled gap up below price, two partly filled gaps down above it, and the gap table"></p>

What it draws:

- **Gap zone:** from the RTH open to the prior RTH close, green for a gap up and red for a gap down. As wicks reach into the zone it shrinks to the unfilled part, and the touched part turns gray. The deepest fill holds when price backs away. Unfilled zones extend right until they fill; filled gaps are hidden by default.
- **Fill target line:** a dashed line at the prior RTH close (**Show RTH Close Target Line** on TradingView).
- **Label** at each gap's start: direction, size in points and percent filled.
- **Table** for the latest gap: direction, gaps tracked, fill status, the fill target, bars since the gap (or bars it took to fill), and how many gaps in a row went the same direction. Three or more in a row shows **ELEVATED** on the EXHAUSTION row.
- **Alerts** when a new gap opens and when a gap fills completely.

**The fill target is the last RTH bar's close on your chart, not the exchange settlement price.** The first session loaded only supplies a close, so gaps start with the second.

**Chart setup (NinjaTrader):**

- A **Minute** or **Second** chart. 1 or 5 Minute lines up with 08:30 and 15:00; a bar that straddles either time can't show the exact open or close. Daily, Tick, Volume, Range and Renko charts show a message instead.
- An **ETH** Trading Hours template so overnight trading counts toward fills. An RTH-only chart still finds gaps but can't see overnight fills.
- Load as many days as you want gaps (**Data Series → Days to load**). Every loaded gap is tracked.

**Settings worth knowing (NinjaTrader):**

- **RTH start / RTH end (Chicago HHmmss):** `083000` and `150000` by default, in Chicago time whatever your chart's time zone, with daylight saving.
- **Use Instrument Hours** (v1.1.0): on by default. The RTH times move to the chart's market: a GC gap is the 07:20 open against the prior 12:30 close, a CL gap the 08:00 open against the prior 13:30 close. Each time moves on its own. Times that would meet or cross on a market (`110000` and `120000` on CL) show a message on the chart instead. Enter other times, or turn the setting off. Off: the times run as typed on every market, as in v1.0.0.
- **Minimum gap size (points):** 0 shows every gap.
- **Maximum visible gaps (0 = all):** 0 by default. A number shows only the newest gaps on screen; older gaps are still tracked.
- **Extend unfilled gaps right:** on by default. Off ends each zone at the next gap.
- **Shrink partially filled zones, Show partially filled area, Hide fully filled gaps:** all on by default.
- **Alert sound file:** a file in NinjaTrader's sounds folder (`Alert1.wav` by default), a full path to a `.wav`, or blank for a visual alert only.

**How fills are counted:**

- A gap up fills when a bar's low reaches the prior close; a gap down fills when a bar's high reaches it. Overnight bars count when the chart has them, and a move straight through the target counts as a full fill.
- Percent filled is the deepest wick into the zone. It never goes back down.
- Alerts fire on live data only; loading history doesn't replay them. NinjaTrader calculates **On price change** by default, so a live fill shows before the bar closes.
- Fill status reflects every bar loaded, so scrolling back doesn't rewind it. Use Playback to watch a gap fill.

**On TradingView** (v1.1.0) Gap Analysis follows NinjaTrader's v1.1.0: a bar is RTH by its close time, gaps are found on charts with no bars between RTH sessions, and the fill rules, table, labels, alerts and default colors are NinjaTrader's. It needs a minute or second chart too, and shows a message on others. What differs:

- The settings: **RTH Session** (Chicago time) in place of RTH start and end, **Min Gap Size (Points)**, **Maximum Gaps to Show** (0 = all), and **Use Instrument Hours** under **Gap Settings** (futures only). There is no sound file: create a TradingView alert with **Any alert() function call**. Alerts fire on live data only.
- **Maximum Gaps to Show** counts the gaps in view, so the script recalculates when you scroll or zoom. Labels show only when a gap's start is on screen.
- TradingView can draw at most 500 boxes. If the gaps in view need more, the oldest of them aren't drawn; every gap is still tracked. NinjaTrader has no drawing cap.
- A chart that already had the script keeps its saved settings, including the old defaults. **Min Gap Size** can no longer be negative: a saved negative value needs setting to 0.

## Level Lines

NinjaTrader 8 only. Labeled horizontal lines you type in: a range box plus any number of custom lines. Each label sits at the chart's right edge with its price, and labels stack instead of overlapping when two lines are close. Lines outside the visible price range aren't drawn, and they never stretch the chart's price scale.

**1. Range:** set **Range top** and **Range bottom** (0 = off). Optional midpoint line, labels and shading.

**2. Custom levels:** click the checkbox beside **Open large levels editor** to open a large, resizable text box with instructions and examples. Enter or paste levels, press **Enter** for a new line, and click **Save levels**. Then click **Apply** or **OK** in the indicator settings to update the chart. **Cancel** discards the edits. The checkbox resets because it opens the editor; it is not an on/off switch.

You can also enter a list directly in **Levels (comma / semicolon separated)**. The settings include an **Example (3 levels)** row.

**Separate different levels with commas, semicolons, or new lines.** Only the price is required.

Prices only (three levels):

```text
7845.75, 7830, 7810
```

Prices with labels (three levels):

```text
7845.75|VAH, 7830|POC, 7810|VAL
```

The same levels on separate lines:

```text
7845.75|VAH
7830|POC
7810|VAL
```

Semicolons work too: `7845.75|VAH; 7830|POC; 7810|VAL`.

**Within one level, separate its fields with `|` (pipe):**

```text
price|label|color|style|width
```

- Only the price is required. Omitted color, style, and width use **Default line**. For example, `7845.75|VAH||Dash|2` leaves the color at its default.
- **color:** a name (Orange, Magenta, Gray) or hex (#FF00FF).
- **style:** Solid, Dash, Dot, DashDot or DashDotDot.
- Use a period for decimals and no thousands separators: `7845.75`, not `7,845.75`. A comma starts another level.
- Do not put commas, semicolons, new lines, or pipes inside a label; they separate entries or fields.
- Clear the box to remove custom levels. Existing semicolon and newline lists still work.

Fully styled example (two levels):

```text
7845.75|CURRENT YEARLY VAH|Magenta|Solid|2, 7836.75|NAKED POC|Gray|Dash|1
```

The examples beneath the box are instructions, not prefilled levels.

**3. Labels:** font, price in the label, right or left edge, above or below the line, and a dark background box.

**4. Sharing between charts:** type your levels once and show them on every chart of the same contract.

1. On the chart where you type your levels, set **Sharing mode** to **Source** and enter the range and levels as usual.
2. Add Level Lines to each other chart of that contract and set **Sharing mode** to **Follow**. Follow charts draw the Source's lines, not their own.
3. To change the lines, edit the Source and click **Apply** or **OK**. Follow charts update right away.

- **Shared:** prices, labels, colors, line styles and widths, the range, its midpoint and shading. **Per chart:** label font, price in label, right or left edge, above or below the line, and label background.
- **Same contract month, micros included.** ES 12-26 and MES 12-26 share on any timeframe or bar type; ES 03-27 and ES ##-## don't. Pairs: ES/MES, NQ/MNQ, YM/MYM, RTY/M2K, CL/MCL, GC/MGC, SI/SIL, HG/MHG. When you roll, move the Source and its Follow charts to the new month together.
- **One Source per contract.** With two, Follow charts show the newest and fall back to the other if it goes away. Don't save Source as your Default template, or every new chart becomes a Source.
- A Follow chart ignores its own range and levels settings. For extra lines on one chart only, add a second Level Lines with Sharing mode **Off**.
- A Follow chart with no Source shows *Level Lines: waiting for Source on ES/MES 12-26*. Removing the Source or closing its chart sends its Follow charts back to waiting, or to another Source on that contract if one is running.
- Sharing works inside one NinjaTrader on one PC. Nothing goes over the internet.

## Session Volume Profile

NinjaTrader 8 only. A volume profile for a custom session window, built from every trade (tick data) and drawn from each session's right edge toward the left: gray volume outside the value area, pink inside it, pink VAH and VAL lines and a lavender POC. It's modeled on TradingView's Session Volume Profile HD. On the chart it's labeled **Tatanka SVP**.

<p align="center"><img src="images/ninjatrader-session-volume-profile.png" width="480" alt="Tatanka Session Volume Profile on a NinjaTrader ES 15-minute chart: each RTH session's profile drawn from its right edge, with POC, VAH and VAL"></p>

**Chart setup:**

- An intraday chart. 30 Minute with 5 days loaded is a good start; give the first tick download time to finish.
- Your data feed has to supply **historical tick data**. Tick Replay isn't needed. History the feed doesn't return isn't drawn, so a gap in the ticks leaves that session's profile partial.
- The chart's **Trading Hours** template has to cover the session window. Use an ETH template for a window outside RTH.

**Settings worth knowing:**

- **Session start / Session end (HH:mm):** 08:30–15:00 by default. The start minute is included and the end excluded. A start later than the end makes an overnight window; the same time for both makes a 24-hour window.
- **Session time zone:** *ExchangeTemplate* (default) uses the Trading Hours template's time zone. *Central* locks the window to Chicago time (with daylight saving) whatever the template says; *Eastern*, *Chart* and *UTC* are there too.
- **Use Instrument Hours** (v1.1.0): on by default. The window moves to the chart's market: 08:30-15:00 runs 07:20-12:30 on GC and 08:00-13:30 on CL. It stays in the **Session time zone**, and it moves in any zone. On *Eastern* type ES's hours as 09:30-16:00: on GC that runs 08:20-13:30 (07:20-12:30 CT). Each date's window moves at that date's offset from Central time, so it follows Chicago's daylight saving. On *UTC* 14:30-21:00 runs 13:20-18:30 on GC in Chicago's winter, and 13:20-21:00 in its summer (14:30-21:00 is 09:30-16:00 CT then). With *Chart* on London time 14:30-21:00 runs 13:20-18:30 on GC, and 13:20-21:00 in the weeks London's clocks and Chicago's don't line up (one in the autumn, two or three in the spring). The chart label shows the window it uses. Off: the window runs as typed on every market, as in v1.0.0. See [Each market's own hours](#each-markets-own-hours).
- **Placement:** *SessionRight* (default) gives each session its own profile at its right edge, 20% of the session's width (**Width**). *ChartRightLatest* shows only the latest session, pinned to the chart's right edge and sized to the visible chart; **Chart-right padding** sets the gap.
- **Ticks per row:** 1 by default. Raise it to group several ticks into each row.
- **Sessions to retain:** 20 by default. Days to load still limits how many can be drawn.
- **Extend POC / VAH / VAL to chart edge:** off by default.

Up and down volume come from tick direction: a trade above the previous price is up, below it is down, and an unchanged price keeps the last direction (a session's first trade counts as up). It isn't bid/ask aggressor data.

## Periodic Volume Profile

NinjaTrader 8 only. One volume profile per day, week, month or year (weekly by default), built from 1-minute data. The POC, VAH and VAL of each finished profile extend right until price touches them. It's modeled on TradingView's Periodic Volume Profile. On the chart it's labeled **Tatanka PVP**.

<p align="center"><img src="images/ninjatrader-periodic-volume-profile.png" width="480" alt="Tatanka Periodic Volume Profile on a NinjaTrader ES 15-minute chart: this week's profile, with last week's VAH, VAL and POC extended until price touched them"></p>

**Chart setup:** keep an intraday chart (30 or 60 Minute, say) whatever the period; a yearly profile doesn't need a yearly chart. Then load enough history in **Data Series → Days to load**:

| Period | Days to load |
| --- | --- |
| Daily | 10–20 |
| Weekly | 40–90 |
| Monthly | 120–400 |
| Yearly | Enough to reach back before January 1 of the first year you want |

**Settings worth knowing:**

- **Period / Period multiplier:** Monthly × 3 makes quarters. Yearly × 5 makes five-year profiles aligned to 2000, so 2026 falls in 2025–2029.
- **Volume:** *Total* (default), *UpDown* or *Delta*.
- **Rows layout / Row size:** *NumberOfRows* aims for 200 rows; rows are whole ticks, so the actual count can differ. *TicksPerRow* sets the ticks in each row instead.
- **Placement:** *Left* (default) draws each profile from its period's start, growing right. *Right* draws it from the period's end, growing left. *ChartRightLatest* pins only the latest profile to the chart's right edge. **Width** is 60% of the period.
- **Extend POC / VAH / VAL right, Extension behavior:** *UntilTouched* (default) stops each line at the first later bar whose range reaches it, checked on your chart's bars. *ToChartEdge* keeps it going to the chart's edge.
- **Profiles to retain:** 20. Raising it doesn't load more history; raise Days to load too.

Periods follow the trading date from the chart's Trading Hours template, so a Sunday evening futures session belongs to Monday. Weeks start on Monday. Daily, weekly and monthly groups restart on January 1, so a week spanning New Year is split in two.

## Auto Anchored Volume Profile

Version 1.1.0, NinjaTrader 8 only. One developing volume profile from a calendar anchor through the latest bar: the year to date by default. When the anchor rolls over, the profile starts fresh; old ones aren't kept. It's modeled on TradingView's Auto Anchored Volume Profile, with calendar anchors only (no highest-high, lowest-low, highest-volume, earnings, dividend or split anchors). On the chart it's labeled **Tatanka AAVP**.

<p align="center"><img src="images/ninjatrader-auto-anchored-volume-profile.png" width="480" alt="Tatanka Auto Anchored Volume Profile on a NinjaTrader ES daily chart: the 2026 year-to-date profile, with POC, VAH and VAL"></p>

**Chart setup:** an intraday chart or a **1 Day** chart (weekly, monthly and multi-day bars aren't supported). Either way the profile is built from 1-minute data, so load minute history from before the anchor's start: about 400 days covers the year to date if your data feed has it. A daily chart can show years of candles while the feed returns far less minute history, and the profile only uses the minutes it gets. Decade and Century anchors need more history than most feeds keep.

| Anchor period | Starts at |
| --- | --- |
| Session | Beginning of the latest trading day |
| Week | Monday of the current trading week (a week stays whole across New Year) |
| Month | First of the current month |
| Quarter | January, April, July or October 1 |
| Year (default) | January 1 |
| Decade / Century | Start of the current 10- or 100-year block (2020, 2000) |

"Current" goes by the latest bar loaded, not your computer's date, so Market Replay and older end dates anchor to their own period.

**Settings worth knowing:**

- **Placement:** *Left* (default) draws from the anchor, growing right; *Right* draws from the latest bar, growing left. **Width** is 30% of the anchored range.
- **Pin profile to visible chart edge:** on a close-up chart a yearly profile starts off-screen. Turn this on to draw it at the visible left or right edge (**Pinned edge padding** sets the gap). The calculation still starts at the anchor.
- **Volume / Rows layout / Row size:** the same as the Periodic Volume Profile (Total, about 200 rows).

On a 1 Day chart the profile spans the daily bars of its trading dates. A Session anchor fills one daily slot; pin it for a wider profile.

## How the volume profiles calculate

- **Volume at price:** the Session Volume Profile places every trade at its price. The Periodic and Auto Anchored profiles spread each 1-minute bar's volume evenly over the ticks from its low to its high (an estimate, not a trade-by-trade count) and count a minute as up when it closes at or above its open. The minute that's still forming is replaced as it updates, never counted twice.
- **POC:** the row with the most volume. On a tie it's the tied row nearest the middle of the profile's range, the lower one if equally close. When rows are wider than one tick, the POC is the row's middle price.
- **Value area (68% by default):** *TradingViewStyle* (default) starts at the POC, adds whichever neighboring row has more volume, and stops before a row would take the total past the target, so the value area can hold a little under 68%. *AtLeastTarget* adds that last row too.
- **Live values:** POC, VAH and VAL show as price markers on the price scale, in the chart label and in the Data Box. Developing POC and value-area paths aren't drawn.
- **Contract rolls:** the profiles use the prices your chart loads. Set **Tools → Options → Market Data** to *Merge non back adjusted* to keep volume at the prices that actually traded.
- **Versus TradingView:** expect small differences in POC, VAH and VAL. TradingView picks its source timeframe by chart and zoom; these always use ticks (Session) or 1-minute bars (Periodic, Auto Anchored). Data feeds, contract rolls, row boundaries and missing history differ too, so compare the same contract and the same session.

## Troubleshooting (NinjaTrader)

- **Import fails with compile errors:** usually another broken script on your PC, because NinjaTrader compiles every script together. Open **New → NinjaScript Editor**; the error list names the file.
- **Nothing drawn:** check the **Log** tab in the Control Center, and that the chart has enough days loaded (the 1hr 21 EMA needs at least a few days of history).
- **Volume profile shows "waiting for 1-minute history" or "no ticks in the custom session":** the history hasn't arrived yet, or the chart's Trading Hours or the session time zone leaves it out. Let the download finish, raise Days to load, and check Trading Hours.
- **"First loaded period may be incomplete" or "load history from before…" at the bottom of the chart:** the loaded history starts after the period or anchor began. Raise Days to load; volume your feed doesn't return can't be rebuilt. **Incomplete history notice** turns the message off.
- **Gap Analysis says "Use a Minute or Second chart":** switch the chart to Minute or Second bars. **"Waiting for a qualifying RTH gap"** in its table means fewer than two RTH sessions are loaded, or no gap met the minimum size.

## License

Open source under the [Mozilla Public License 2.0](../LICENSE). Copyright (c) 2026 Tatanka Trading LLC.

*Trading futures involves substantial risk of loss. These indicators are analysis tools, not trading advice.*
