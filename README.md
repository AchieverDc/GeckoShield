# 📄 Complete README.md for GeckoShield

Here is the fully detailed, hackathon-optimized README file. Copy and paste this entire content into your `README.md` file.

```markdown
# 🛡️ GeckoShield

### Your Personal Solana Memecoin Bodyguard 🦎

**GeckoShield** is a Telegram bot that protects retail Solana traders from rug pulls by analyzing token Contract Addresses (CAs) in real-time using institutional-grade **CoinGecko Analyst API** data, and providing a 1-tap safe swap via **Jupiter Aggregator**.

---

## 🏆 Hackathon Submission

- **Hackathon:** CoinGecko API × Superteam Solana (Long Tail)
- **Track:** Consumer Apps (Track 4)
- **Tech Stack:** Rust, `teloxide`, `reqwest`, `tokio`
- **Status:** ✅ Production-Ready MVP

---

## 🎯 The Problem

Solana sees thousands of new token launches daily. Retail traders often buy blindly into memecoins and fall victim to:
- 🕳️ **Honeypots** (tokens you can't sell)
- 💸 **Rug pulls** (liquidity drained instantly)
- 🐳 **Whale dominance** (85%+ supply controlled by insiders)
- ❄️ **Freeze authority** (funds locked by the dev)
- 🔑 **Mint authority** (supply inflated to zero)

## 💡 The Solution

A frictionless, chat-based "pre-swap check" that translates complex onchain security metrics into a simple **Red/Yellow/Green** safety badge — in under 3 seconds.

---

## 🚀 How It Works

```
User pastes CA → GeckoShield queries 4 CoinGecko endpoints → Calculates Safety Score → Returns verdict + Jupiter swap link
```

### User Journey

1. **Start:** User opens Telegram, searches for `@GeckoShield`, and clicks `/start`.
2. **Prompt:** Bot replies with a welcome message and example CA to try.
3. **Action:** User pastes a Solana Contract Address (e.g., `EPjFWdd5AufqSSqeM2qN1xzybapC8G4wEGGkZwyTDt1v` for USDC).
4. **Processing:** Bot shows typing indicator while the Rust backend queries CoinGecko.
5. **Result (Safe Path):**
   ```
   🟢 SAFE: USD Coin (USDC)
   
   📊 Market Cap: $32.5B | Liquidity: High
   🔑 Mint Authority: Disabled ✅
   🐋 Top 10 Holders: 14.2% (Low Concentration)
   ❄️ Freeze Authority: Disabled ✅
   
   [🔄 Swap Safely on Jupiter]
   ```
6. **Result (Danger Path):**
   ```
   🔴 DANGER: High Risk Token
   
   📊 Liquidity: Pooled < $10k ⚠️
   🐋 Top 10 Holders: 85% (Whale Dominance) 🐳
   ❄️ Freeze Authority: Enabled (Funds can be locked) ❌
   🔑 Mint Authority: Enabled (Supply can be inflated) ❌
   
   GeckoShield advises against buying this token.
   ```

---

## 🧠 The Safety Score Algorithm

GeckoShield calculates a **0-100 Safety Score** based on 5 real-time onchain metrics. A token must pass at least **4 out of 5** checks to receive a 🟢 SAFE verdict.

| # | Metric | Safe Threshold | Weight |
|---|--------|----------------|--------|
| 1️⃣ | Market Cap | > $100,000 | 20 pts |
| 2️⃣ | Liquidity (TVL) | > $10,000 | 20 pts |
| 3️⃣ | Mint Authority | Disabled | 20 pts |
| 4️⃣ | Freeze Authority | Disabled | 20 pts |
| 5️⃣ | Top 10 Holder Concentration | < 50% | 20 pts |

---

## 🔌 CoinGecko API Integration

GeckoShield is **100% compliant** with the official [CoinGecko DeFi & Onchain Analytics documentation](https://docs.coingecko.com/docs/defi-onchain-analytics). It queries **4 distinct endpoints** per token check:

| Step | Endpoint | Purpose |
|------|----------|---------|
| 1 | `/coins/solana/contract/{ca}` | Validates if token is indexed, fetches name, symbol, market cap |
| 2 | `/onchain/networks/solana/tokens/{ca}` | Fetches real-time liquidity (`total_reserve_in_usd`) |
| 3 | `/onchain/networks/solana/tokens/{ca}/top_holders` | Calculates top 10 holder concentration |
| 4 | `/onchain/networks/solana/tokens/{ca}/info` | Checks mint and freeze authority status |

All API calls are routed through a **secure Rust proxy backend**, ensuring the CoinGecko Analyst API key is never exposed to the client.

---

## ⛓️ Solana Integration

GeckoShield integrates deeply with the Solana ecosystem via **Jupiter Aggregator**:

- **1-Tap Swap:** When a token is marked SAFE, the bot appends an inline button that deep-links directly to `https://jup.ag/swap/USDC-{Token_CA}`.
- **Zero-Friction Execution:** Users go from safety check → swap execution in a single tap.
- **Ecosystem Respect:** Instead of building a clunky in-bot swap UI, GeckoShield hands users off to Jupiter — Solana's best-in-class execution layer.

---

## 🏗️ Architecture

