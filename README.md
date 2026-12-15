# Trading Vault Starter

An Obsidian trading journal. Calendar of green/red days, win rate and average win vs loss, rule-break flags (overtrading, sizing up, revenge trades), prop-account tracking (balance, distance to max loss, odds of passing), a "what if I followed my rules" report, cost vs payout, per-trade charts with entry/exit/stop, mood & sleep vs P&L, and shareable stat images for Discord.

More of what the dashboard does:

- **What if report** — replays your trades as if you'd followed your rules (stop after N losers, max N trades, stop at daily max loss or goal, skip the open, and more) and shows what each rule is worth on its own.
- **Business** — account costs, resets, activation and data fees against payouts received: business net, eval pass rate, cost per pass.
- **Pass / blow-up odds** — each active account's odds over the next 60 trading days at ½, 1, 1.5 and 2× size.
- **Candle charts + MAE / MFE** — drop 1-minute candle CSVs in `Trading/Candles` to see entry, exits and stop on a chart, plus MFE, MAE and exit efficiency.
- **News** — tag trades entered near high-impact releases and compare news days with other days.
- **Mindset** — P&L by mood, by sleep and by how well you followed your plan.
- **Share image** — one-click image of the stats for the current filters and date range, with an option to hide $ amounts.

It is free, it runs on your computer, and your trade files stay in your vault folder — unless you choose to share them with an AI agent or a cloud sync.

**Vault built by CMNEY.** Community: [ZanshinFlow Discord](https://discord.gg/je8FxF8Cr5).

## Download

Grab the zip from the [latest release](../../releases/latest) — `Trading_Vault_Starter.zip`.

## What is inside

- Dataview is already bundled and enabled — the dashboard runs out of the box.
- `CLAUDE.md` and `AGENTS.md` at the vault root tell an AI agent (Claudian, Claude Code, OpenCode, Codex) where every note goes and how to name it.
- `Trading/Dashboard/tz/config.json` holds the account, time zone and rule settings (`timezone`, `disabledRules`, `fileKeys`).
- `Trading/Templates/` holds the thesis, trades, recap, weekly and goals templates.
- `Trading/Candles/` is where 1-minute candle exports go for the trade charts.
- Notes are named by date (`2026-12-15 Thesis`, `2026-12-15 Recap`) so one day stays together.

## Install

1. Install [Obsidian](https://obsidian.md/) (free).
2. Extract the zip and put the `Trading Vault Starter` folder in your Documents.
3. Open Obsidian → **Open folder as vault** → pick that folder.
4. **Trust author and enable plugins**, then turn on Dataview if it is off and press `Ctrl+R`.
5. Open `Trading/Dashboard/00 Dashboard`.

If the dashboard shows grey code instead of the journal: Settings → Community plugins → turn on Dataview → `Ctrl+R`.

## Want an AI agent to run it for you

The vault ships `CLAUDE.md` and `AGENTS.md` at its root, so Claudian (Claude inside Obsidian), Claude Code, OpenCode or Codex already know where every note goes and what the fills CSV must look like. Just tell the agent what happened in plain words, or hand it screenshots and your trade log.

A one-shot setup prompt that installs Obsidian, this vault, the dashboard plugins and an agent inside the vault — then configures the account — is available from the vault's maintainer. Paste it into Claude Code, Codex, or OpenCode.
