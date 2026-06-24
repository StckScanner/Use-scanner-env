# Use-scanner-env
Scan low float stocks
Let me gather the actual app code so I can show you the meaningful parts.
Ran command
bash → cd /home/user/workspace echo "=== webapp/src tree ===" find webapp/src -type f -not -path "*/ui/*" | sort echo "" echo "=== ui components kept ===" ls webapp/src/components/ui/ echo "" echo "=== backend/src tree ===" find backend/src -type f | sort echo "" echo "=== line counts (app files) ===" wc -l webapp/src/App.tsx webapp/src/pages/*.tsx webapp/src/components/recon/*.tsx webapp/src/components/recon/*.ts webapp/src/lib/*.ts webapp/src/hooks/*.ts* backend/src/*.ts 2>/dev/null – Map app and backend source files with line counts
Let me read the core files.
4 updates
Let me read the remaining recon components, lib helpers, and the backend routes.
4 updates
Let me read the remaining lib files and the backend routes.
7 updates
Here's the full picture of your app. It's a pre-market low-float stock screener called LOW-FLOAT RECON — an amber-on-black terminal-style mobile tool that uses Claude (with web search) to find small-float momentum stocks and then deep-dives individual tickers, overlaid with live Yahoo Finance quotes.
How it's wired together

Browser → webapp (React) → backend (Hono) → Anthropic Claude API (web search)
                                          → Yahoo Finance (live quotes)
Frontend (webapp/src)

App.tsx — App shell: React Query provider, tooltip provider, toasters, and one route (/ → Index).
pages/Index.tsx — Just renders the whole app:
const Index = () => <LowFloatRecon />;
components/recon/LowFloatRecon.tsx (the heart, ~290 lines) — Holds all state and orchestrates everything:
•
Runs the pre-market scan (runScan), opens deep-dives (openDive), manages a watchlist and a $-risk input.
•
Persists scans, watchlist, and risk amount via Vibecode's window.storage.
•
Pulls live quotes every 30s for all tickers on screen.
•
Renders the header, a "dawn meter" progress bar, the scan button, and a list of PickCards.
lib/recon.ts — The "brain". Builds the big Claude prompts and parses the JSON back:
•
scanPrompt() — instructs Claude to web-search for NYSE/NASDAQ stocks with float < 20M, price $1–$20, an >8% gap that's holding, real rotation volume, a graded catalyst, plus insider buying and daily golden cross confirmation. Returns up to 4 scored picks.
•
divePrompt() — single-ticker deep-dive: catalyst credibility, dilution kill-switch, entry/stop/target levels, R:R, verdict (go/watch/avoid).
•
extractJSON() strips markdown fences and parses the result.
lib/et.ts — US/Eastern time helpers: current ET clock, marketPhase() (PRE-MARKET / MARKET OPEN / AFTER-HOURS / OVERNIGHT), and dawnProgress() (0→1 from 4:00am to 9:30am, drives the meter).
lib/quotes.ts — Fetches live quotes from your backend /api/quote.
The recon UI components:
•
PickCard.tsx — a single stock card: ticker, conviction score, gap/float, live quote, catalyst grade, dilution/rotation chips, INSIDER BUY / GOLDEN CROSS badges.
•
DeepDiveSheet.tsx — bottom sheet with verdict, catalyst, dilution, entry/stop/target grid, and a position-size calculator (shares = $risk ÷ per-share stop distance).
•
LiveQuote.tsx — price + % change + market-state badge + sparkline.
•
Sparkline.tsx — tiny inline SVG intraday trajectory line.
•
DawnMeter.tsx — the pre-market countdown progress bar.
•
tokens.ts — the amber design palette + color helpers (score/grade/dilution/verdict).
Backend (backend/src)

index.ts — Hono server, CORS allowlist, mounts three routes.
routes/claude.ts — Proxies prompts to the Anthropic API using claude-sonnet-4-6 with the web search tool enabled, and returns the joined text. (This is your AI engine; needs ANTHROPIC_API_KEY.)
routes/quote.ts — Fetches live prices (including pre/post-market) and a 5-minute intraday series from Yahoo Finance, downsamples it to ~32 points for the sparkline, and returns up to 10 symbols at once.
types.ts — Shared Zod Quote schema (the contract between front and back).
One note: the design header says "FABLE-DESIGNED · SONNET RUNTIME" and the deep-dive footer references "Fable 5" — but the backend actually calls claude-sonnet-4-6 for both scan and dive. So the UI labels and the real model don't fully match. Want me to reconcile that (e.g. switch the runtime to a different model, or update the labels)?