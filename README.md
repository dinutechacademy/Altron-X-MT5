<p align="center">
  <img src="docs/cover-banner.jpg" alt="Altron-X MT5 — Automated AI Trading Bot" width="100%" />
</p>

<h1 align="center">Altron-X MT5</h1>

<p align="center">
  <strong>Automated AI-Powered Trading Bot for MetaTrader 5</strong><br />
  Powered by <strong>Gemini 4 Hydrogen</strong> Multimodal Chart Analysis, 14-Indicator Technical Confluence, Self-Learning Memory &amp; Multi-Layer Profit Protection
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Version-2.0.0-e61919?style=for-the-badge" alt="Version 2.0.0" />
  <img src="https://img.shields.io/badge/Platform-Windows%2010%2F11%20x64-0078D6?style=for-the-badge&logo=windows&logoColor=white" alt="Windows 10/11 x64" />
  <img src="https://img.shields.io/badge/Broker-MetaTrader%205-00c853?style=for-the-badge" alt="MetaTrader 5" />
  <img src="https://img.shields.io/badge/AI%20Engine-Gemini%204%20Hydrogen-a855f7?style=for-the-badge" alt="Gemini 4 Hydrogen" />
  <img src="https://img.shields.io/badge/Installer-32.56%20MB-00d4ff?style=for-the-badge" alt="Installer Size 32.56 MB" />
</p>

> [!WARNING]
> **Financial Risk Notice:** Trading Forex, Gold, Crypto, and CFDs involves substantial risk of loss. **Altron-X MT5 does not guarantee profits.** Always test thoroughly on a **MetaTrader 5 Demo Account** before risking real capital. You are solely responsible for all trading decisions and API usage costs.

---

## Table of Contents