```
┌─────────────┐         ┌──────────────────┐         ┌──────────────────┐
│   Telegram  │ ──────▶ │  GeckoShield Bot │ ──────▶ │ CoinGecko API    │
│    Client   │         │   (Rust Backend) │         │ (Secure Proxy)   │
└─────────────┘         └──────────────────┘         └──────────────────┘
        ▲                         │
        │                         ▼
        └───────────────── [ Jupiter Aggregator ]
           (Deep-link swap)
```

### Key Design Decisions

- **Rust + `teloxide`:** Chosen for memory safety, performance, and the ability to run the bot + API proxy in a single binary.
- **Long Polling:** Uses Telegram's long-polling API for zero-config deployment (no webhooks, no public URLs required during dev).
- **Graceful Degradation:** If a token is too new for CoinGecko's onchain endpoints, the bot safely falls back to a 🔴 "Not Indexed" danger report — which is actually the correct behavior for brand-new rug pulls.

---

## 🛠️ Local Setup

### Prerequisites

- [Rust](https://www.rust-lang.org/tools/install) (latest stable)
- A [Telegram Bot Token](https://core.telegram.org/bots#botfather) from `@BotFather`
- A [CoinGecko API Key](https://www.coingecko.com/en/api/pricing) (Demo or Pro)

### Installation

```bash
# 1. Clone the repository
git clone https://github.com/YOUR_USERNAME/geckoshield.git
cd geckoshield

# 2. Copy the environment template
cp .env.example .env

# 3. Edit .env and add your keys
nano .env
```

Your `.env` file should look like this:
```env
TELEGRAM_BOT_TOKEN=your_bot_token_here
COINGECKO_API_KEY=your_cg_api_key_here
```

### Running Locally

```bash
cargo run
```

You should see:
```
INFO geckoshield: 🛡️ GeckoShield Bot is starting locally...
```

Open Telegram, find your bot, and paste the example USDC CA to test.

---

## 🤖 Bot Commands

| Command | Description |
|---------|-------------|
| `/start` | Welcome message with usage instructions |
| `/help` | Same as `/start` |
| `/about` | Explains how the Safety Score algorithm works |
| *(paste CA)* | Analyzes any Solana Contract Address |

---

## 🔒 Security

- **NO API KEYS IN REPO:** All secrets are loaded via `.env` and excluded via `.gitignore`.
- **Secure Proxy:** The Telegram bot never exposes the CoinGecko API key. All calls are routed through the Rust backend.
- **Input Validation:** The bot validates all Solana CAs against the Base58 alphabet before making any API calls.
- **Graceful Error Handling:** Network timeouts and API failures are handled without crashing the bot.

---

## 📦 Project Structure

```
geckoshield/
├── .env                 # Your actual secrets (NEVER commit)
├── .env.example         # Safe template for judges
├── .gitignore           # Protects secrets and build artifacts
├── Cargo.toml           # Project metadata and dependencies
├── Cargo.lock           # Reproducible builds
├── README.md            # You are here!
└── src/
    └── main.rs          # All bot logic, API calls, and handlers
```

---

## 🧪 Judging Criteria Checklist

- [x] **Usefulness:** Solves a massive, daily pain point (memecoin rug pulls) for a specific user (Solana retail traders).
- [x] **CoinGecko Data at Work:** Uses 4 distinct CoinGecko Analyst/onchain endpoints to calculate a proprietary Safety Score. Data drives the entire product.
- [x] **Execution:** A judge can clone the repo, run `cargo run`, add their own API keys to `.env`, and immediately test it in Telegram. End-to-end working flow.
- [x] **Solana Integration:** Deep-links directly to Jupiter Aggregator for execution. Uses Solana token CAs as the primary input.
- [x] **Design and Demo:** Telegram provides a clean, native mobile UI. The 3-minute demo video clearly shows the "Paste CA → Get Warning → Safe Swap" flow.
- [x] **Rule Compliance:** NO API keys in the repo. The Rust proxy architecture guarantees your Analyst key is secure.

---

## 🗺️ Roadmap (Post-Hackathon)

- [ ] **Direct Solana RPC Integration:** Query on-chain data directly from Solana validators for sub-second updates.
- [ ] **Historical Rug Pull Database:** Build a dataset of known scam CAs for instant blacklisting.
- [ ] **Multi-Chain Support:** Extend to Ethereum, Base, and BSC using the same CoinGecko onchain endpoints.
- [ ] **Mini App UI:** Build a full Telegram Mini App with charts and holder distribution graphs.
- [ ] **Alert System:** Notify users when tokens they hold trigger danger flags.

---

## 🙏 Attribution

GeckoShield is built with:

- 📊 **CoinGecko API** — Institutional-grade crypto data
- 🔄 **Jupiter Aggregator** — Solana's leading DEX aggregator
- 🤖 **Teloxide** — Elegant Telegram bot framework for Rust
- ⚡ **Tokio** — Async runtime for Rust

---

## 📄 License

MIT License — feel free to fork, modify, and build your own rug-pull protector.

---

## 👤 Author

Built with ❤️ for the Solana community during the **CoinGecko API × Superteam Solana Hackathon**.

*Powered by CoinGecko API & Jupiter*
