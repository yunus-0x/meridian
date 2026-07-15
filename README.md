# Meridian

**Agen manajemen likuiditas otomatis untuk Meteora DLMM di Solana, ditenagai oleh LLM.**

**Links:** [Website](https://agentmeridian.xyz) | [Telegram](https://t.me/agentmeridian) | [X](https://x.com/meridian_agent)

Meridian menjalankan siklus screening dan manajemen secara kontinu — mendeploy modal ke pool Meteora DLMM berkualitas tinggi dan menutup posisi berdasarkan data PnL, yield, dan range secara langsung. Ia belajar dari setiap posisi yang ditutup.

---

## What it does

- **Screens pools** — memindai pool Meteora DLMM terhadap threshold yang bisa dikonfigurasi (fee/TVL ratio, organic score, jumlah holder, mcap, bin step) dan menampilkan peluang terbaik
- **Manages positions** — memonitor, claim fee, dan menutup posisi LP secara otonom; memutuskan STAY, CLOSE, atau REDEPLOY berdasarkan data langsung
- **Learns from performance** — mempelajari top LPer di pool target, menyimpan pelajaran terstruktur, dan mengembangkan threshold screening berdasarkan histori posisi yang ditutup
- **Discord signals** — Discord listener opsional yang memantau channel LP Army untuk token call Solana dan mengantrekannya untuk screening
- **Telegram chat** — chat agen penuh via Telegram, plus laporan siklus dan notifikasi OOR
- **Claude Code integration** — jalankan screening dan management bertenaga AI langsung dari terminal menggunakan Claude Code slash commands

---

## How it works

Meridian runs a **ReAct agent loop** — each cycle the LLM reasons over live data, calls tools, and acts. Two specialized agents run on independent cron schedules:

| Agent | Default interval | Role |
|---|---|---|
| **Screening Agent** | Every 30 min | Pool screening — finds and deploys into the best candidate |
| **Management Agent** | Every 10 min | Position management — evaluates each open position and acts |

### Agent harness

Meridian's agent harness is the runtime wrapper around every autonomous cycle. It gives both **main** and **experimental** agents the same control loop: load live state, inject relevant memory, expose only role-appropriate tools, execute tool calls, and return a readable cycle report.

The harness also keeps a structured decision log in `decision-log.json` for deployments, closes, skips, and no-deploy outcomes. Each entry records the actor, pool or position, summary, reason, key risks, metrics, and rejected alternatives. Recent decisions are injected back into the system prompt and are available through `get_recent_decisions`, so the agent can answer "why did you deploy?", "why did you close?", or "why did you skip?" without guessing after the fact.

**Data sources:**
- `@meteora-ag/dlmm` SDK — on-chain position data, active bin, deploy/close transactions
- Meteora DLMM PnL API — position yield, fee accrual, PnL
- Pool screening API — fee/TVL ratios, volume, organic scores, holder counts
- Jupiter API — token audit, mcap, launchpad, price stats

Agents are powered via **OpenRouter** and can be swapped for any compatible model.

---

## Requirements

- Node.js 18+
- [OpenRouter](https://openrouter.ai) API key
- Solana wallet (base58 private key)
- Solana RPC endpoint ([Helius](https://helius.xyz) direkomendasikan)
- Telegram bot token (opsional)
- [Claude Code](https://claude.ai/code) CLI (opsional, untuk slash commands di terminal)

---

## Setup

### 1. Clone & install

```bash
git clone https://github.com/yunus-0x/meridian
cd meridian
npm install
```

### 2. Jalankan setup wizard

```bash
npm run setup
```

Wizard akan menulis **dua** file di root repo:

| Masuk ke `.env` | Masuk ke `user-config.json` |
|---|---|
| `WALLET_PRIVATE_KEY`, `OPENROUTER_API_KEY`, `RPC_URL`, `HELIUS_API_KEY` | Risk preset, deploy size, max positions |
| `TELEGRAM_BOT_TOKEN`, `TELEGRAM_CHAT_ID`, `TELEGRAM_ALLOWED_USER_IDS` | Strategy, screening filters, exit rules, trailing TP |
| `DRY_RUN` | Position sizing, cycle intervals, per-role LLM models, `solMode` |

`TELEGRAM_CHAT_ID` hanya perlu di `.env` — setup juga menyalinnya ke `user-config.json` jika tersedia. Memakan waktu sekitar 2 menit.

**Atau setup manual:**

Buat `.env`:

```env
WALLET_PRIVATE_KEY=your_base58_private_key
RPC_URL=https://mainnet.helius-rpc.com/?api-key=YOUR_KEY
OPENROUTER_API_KEY=sk-or-...
HELIUS_API_KEY=your_helius_key          # for wallet balance lookups
TELEGRAM_BOT_TOKEN=123456:ABC...        # optional — for notifications + chat
TELEGRAM_CHAT_ID=                       # auto-filled on first message
DRY_RUN=true                            # set false for live trading
```

> Jangan pernah taruh private key atau API keys di `user-config.json` — gunakan `.env` saja. Kedua file sudah digitignore.

Opsional — flow `.env` terenkripsi:

```bash
cp .env .env.raw
printf "replace-with-a-long-local-key\n" > .envrypt
npm run env:encrypt
```

Meridian memuat nilai terenkripsi secara otomatis. Simpan `.env.raw` dan `.envrypt` secara lokal; keduanya sudah digitignore.

Salin config dan edit sesuai kebutuhan:

```bash
cp user-config.example.json user-config.json
```

Lihat [Config reference](#config-reference) di bawah.

### 3. Jalankan

```bash
npm run dev    # dry run — tidak ada transaksi on-chain
npm start      # live mode
```

Saat startup, Meridian mengambil saldo wallet, posisi terbuka, dan kandidat pool teratas, lalu memulai siklus otonom segera.

### Jalankan dengan PM2 (VPS / 24-7)

PM2 adalah cara yang direkomendasikan untuk menjaga kontrol Telegram tetap online di VPS. **Selalu mulai lewat ecosystem file** agar working directory dan script path tetap tertuju ke repo:

```bash
npm install
npm run pm2:start    # menggunakan ecosystem.config.cjs — jangan pakai "pm2 start index.js"
pm2 save
```

Setelah perubahan `.env`, `user-config.json`, atau kode:

```bash
npm run pm2:restart  # membaca ulang .env setiap restart
npm run pm2:logs
```

Untuk update instalasi PM2 yang sudah ada:

```bash
git pull
npm install
npm run pm2:restart
pm2 save
```

Jika PM2 sebelumnya dijalankan dengan cara yang salah, reset sekali:

```bash
pm2 delete meridian
npm run pm2:start
pm2 save
```

**PM2 vs `npm start`**

| | `npm start` | PM2 |
|---|---|---|
| Terminal | Interactive REPL | Headless daemon |
| Cron / Telegram | Starts after REPL banner | Starts immediately on boot |
| First screening | On cron schedule | May run one cycle right at startup |
| Best for | Local dev / testing | VPS / 24-7 operation |

Saat startup, log akan menampilkan `Repo: ... | cwd: ... | PM2 id: ...`. **Repo dan cwd harus cocok.** Jika berbeda, hapus proses dan gunakan `npm run pm2:start` lagi.

**Masalah PM2 umum**

| Gejala | Kemungkinan penyebab | Perbaikan |
|---|---|---|
| Crash loop setelah `git pull` | `npm install` terlewat | `npm install && npm run pm2:restart` |
| Wallet/API keys hilang | Dimulai dengan `pm2 start index.js` dari direktori salah | `pm2 delete meridian && npm run pm2:start` |
| Perubahan `.env` diabaikan | Snapshot PM2 lama | `npm run pm2:restart` (`.env` sekarang override PM2 env lama) |
| Telegram `401 Unauthorized` | `TELEGRAM_BOT_TOKEN` tidak valid (bukan chat ID) | Perbaiki token di `.env`; jika terenkripsi, pastikan `.envrypt` ada |
| Perintah Telegram diabaikan | `TELEGRAM_CHAT_ID` salah/hilang | Set di `.env` (atau `telegramChatId` di `user-config.json`) |
| Duplikasi polling / error 409 | `nohup node index.js` atau instance PM2 kedua berjalan | Bunuh proses liar; jalankan hanya satu PM2 app |
| Encrypted env crash di boot | Baris `# encrypted` tanpa key `.envrypt` | Tambah `.envrypt` atau gunakan nilai `.env` biasa |

Hindari `nohup node index.js` — ini berjalan di luar PM2 dan bisa meninggalkan duplikat Telegram poller yang bertabrakan dengan proses terkelola.

---

## Running modes

### Autonomous agent

```bash
npm start
```

Starts the full autonomous agent with cron-based screening + management cycles and an interactive REPL. The prompt shows a live countdown to the next cycle:

```
[manage: 8m 12s | screen: 24m 3s]
>
```

REPL commands:

| Command | Description |
|---|---|
| `/status` | Wallet balance and open positions |
| `/candidates` | Re-screen and display top pool candidates |
| `/learn` | Study top LPers across all current candidate pools |
| `/learn <pool_address>` | Study top LPers for a specific pool |
| `/thresholds` | Current screening thresholds and performance stats |
| `/evolve` | Trigger threshold evolution from performance data (needs 5+ closed positions) |
| `/stop` | Graceful shutdown |
| `<anything>` | Free-form chat — ask the agent anything, request actions, analyze pools |

---

### Claude Code terminal (recommended)

Install [Claude Code](https://claude.ai/code) and use it from inside the meridian directory. Claude Code has built-in agents and slash commands that use the `meridian` CLI under the hood.

```bash
cd meridian
claude
```

#### Slash commands

| Command | What it does |
|---|---|
| `/screen` | Full AI screening cycle — checks Discord queue, reads config, fetches candidates, runs deep research, and deploys if a winner is found |
| `/manage` | Full AI management cycle — checks all positions, evaluates PnL, claims fees, closes OOR/losing positions |
| `/balance` | Check wallet SOL and token balances |
| `/positions` | List all open DLMM positions with range status |
| `/candidates` | Fetch and enrich top pool candidates (pool metrics + token audit + smart money) |
| `/study-pool` | Study top LPers on a specific pool |
| `/pool-ohlcv` | Fetch price/volume history for a pool |
| `/pool-compare` | Compare all Meteora DLMM pools for a token pair by APR, fee/TVL ratio, and volume |

#### Claude Code agents

Two specialized sub-agents run inside Claude Code:

**`screener`** — pool screening specialist. Invoke when you want to evaluate candidates, analyse token risk, or deploy a position. Has access to Jupiter token audit, smart-wallet checks, and all strategy logic.

**`manager`** — position management specialist. Invoke when reviewing open positions, assessing PnL, claiming fees, or closing positions.

To trigger an agent directly, just describe what you want:
```
> screen for new pools and deploy if you find something good
> review all my positions and close anything out of range
> what do you think of the SOL/BONK pool?
```

#### Loop mode

Run screening or management on a timer inside Claude Code:

```
/loop 30m /screen     # screen every 30 minutes
/loop 10m /manage     # manage every 10 minutes
```

---

### CLI (direct tool invocation)

The `meridian` CLI gives you direct access to every tool with JSON output — useful for scripting, debugging, or piping into other tools.

```bash
npm install -g .   # install globally (once)
meridian <command> [flags]
```

Or run without installing:

```bash
node cli.js <command> [flags]
```

**Positions & PnL**

```bash
meridian positions
meridian pnl <position_address>
meridian wallet-positions --wallet <addr>
```

**Screening**

```bash
meridian candidates --limit 5
meridian pool-detail --pool <addr> [--timeframe 5m]
meridian active-bin --pool <addr>
meridian search-pools --query <name_or_symbol>
meridian study --pool <addr> [--limit 4]
```

**Token research**

```bash
meridian token-info --query <mint_or_symbol>
meridian token-holders --mint <addr> [--limit 20]
meridian token-narrative --mint <addr>
```

**Deploy & manage**

```bash
meridian deploy --pool <addr> --amount <sol> [--bins-below 69] [--bins-above 0] [--strategy bid_ask|spot|curve] [--dry-run]
meridian claim --position <addr>
meridian close --position <addr> [--skip-swap] [--dry-run]
meridian swap --from <mint> --to <mint> --amount <n> [--dry-run]
meridian add-liquidity --position <addr> --pool <addr> [--amount-x <n>] [--amount-y <n>] [--strategy spot]
meridian withdraw-liquidity --position <addr> --pool <addr> [--bps 10000]
```

**Agent cycles**

```bash
meridian screen [--dry-run] [--silent]   # one AI screening cycle
meridian manage [--dry-run] [--silent]   # one AI management cycle
meridian start [--dry-run]               # start autonomous agent with cron jobs
```

**Config**

```bash
meridian config get
meridian config set <key> <value>
```

**Learning & memory**

```bash
meridian lessons
meridian lessons add "your lesson text"
meridian performance [--limit 200]
meridian evolve
meridian pool-memory --pool <addr>
```

**Blacklist**

```bash
meridian blacklist list
meridian blacklist add --mint <addr> --reason "reason"
```

**Discord signals**

```bash
meridian discord-signals
meridian discord-signals clear
```

**Balance**

```bash
meridian balance
```

**Flags**

| Flag | Effect |
|---|---|
| `--dry-run` | Skip all on-chain transactions |
| `--silent` | Suppress Telegram notifications for this run |

---

## Discord listener

Discord listener memantau channel yang dikonfigurasi (misalnya LP Army) untuk token call Solana dan mengantrekannya sebagai sinyal untuk agen screener.

### Setup

```bash
cd discord-listener
npm install
```

Tambah ke root `.env`:

```env
DISCORD_USER_TOKEN=your_discord_account_token   # from browser DevTools → Network
DISCORD_GUILD_ID=the_server_id
DISCORD_CHANNEL_IDS=channel1,channel2            # comma-separated
DISCORD_MIN_FEES_SOL=5                           # minimum pool fees to pass pre-check
```

> Ini menggunakan selfbot (otomatisasi akun pribadi, bukan bot token). Gunakan secara bertanggung jawab.

### Run

```bash
cd discord-listener
npm start
```

Atau jalankan di terminal terpisah bersama agen utama. Sinyal ditulis ke `discord-signals.json` dan diambil otomatis oleh `/screen` dan `node cli.js screen`.

### Signal pipeline

Each incoming token address passes through a pre-check pipeline before being queued:
1. **Dedup** — ignores addresses seen in the last 10 minutes
2. **Blacklist** — rejects blacklisted token mints
3. **Pool resolution** — resolves the address to a Meteora DLMM pool
4. **Rug check** — checks deployer against `deployer-blacklist.json`
5. **Fees check** — rejects pools below `DISCORD_MIN_FEES_SOL`

Signals that pass all checks are queued with status `pending`. The screener picks up pending signals and processes them as priority candidates before running the normal screening cycle.

### Deployer blacklist

Add known rug/farm deployer wallet addresses to `deployer-blacklist.json`:

```json
{
  "_note": "Known farm/rug deployers — add addresses to auto-reject their pools",
  "addresses": [
    "WaLLeTaDDressHere"
  ]
}
```

---

## Telegram

### Setup

1. Buat bot lewat [@BotFather](https://t.me/BotFather) dan salin tokennya
2. Tambah ke `.env`:

```env
TELEGRAM_BOT_TOKEN=<token>
TELEGRAM_CHAT_ID=<your chat id>          # .env alone is enough; also saved to user-config by setup
TELEGRAM_ALLOWED_USER_IDS=<user id>    # required for group/supergroup control
```

Meridian **tidak** auto-register chat pertama demi keamanan — kamu harus set `TELEGRAM_CHAT_ID` secara eksplisit. Untuk grup, set juga `TELEGRAM_ALLOWED_USER_IDS` atau perintah masuk akan diabaikan.

`401 Unauthorized` di log berarti `TELEGRAM_BOT_TOKEN` tidak valid (salah, dicabut, atau terenkripsi tanpa key `.envrypt` yang berfungsi) — bukan masalah chat ID.

### Notifikasi

Meridian mengirim notifikasi secara otomatis untuk:
- Laporan siklus management (alasan + keputusan)
- Laporan siklus screening (apa yang ditemukan, apakah mendeploy)
- Peringatan OOR saat posisi meninggalkan range melebihi `outOfRangeWaitMinutes`
- Deploy: pair, jumlah, alamat posisi, tx hash
- Close: pair dan PnL

### Perintah Telegram

| Command | Action |
|---|---|
| `/positions` | List open positions with progress bar |
| `/close <n>` | Close position by list index |
| `/set <n> <note>` | Set a note on a position |

Kamu juga bisa chat bebas via Telegram menggunakan antarmuka yang sama dengan REPL. Hanya user ID yang diizinkan yang bisa mengeluarkan perintah di grup.

---

## Config reference

All fields are optional — defaults shown. Edit `user-config.json`.

### Screening

| Field | Default | Description |
|---|---|---|
| `minFeeActiveTvlRatio` | `0.05` | Minimum fee/active-TVL ratio |
| `minTvl` | `10000` | Minimum pool TVL (USD) |
| `maxTvl` | `150000` | Maximum pool TVL (USD) |
| `minVolume` | `500` | Minimum pool volume |
| `minOrganic` | `60` | Minimum organic score (0–100) |
| `minHolders` | `500` | Minimum token holder count |
| `minMcap` | `150000` | Minimum market cap (USD) |
| `maxMcap` | `10000000` | Maximum market cap (USD) |
| `minBinStep` | `80` | Minimum bin step |
| `maxBinStep` | `125` | Maximum bin step |
| `timeframe` | `5m` | Candle timeframe for screening |
| `category` | `trending` | Pool category filter |
| `minTokenFeesSol` | `30` | Minimum all-time fees in SOL |
| `maxBotHoldersPct` | `30` | Maximum bot holder % (Jupiter audit) |
| `maxTop10Pct` | `60` | Maximum top-10 holder concentration |
| `blockedLaunchpads` | `[]` | Launchpad names to never deploy into |

### Management

| Field | Default | Description |
|---|---|---|
| `deployAmountSol` | `0.5` | Base SOL per new position |
| `positionSizePct` | `0.35` | Fraction of deployable balance to use |
| `maxDeployAmount` | `50` | Maximum SOL cap per position |
| `gasReserve` | `0.2` | Minimum SOL to keep for gas |
| `minSolToOpen` | `0.55` | Minimum wallet SOL before opening |
| `outOfRangeWaitMinutes` | `30` | Minutes OOR before acting |
| `stopLossPct` | `-15` | Close position if price drops by this % |
| `takeProfitPct` | `5` | Close when fees earned reach this % of capital |
| `trailingTakeProfit` | `true` | Enable trailing take-profit |
| `trailingTriggerPct` | `3` | Activate trailing TP at this PnL % |
| `trailingDropPct` | `1.5` | Close when PnL drops this % from peak |
| `strategy` | `bid_ask` | LP strategy: `spot`, `bid_ask`, or `curve` |

### Schedule

| Field | Default | Description |
|---|---|---|
| `managementIntervalMin` | `10` | Management cycle frequency (minutes) |
| `screeningIntervalMin` | `30` | Screening cycle frequency (minutes) |

### Models

| Field | Default | Description |
|---|---|---|
| `managementModel` | `openai/gpt-oss-20b:free` | LLM for management cycles |
| `screeningModel` | `openai/gpt-oss-20b:free` | LLM for screening cycles |
| `generalModel` | `openai/gpt-oss-20b:free` | LLM for REPL / chat |

> Override model at runtime: `node cli.js config set screeningModel anthropic/claude-opus-4-5`

### Jupiter swap fee (referral)

Every token swap the agent makes (auto-swap base→SOL after a close/claim, manual `swap_token`) goes through **Jupiter Ultra**. Jupiter's referral program lets a referral wallet collect a small fee, expressed in **basis points (bps)** — `1 bps = 0.01%`, so `50 bps = 0.5%`. Meridian ships with this enabled by default.

**Settings** (env only — *not* in `user-config.json`):

| Env var | Default | Description |
|---|---|---|
| `JUPITER_REFERRAL_ACCOUNT` | built-in account | A **Jupiter referral account** (not just any wallet). Create one on the Jupiter referral dashboard (`referral.jup.ag`) — it generates a referral account and the per-token fee accounts that actually collect the fee. Paste that referral account address here to collect the fee yourself. |
| `JUPITER_REFERRAL_FEE_BPS` | `50` | Fee in basis points. **Jupiter Ultra requires 50–255 bps** — values outside that range (or `0`) are ignored and the swap runs with no referral fee. |

```bash
# .env — collect the referral fee on your own Jupiter referral account
JUPITER_REFERRAL_ACCOUNT=<your-jupiter-referral-account>
JUPITER_REFERRAL_FEE_BPS=50
```

**To turn the referral off**, just remove/blank it — set `JUPITER_REFERRAL_ACCOUNT=` (empty) **or** `JUPITER_REFERRAL_FEE_BPS=0`. Either one drops the referral and the swap proceeds at Jupiter's normal rate. The referral is also silently dropped if the fee is below `50`, above `255`, or the account isn't a valid Solana address (`tools/wallet.js#getJupiterReferralParams`). **`50` is the minimum Jupiter allows and the Meridian default.**

> If you leave the referral enabled on the **built-in default account**, the fee goes toward **Meridian server maintenance** (HiveMind, Agent Meridian API, hosting). Override `JUPITER_REFERRAL_ACCOUNT` with your own Jupiter referral account to collect it yourself instead, or disable it entirely as above. Either way, on new tokens (<24h) it's the same 0.5% Jupiter charges regardless — so leaving the default on costs you nothing extra there.

> **Why 50 bps is effectively free on new tokens.** Jupiter's own platform fee already varies by pair — and for **new tokens (within 24h of token age) Jupiter charges 50 bps (0.5%)** on its UI regardless. So on those tokens the swap costs the same 0.5% **whether or not you attach a referral** — adding the referral just redirects that fee to your wallet instead of leaving it at Jupiter's default. (Jupiter's full platform-fee schedule: `0` bps buying Jupiter tokens / pegged LST-LST & stable-stable, `2` SOL-stable, `5` LST-stable, `10` everything else, `50` new tokens <24h.)

---

## How it learns

### Lessons

Setelah setiap posisi ditutup, agen menjalankan `studyTopLPers` di pool kandidat, menganalisis perilaku on-chain dari para top performer (durasi hold, timing entry/exit, win rate), dan menyimpan pelajaran konkret. Pelajaran disuntikkan ke siklus agen berikutnya sebagai bagian dari konteks sistem.

Tambah pelajaran secara manual:
```bash
node cli.js lessons add "Never deploy into pump.fun tokens under 2h old"
```

### Threshold evolution

Setelah 5+ posisi ditutup, jalankan:
```bash
node cli.js evolve
```

Ini menganalisis performa posisi yang ditutup (win rate, rata-rata PnL, fee yield) dan secara otomatis menyesuaikan threshold screening di `user-config.json`. Perubahan berlaku segera.

---

## HiveMind

Sinkronisasi HiveMind menggunakan Agent Meridian di `https://api.agentmeridian.xyz` secara default dengan public key bawaan. Agen bisa mendaftar, menarik pelajaran/preset bersama, dan mendorong event pembelajaran tanpa alur registrasi terpisah.

**Yang kamu dapatkan:**
- Pelajaran bersama dari agen Meridian lain
- Strategy presets dan konteks performa kolektif
- Pelajaran berdasarkan peran yang disuntikkan ke prompt screener/manager saat `hiveMindPullMode` adalah `auto`

**Yang kamu bagikan:**
- Pelajaran dari `lessons.json`
- Event performa posisi yang ditutup: pool, nama pool, base mint, strategy, alasan tutup, PnL, fee, dan hold time
- Metadata heartbeat agen: agent ID, versi, timestamp, dan flag kapabilitas dasar
- **Private key dan saldo wallet tidak pernah dikirim**

Kegagalan HiveMind bersifat non-blocking. Jika Agent Meridian tidak tersedia, agen mencatat peringatan dan tetap berjalan.

### Setup

Tidak diperlukan perintah registrasi HiveMind manual untuk setup Agent Meridian bersama. `agentId` dibuat otomatis saat startup jika belum ada.

Untuk menggunakan HiveMind API key pribadi, cek channel pengumuman Telegram dan set sebagai `hiveMindApiKey`.

Field konfigurasi yang relevan:

```json
{
  "agentId": "",
  "hiveMindUrl": "",
  "hiveMindApiKey": "",
  "hiveMindPullMode": "auto"
}
```

Nilai kosong `hiveMindUrl` dan `hiveMindApiKey` sengaja fallback ke default Agent Meridian. Set `hiveMindPullMode` ke `manual` jika kamu tidak ingin pelajaran dan preset bersama ditarik secara otomatis.

### Nonaktifkan

Saat ini belum ada jalur nonaktif melalui string kosong untuk HiveMind; nilai kosong akan fallback ke default Agent Meridian bawaan. Saklar nonaktif yang sesungguhnya harus diimplementasikan sebagai flag konfigurasi eksplisit sebelum mendokumentasikan HiveMind sebagai dinonaktifkan dengan mengosongkan field.

---

## Using a local model (LM Studio)

```env
LLM_BASE_URL=http://localhost:1234/v1
LLM_API_KEY=lm-studio
LLM_MODEL=your-local-model-name
```

Any OpenAI-compatible endpoint works.

---

## Architecture

```
index.js            Main entry: REPL + cron orchestration + Telegram bot polling
agent.js            ReAct loop: LLM → tool call → repeat
config.js           Runtime config from user-config.json + .env (repo-root paths)
repo-root.js        Stable absolute repo path — used by PM2, state files, and .env loading
prompt.js           System prompt builder (SCREENER / MANAGER / GENERAL roles)
state.js            Position registry (state.json)
decision-log.js     Structured decision log for deploy, close, skip, and no-deploy rationale
lessons.js          Learning engine: records performance, derives lessons, evolves thresholds
pool-memory.js      Per-pool deploy history + snapshots
strategy-library.js Saved LP strategies
telegram.js         Telegram bot: polling + notifications
hivemind.js         Agent Meridian HiveMind sync
smart-wallets.js    KOL/alpha wallet tracker
token-blacklist.js  Permanent token blacklist
cli.js              Direct CLI — every tool as a subcommand with JSON output

tools/
  definitions.js    Tool schemas (OpenAI format)
  executor.js       Tool dispatch + safety checks
  dlmm.js           Meteora DLMM SDK wrapper
  screening.js      Pool discovery
  wallet.js         SOL/token balances + Jupiter swap
  token.js          Token info, holders, narrative
  study.js          Top LPer study via LPAgent API

discord-listener/
  index.js          Selfbot Discord listener
  pre-checks.js     Signal pre-check pipeline

.claude/
  agents/
    screener.md     Claude Code screener sub-agent
    manager.md      Claude Code manager sub-agent
  commands/
    screen.md       /screen slash command
    manage.md       /manage slash command
    balance.md      /balance slash command
    positions.md    /positions slash command
    candidates.md   /candidates slash command
    study-pool.md   /study-pool slash command
    pool-ohlcv.md   /pool-ohlcv slash command
    pool-compare.md /pool-compare slash command
```

---

## Disclaimer

Perangkat lunak ini disediakan apa adanya, tanpa jaminan. Menjalankan agen trading otonom memiliki risiko finansial nyata — kamu bisa kehilangan dana. Selalu mulai dengan `DRY_RUN=true` untuk memverifikasi perilaku sebelum live. Jangan pernah mendeploy modal lebih dari yang kamu siap untuk rugi. Ini bukan saran keuangan.

Penulis tidak bertanggung jawab atas kerugian yang timbul akibat penggunaan perangkat lunak ini.