- [Overview](#overview)
- [Key Features](#key-features)
- [How Altron-X MT5 Works](#how-altron-x-mt5-works)
- [System Requirements](#system-requirements)
- [Download & Installation](#download--installation)
- [Quick Start Guide](#quick-start-guide)
- [Dual Trading Profiles (Short vs Long)](#dual-trading-profiles-short-vs-long)
- [Gemini 4 Hydrogen AI & Self-Learning](#gemini-4-hydrogen-ai--self-learning)
- [Risk & Profit Protection](#risk--profit-protection)
- [Dashboard & Pages Guide](#dashboard--pages-guide)
- [Data Storage & Privacy](#data-storage--privacy)
- [Troubleshooting & FAQ](#troubleshooting--faq)
- [Building from Source (Optional)](#building-from-source-optional)
- [Contributors & Credits](#contributors--credits)
- [Disclaimer](#disclaimer)

---

## Overview

**Altron-X MT5** is a standalone Windows desktop automated trading application built for **MetaTrader 5 (MT5)**. It combines a **14-indicator quantitative analysis engine** with **Google Gemini 4 Hydrogen** (`gemini-4-hydrogen`) visual chart reading, adaptive **self-learning memory**, and real-time **position protection** — packaged into a single Windows installer with **no Python installation required**.

Everything is managed through a sleek dark-theme desktop interface with live signal tracking, Trade History filtering, open-position monitoring, and silent System Tray operation.

---

## Key Features

| Category | What You Get |
| :--- | :--- |
| **Gemini 4 Hydrogen AI Brain** | Sends a freshly rendered candlestick chart PNG (EMAs, Bollinger Bands, S/R levels, RSI subplot), the last 30 OHLCV candles, 14 technical indicators, Higher-Timeframe (HTF) context, and learned memory to `gemini-4-hydrogen` for structured `BUY` / `SELL` / `WAIT` decisions. |
| **Dual Trading Profiles** | Independent **Short (Quick Scalp)** (`M1`–`M15`) and **Long (Hold for Profit)** (`M20`–`H2`) profiles, each with its own **ON/OFF** switch, timeframe auto-adjustment, and MT5 Magic Number (`100001` / `200002`). |
| **Self-Learning Memory** | Automatically records closed trade outcomes (including manual profit closes), winning/losing candlestick & chart patterns, strategy effectiveness weights (`0.4`–`1.8`), market volatility/regime behavior, trading hours, and post-trade AI reflection lessons into `ai_memory.json`. |
| **Multi-Layer Protection** | Peak profit pullback lock (Short tight / Long wider), emergency profit-to-loss save, quick loss cut, breakeven SL move, trailing stop, max open positions, signal cooldown, and daily loss limit. |
| **14-Indicator Tech Engine** | EMA Fast/Slow, RSI, MACD, Bollinger Bands, ATR, ADX, Stochastic (`%K`/`%D`), VWAP, Momentum, CCI, Williams `%R`, candlestick patterns, Market Structure (HH/HL/LH/LL), Support/Resistance pivots, and RSI Divergence. |
| **Live Trade History** | Real-time updating history with **All Trades**, **Profit**, and **Loss** tabs, running totals, summary KPIs, and a 30-day **MT5 Broker History** loader. |
| **Zero-Setup Windows Installer** | Standalone x64 installer (`Altron-X-MT5-Setup-v2.0.0.exe`) bundles Python runtime, all dependencies, SSL certificates, and UI assets. Installs per-user without requiring admin rights. |
| **System Tray Operation** | Minimizing (or closing while trading is active) sends the bot quietly to the Windows system tray so monitoring and execution continue uninterrupted. |

---

## How Altron-X MT5 Works

```mermaid
flowchart LR
    MT5["MetaTrader 5 Terminal"] --> DATA["Fetch OHLCV Candles + HTF + Spread"]
    DATA --> TECH["14 Indicators + Patterns + S/R + Structure"]
    TECH --> CHART["Render Chart PNG + Build Market Telemetry"]
    MEM["Self-Learning Memory (ai_memory.json)"] --> AI["Gemini 4 Hydrogen Analysis"]
    CHART --> AI
    AI --> GATE{"Decision & Min Confidence Gate"}
    GATE -- "WAIT / Below Bar" --> SCAN["Keep Monitoring"]
    GATE -- "BUY / SELL" --> RISK["Cooldown + Max Pos + Lot Size + SL/TP"]
    RISK --> ORDER["Execute Order on MT5"]
    ORDER --> MON["2s Profit Protection Monitor"]
    MON --> CLOSE["Closed (Bot / SL/TP / Manual)"]
    CLOSE --> LEARN["Update Memory + AI Reflection Lesson"]
    LEARN --> MEM
```

Every analysis cycle follows these steps:

1. **Connect** — Connects to your local MetaTrader 5 terminal using the official MT5 Python API (auto-detecting the active terminal or using your configured path).
2. **Collect & Compute** — Downloads 300 candles on your active timeframe plus Higher-Timeframe (HTF) confirmation data and computes all 14 indicators, candlestick patterns, market structure, and Support/Resistance levels.
3. **Render & Analyze with AI** — When the AI engine is enabled, renders a dark candlestick chart image with overlays and sends it alongside the structured market telemetry and your bot's self-learning memory to **Gemini 4 Hydrogen**.
4. **Validate Execution Gate** — Enters a trade only when the verdict is `BUY` or `SELL`, confidence meets your configured **AI Min Confidence (%)** (default `85%`), optional **AI + Tech Confluence** agrees, cooldown has elapsed, daily loss limit is safe, and position limits allow it.
5. **Protect & Manage** — A background monitor checks every open bot position every **2 seconds** to enforce profit pullback lock, emergency save, quick loss cut, breakeven stop, and trailing stop.
6. **Learn & Adapt** — When a trade closes (by the bot, SL/TP, or manually), the bot reconciles the actual deal profit from MT5, updates win-rate statistics, and asks Gemini 4 Hydrogen in the background for a concise strategy/behavior lesson for future trades.

---

## System Requirements

- **OS:** Windows 10 or Windows 11 (64-bit)
- **Trading Terminal:** [MetaTrader 5](https://www.metatrader5.com/) installed locally and logged into a broker account (Demo recommended first)
- **MT5 Setting:** **Algo Trading** enabled (`Ctrl+E` in MetaTrader 5)
- **AI Key:** A Google Gemini API Key from [Google AI Studio](https://aistudio.google.com/) (required for Gemini 4 Hydrogen chart analysis; optional only if you switch the AI engine off and use Classic Technical Mode)
- **Internet:** Active connection for MT5 broker data and Gemini API requests
- **Disk Space:** ~150 MB free after installation (installer download is `32.56 MB`)

---

## Download & Installation

1. Open the **Releases** page of this repository and download **`Altron-X-MT5-Setup-v2.0.0.exe`**.

| Property | Value |
| :--- | :--- |
| **File Name** | `Altron-X-MT5-Setup-v2.0.0.exe` |
| **Version** | `v2.0.0` (Build `2026.11`) |
| **Architecture** | Windows 10/11 (64-bit) |
| **File Size** | `32.56 MB` (`34,140,438` bytes) |
| **SHA-256** | `A2788E9BFE7D77A8E37E21414338AC91E00C9DC3A5EF87D296F4D0D8F0644809` |

2. *(Recommended)* Verify the downloaded file's integrity in PowerShell:

   ```powershell
   Get-FileHash ".\Altron-X-MT5-Setup-v2.0.0.exe" -Algorithm SHA256
   ```

   Confirm the output matches `A2788E9BFE7D77A8E37E21414338AC91E00C9DC3A5EF87D296F4D0D8F0644809`.

3. Double-click **`Altron-X-MT5-Setup-v2.0.0.exe`** and follow the setup wizard.
   - Because this build is not yet code-signed with a paid EV certificate, **Windows SmartScreen** may show *"Windows protected your PC"*. Click **More info → Run anyway** if you trust the download source and verified the SHA-256 hash.
   - Admin privileges are **not** required (installs cleanly for the current Windows user, with an option to install for all users).
   - Tick **Create a desktop icon** if desired.
4. To uninstall later, open **Windows Settings → Apps → Installed apps → Altron-X MT5 → Uninstall**.

---

## Quick Start Guide

### Step 1 — Prepare MetaTrader 5
1. Open **MetaTrader 5** and log into your **Demo Account** (strongly recommended for initial testing).
2. Enable **Algo Trading** in the top MT5 toolbar (green play icon) or press **`Ctrl+E`**.
3. Ensure your target symbol (e.g., `EURUSD`, `GBPUSD`, `XAUUSD`) is visible in **Market Watch** (`Ctrl+M`).

### Step 2 — Get Your Gemini API Key
1. Visit [Google AI Studio](https://aistudio.google.com/) and sign in.
2. Create a new **Gemini API Key** and copy it. *(Keep your API key private — never share it publicly.)*

### Step 3 — Configure Altron-X MT5
1. Launch **Altron-X MT5** from the Desktop or Start Menu.
2. Click **Settings** in the sidebar.
3. Choose your trading profile (**Short (Quick Scalp)** or **Long (Hold for Profit)**) and make sure its **ON/OFF** switch is set to **ON**.
4. In **🤖 Gemini 4 Hydrogen — AI Chart Brain & API Key**:
   - Paste your key into **Gemini API Key**.
   - Click **⚡ Test Key** and verify you see `✅ Connected to gemini-4-hydrogen`.
   - Keep **AI Model** on `gemini-4-hydrogen` (default) or choose another supported Gemini 4 model.
5. In **🔗 MetaTrader 5 Connection**:
   - Leave **MT5 Terminal Path** blank to auto-detect your open MT5 terminal, **or** click **Browse** to select `terminal64.exe`.
   - Optionally enter your Login, Password, and Server if you want the bot to authenticate explicitly.
6. Set your **Symbol**, **Timeframe**, **Risk Per Trade (%)** (or **Fixed $ Amount**), **SL/TP**, and **Trading Schedule**.
7. Click **💾 Save Settings**. *(The profile currently selected when you save becomes the active trading profile; your Gemini API key and MT5 connection fields are shared across both Short and Long profiles.)*

### Step 4 — Start Trading
1. Return to **Dashboard** and click **▶ START BOT**.
2. Watch the sidebar **Bot Status** panel activate its live ECG animation and check the **Live Log** for:
   - `Connected: Account #...`
   - `[AI] gemini-4-hydrogen analyzing EURUSD ...`
   - `[AI] Verdict: BUY/SELL/WAIT | ...%`
3. Monitor trades in **Positions**, outcomes in **Trade History**, and learned memory in **Analysis**.

<details>
<summary><strong>සිංහල කෙටි මාර්ගෝපදේශය (Sinhala Quick Start Guide)</strong></summary>

1. **Altron-X-MT5-Setup-v2.0.0.exe** download කරලා install කරන්න. *(Windows SmartScreen alert එකක් ආවොත් **More info → Run anyway** click කරන්න. Python install කරන්න අවශ්‍ය නැහැ.)*
2. ඔයාගේ PC එකේ **MetaTrader 5** open කරලා **Demo Account** එකකට log වෙන්න. Toolbar එකේ **Algo Trading (`Ctrl+E`)** ON කරන්න.
3. [aistudio.google.com](https://aistudio.google.com/) එකෙන් ඔයාගේ **Gemini API Key** එකක් create කරගෙන copy කරගන්න.
4. **Altron-X MT5** open කරලා **Settings** tab එකට යන්න:
   - **Short (Quick Scalp)** හෝ **Long (Hold for Profit)** තෝරලා switch එක **ON** කරන්න.
   - **Gemini API Key** box එකට key එක paste කරලා **⚡ Test Key** click කරන්න (`✅ Connected to gemini-4-hydrogen` එනවද බලන්න).
   - **MT5 Terminal Path** හිස්ව තියන්න පුළුවන් (auto-detect වෙනවා) හෝ **Browse** කරලා `terminal64.exe` තෝරන්න.
   - **Symbol**, **Timeframe**, **Risk (%)**, **SL/TP** check කරලා **💾 Save Settings** click කරන්න.
5. **Dashboard** එකට ගිහින් **▶ START BOT** click කරන්න.
6. සැබෑ මුදල් දාන්න කලින් අනිවාර්යයෙන් **Demo Account** එකකින් test කරන්න.

</details>

---

## Dual Trading Profiles (Short vs Long)

Each profile saves independently to its own config file. Changing the **Timeframe** inside a profile automatically updates SL, TP, trailing stop, max loss cut, breakeven, check interval, and indicator periods to suit that timeframe.

| Setting | ⚡ Short (Quick Scalp) Default | 📈 Long (Hold for Profit) Default |
| :--- | :--- | :--- |
| **Supported Timeframes** | `M1`, `M2`, `M3`, `M4`, `M5`, `M6`, `M10`, `M12`, `M15` | `M20`, `M30`, `H1`, `H2` |
| **Default Timeframe** | `M1` | `M30` |
| **Magic Number** | `100001` | `200002` |
| **Style** | Fast scalping, tight profit lock | Patient swing/trend holding, wider stops |
| **Check Interval / AI Interval** | `3s` / `12s` | `15s` / `30s` |
| **Signal Cooldown** | `30s` | `120s` |
| **Stop Loss / Take Profit** | `10` / `20` pips | `25` / `75` pips |
| **Trailing Stop / Breakeven** | `5` / `5` pips | `15` / `12` pips |
| **Quick Loss Cut** | `12` pips | `30` pips |
| **Profit Protect Start / Lock** | `3` pips / `30%` pullback | `8` pips / `50%` lock |
| **Risk % / Max Daily Loss** | `0.5%` / `3.0%` | `1.0%` / `5.0%` |
| **Max Open Positions** | `2` | `2` |
| **EMA / RSI / MACD** | `5/13` · `RSI(7)` · `6/13/5` | `9/21` · `RSI(14)` · `12/26/9` |
| **Classic Tech Min Conf** | `50%` *(overrides apply in ultra mode)* | `65%` *(overrides apply in ultra mode)* |

> [!TIP]
> The bot trades **only the currently active profile** (whichever tab—Short or Long—was active when you clicked **Save Settings**), and only when that profile's **ON/OFF** switch is enabled.

---

## Gemini 4 Hydrogen AI & Self-Learning

### AI Settings Explained

| Setting | Default | Description |
| :--- | :--- | :--- |
| **AI Chart Trading Engine** | `ON` | Uses Gemini 4 Hydrogen for live chart decisions. Turn off only if you want Classic Technical-only analysis. |
| **Gemini API Key** | *(empty)* | Your personal key from Google AI Studio (stored locally only, masked in the UI with a Show/Hide button). |
| **AI Model** | `gemini-4-hydrogen` | Also supports `gemini-4-neon`, `gemini-4-carbon`, and `gemini-4-argon`. |
| **AI Decision Mode** | `AI Full Control` | **AI Full Control**: Gemini evaluates the chart and decides entries.<br>**AI + Tech Confluence**: Requires both Gemini AI and the quantitative technical bias to agree before entering. |
| **AI Thinking Level** | `auto` | `auto` uses `medium` for Short scalps and `high` for Long holds. Manual options: `low`, `medium`, `high`, `xhigh`. |
| **AI Min Confidence (%)** | `85` | Minimum AI confidence required before placing a trade (otherwise outputs `WAIT`). |
| **AI Check Interval (sec)** | `12` (Short) / `30` (Long) | Controls API rate usage; also checks immediately when a new candle opens (minimum 4s spacing). |
| **Visual Chart Analysis** | `ON` | Attaches a rendered 820×440 dark candlestick PNG with EMA Fast/Slow, Bollinger Bands, S/R lines, and RSI subplot. |
| **AI Dynamic SL / TP Sizing** | `ON` | Allows AI to adapt SL/TP to volatility, safely bounded between `0.5×` and `2.5×` your configured defaults (min `5p` SL / `10p` TP). |
| **Auto-Learn Memory** | `ON` | Continuously learns and persists trading intelligence in `ai_memory.json`. |

### What the Self-Learning Engine Learns

As the bot scans and trades, **`ai_memory.json`** builds an evolving performance profile that is fed directly back into Gemini 4 Hydrogen on future decisions:

- **Candlestick & Chart Patterns:** Win/loss counts and P&L per pattern, market regime, and mode.
- **Strategy Effectiveness Weights:** Dynamic weight (`0.4`–`1.8`) for each strategy based on real outcomes.
- **Market Behavior:** Rolling average ATR, ADX, spread (pips), and regime distribution per `Symbol + Timeframe`.
- **Trading Hour Statistics:** Performance tracked by hour of day (`00`–`23`).
- **Manual Profit-Taking Habits:** Tracks when you manually close winning bot trades (average exit pips & profit USD).
- **Post-Trade AI Reflection:** After a trade closes, a background call to Gemini extracts one actionable trading rule and one market-behavior observation.

> [!NOTE]
> The bot starts with a clean empty memory on every new installation. During **Cold Start** (0 closed trades learned), it is instructed to trade conservatively and wait for high-quality setups.

---

## Risk & Profit Protection

While the bot is running, a dedicated monitor thread inspects every open bot position (`100001` / `200002`) every **2 seconds**:

1. **Profit Pullback Protection:**
   - **Short Mode:** Closes if profit falls back **30%** from its peak (min `1.5` pips pullback) after reaching `profit_protect_pips`.
   - **Long Mode:** Closes based on your `profit_lock_percent` buffer (min `3.0` pips pullback) after reaching `profit_protect_pips`.
2. **Emergency Profit Save:** If a trade was profitably above `profit_protect_pips` and retraces down to `≤ 0.5` pips, the bot closes it to help prevent a winning trade from flipping into a loss.
3. **Quick Loss Cut:** Immediately closes if unrealized loss exceeds `-max_loss_pips`.
4. **Breakeven Stop:** Automatically moves Stop Loss to entry price once profit reaches `breakeven_pips`.
5. **Trailing Stop:** Continuously trails Stop Loss behind favorable price movement once profit exceeds `trailing_stop_pips`.
6. **Account Guards:** Enforces **Max Open Positions**, **Signal Cooldown**, **Trading Schedule** (hours & Mon–Fri checkboxes; weekends paused), and **Max Daily Loss (%)**.

---

## Dashboard & Pages Guide

| Page | Purpose |
| :--- | :--- |
| **📊 Dashboard** | **START BOT / STOP / Close All** controls, Account Banner (Login, Server, Balance, Equity, Margin, Free Margin, Profit, Leverage), KPI cards (Total Trades, Win Rate, Net Profit, Runtime), Last Analysis Signal with AI thesis strip, Win Rate summary, and color-coded **Live Log** (with **Clear** & **Auto Scroll**). |
| **⚙️ Settings** | Dual profile switcher & ON/OFF toggles, **Quick Settings**, **Gemini 4 Hydrogen AI Engine & API Key** (with **Show/Hide** & **Test Key**), MT5 Connection, Trade Amount (Risk % or Fixed $ or Manual Lot), Trading Settings, Risk Management, Strategy Parameters, Trading Schedule, and App Settings. |
| **📈 Positions** | Real-time table of open bot positions with Unrealized P&L summary pills and one-click manual **Close**. |
| **📋 Trade History** | Live-updating trade log with **All Trades / Profit / Loss** filter tabs, summary stat pills, running total footer, and a **Load from MT5** button for the last 30 days of broker deal history (filtered by your Short/Long Magic Numbers). |
| **🔬 Analysis** | Full **Gemini 4 Hydrogen** verdict card (Model, Thinking Level, Latency, Regime, Strategy, SL/TP, Behavior Note), **Self-Learning Memory** dashboard, Buy/Sell score pills, all 14 indicators, detected chart & candlestick patterns, Market Structure, RSI Divergence, and S/R levels. |
| **ℹ️ About** | Hero overview, workflow diagram, supported markets, feature highlights, and risk disclaimer. |

---

## Data Storage & Privacy

- **Installed App Location:** `%LOCALAPPDATA%\Programs\Altron-X MT5\` (or your chosen directory).
- **User Data Folder:** `%APPDATA%\Altron-X MT5\` *(accessible anytime from Start Menu → Altron-X MT5 → Open User Data Folder)*.
  - `config_short.json` / `config_long.json` / `config_meta.json` — your local settings & API key
  - `ai_memory.json` — your local self-learning trading memory
  - `altronx.log` — rotating application log (`5 MB × 3 backups`)
- **Clean Distribution:** The released installer contains **zero** pre-loaded broker accounts, passwords, API keys, logs, or trading memory.
- **What Is Sent to Gemini API:** Only when AI analysis is enabled, the bot sends the symbol, timeframe, trade mode, bid/ask/spread, default SL/TP bounds, open-position summary (symbol/direction/lot/PnL), recent 30 candles, calculated indicators, learned memory summary, and (if enabled) the rendered chart PNG. **Your MT5 login, password, and server name are never sent to Gemini.**

---

## Troubleshooting & FAQ

<details>
<summary><strong>1. Error 10027 / "AutoTrading is Disabled in MT5!"</strong></summary>

Open MetaTrader 5, click the **Algo Trading** button on the top toolbar (or press **`Ctrl+E`**) until it turns green, then resume the bot.
</details>

<details>
<summary><strong>2. "Gemini API Key Required" warning or bot won't place AI trades</strong></summary>

Go to **Settings → Gemini 4 Hydrogen — AI Chart Brain & API Key**, paste a valid key from [Google AI Studio](https://aistudio.google.com/), click **⚡ Test Key**, and then click **💾 Save Settings**. The bot intentionally blocks blind entries when AI mode is ON without a valid key.
</details>

<details>
<summary><strong>3. Rate Limit (429) errors in Live Log</strong></summary>

Increase **AI Check Interval (sec)** in **Settings** (e.g., `20`–`30` seconds for Short, `60` seconds for Long) or switch **AI Thinking Level** to `low` / `medium`.
</details>

<details>
<summary><strong>4. MT5 Connection Failed on Startup</strong></summary>

Make sure MetaTrader 5 is installed, open, and logged into your broker account. Leave **MT5 Terminal Path** blank to auto-detect, or click **Browse** to select your exact `terminal64.exe`.
</details>

<details>
<summary><strong>5. Order Error 10030 (Unsupported Filling Mode)</strong></summary>

Altron-X MT5 automatically detects your broker's filling mode (`FOK → IOC → RETURN`). If a broker still rejects a symbol, verify that the symbol allows algorithmic trading in MT5 symbol specifications.
</details>

<details>
<summary><strong>6. Bot is running but taking few or no trades</strong></summary>

That is normal under the high-confidence gate! Check **Live Log** and **Analysis**: the bot outputs `WAIT` whenever confidence is below **AI Min Confidence (%)** (default `85%`), when market conditions are choppy, or during cooldown. Lower the threshold only carefully on a Demo account. Also confirm the active profile's **ON/OFF** switch is **ON**.
</details>

<details>
<summary><strong>7. Windows SmartScreen shows "Windows protected your PC"</strong></summary>

This is expected for an unsigned indie Windows installer. Verify the SHA-256 hash matches the release notes, then click **More info → Run anyway**.
</details>

<details>
<summary><strong>8. First launch takes ~15–20 seconds</strong></summary>

On first cold launch, Windows Defender scans the extracted Python/NumPy/Pandas libraries. Subsequent launches are faster, and secondary tabs load lazily on demand.
</details>

---

## Building from Source (Optional)

If you are a developer and want to run from source or rebuild the installer:

```powershell
# 1. Install dependencies (Python 3.12 x64 recommended)
pip install -r requirements.txt

# 2. Launch from source
python AltronX_MT5.pyw

# 3. Rebuild standalone Windows installer (requires PyInstaller + Inno Setup 6)
powershell -ExecutionPolicy Bypass -File .\installer\build_installer.ps1
```

The compiled installer is output to `release\Altron-X-MT5-Setup-v2.0.0.exe`.

---

## Contributors & Credits

Special thanks to everyone who contributed to building **Altron-X MT5**:

| Contributor | Role | Details |
| :--- | :--- | :--- |
| **[@dinutechacademy](https://github.com/dinutechacademy)** | Creator & Maintainer | Project owner, trading logic direction, testing, branding & release management |
| **[![Antigravity](https://img.shields.io/badge/Antigravity-AI%20Pair%20Programmer-1a8cff?style=flat-square&logo=google&logoColor=white)](https://github.com/antigravity-google-bot)** | AI Development Contributor | Architecture, Gemini 4 Hydrogen integration, self-learning engine, UI redesign, Windows installer packaging & GitHub release setup |
| **[![Claude.ai](https://img.shields.io/badge/Claude.ai-AI%20Assistant-d97757?style=flat-square&logo=anthropic&logoColor=white)](https://github.com/claude)** | AI Development Contributor | AI coding, debugging & development assistance |

<sub>*AI contributors are credited through Git co-authorship and appear in this repository's Contributors sidebar: [@antigravity-google-bot](https://github.com/antigravity-google-bot) (Antigravity) and [@claude](https://github.com/claude) (Claude).*</sub>

---

## Disclaimer

**IMPORTANT:** Trading foreign exchange, CFDs, commodities, indices, and cryptocurrencies carries a high level of risk and may not be suitable for all investors. High leverage can work against you as well as for you.

Altron-X MT5 is an automated trading **tool** — it does **not** guarantee profits, accuracy, or capital preservation. Past performance (including AI self-learning statistics) does not guarantee future results. Always test thoroughly with a **DEMO account** before using real funds, never risk money you cannot afford to lose, and monitor your account and API usage regularly.

---

<p align="center">
  <strong>Altron-X MT5 v2.0.0</strong> — Built for intelligent, disciplined automated trading on MetaTrader 5.<br />
  <sub>© 2026 Altron-X | All Rights Reserved</sub>
</p>
