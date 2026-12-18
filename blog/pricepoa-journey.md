# The Making of PricePoa: A Story of Building, Breaking, and Learning to Build Again

---

## The Saturday That Changed Everything

October 2024. A Saturday morning in Nairobi. My flatmate and I standing in the aisle of Naivas, then Carrefour, then QuickMart — comparing prices on milk, bread, eggs. The basics. The things you buy every week and somehow never remember which store is cheaper.

In Kenya, WhatsApp isn't just messaging. It's where you order food, pay rent, coordinate chamas, run your business. So I thought: *what if the price comparison lived right there?*

That Saturday, I built a WhatsApp bot. A Scrapy spider for Naivas. MongoDB for storage. Simple text-matching search. You'd send `"milk 1L"` and get back three prices. It worked. My flatmate used it. A few friends asked for the link. By Monday, 50 people were on it.

I had no idea what I'd signed up for.

---

## The First Time Search Broke Me

Three months later, 200,000 products across four supermarkets. MongoDB's full-text search — which felt snappy at 50,000 — started dragging. p95 hit 800ms. In a chat interface, that's eternity. Users would re-send the query, thinking it failed, doubling the load.

I sat there at 2 AM, staring at logs, feeling that particular flavor of panic: *I built this, I should know how to fix it, why don't I know how to fix it?*

Three problems, all obvious in retrospect:

**Tokenization mismatch.** MongoDB splits on whitespace. `"500ml"` is one token; users type `"500 ml"` or `"half litre"`. No match.

**Language gap.** `"sukari"` (Swahili for sugar) and `"sugar"` are different tokens. Same for `"maziwa"` vs `"milk"`, `"mayai"` vs `"eggs"`. Brand aliases too: `"Blue Band"`, `"Blueband"`, `"margarine Blue Band"` — all different to the index.

**Scoring opacity.** BM25 parameters weren't tunable. Common words like `"fresh"` or `"premium"` drowned out discriminative terms.

I could've thrown Elasticsearch at it. But I was running on a $24/month VPS — 2 vCPU, 4GB RAM. Elasticsearch would've eaten half my memory. I needed something lighter that I could *understand* and *debug*.

That constraint — not being able to buy my way out — forced me to actually learn how search works.

---

## Building the Index (and Learning Why Trigrams Work)

I built a trigram inverted index in Python, backed by Redis sorted sets for scoring. The idea: break every product name into overlapping 3-character chunks.

```
"Blue Band 500g" → ["blu", "lue", "ue ", "e b", " ba", "ban", "and", "nd ", "d 5", " 50", "500", "00g"]
```

This handles the messy reality of user input naturally. Typo `"Blur Band"`? Shares most trigrams. `"500 ml"` vs `"500ml"`? The trigrams overlap heavily. Partial match `"Band 500"`? Covered.

But trigrams alone weren't enough. I added synonym expansion at index time — a curated dictionary mapping `sukari → sugar`, `maziwa → milk`, `blueband → blue band`. Each product gets indexed under all its aliases. Then category-aware boosting: if the query mentions "milk", dairy products get a 1.5x multiplier even if the trigram match is weaker. Finally, store proximity scoring from MongoDB's geospatial index — nearby stores rank higher.

The index rebuilds nightly from MongoDB (3 minutes for 500K products) and serves reads entirely from Redis. Zero MongoDB load during queries.

| Metric | MongoDB Full-Text | Custom Trigram Index |
|--------|-------------------|---------------------|
| p50 latency | 320ms | **45ms** |
| p95 latency | 800ms | **120ms** |
| Recall@10 (typo queries) | 34% | **89%** |
| Recall@10 (Swahili queries) | 12% | **91%** |

That was the first time I really understood: **search isn't a solved problem you import. It's a series of trade-offs you make for your specific data and users.**

---

## When Users Started Asking Questions, Not Just Queries

Around month six, the messages changed. People stopped sending `"milk prices"` and started sending `"si ununue maziwa na sukari, nitakwenda duka gani?"` (Sheng/Swahili: *"don't buy milk and sugar, which store should I go to?"*).

They wanted *reasoning*, not lists. Which store has the best basket total? Is it worth driving 3km further to save KSh 50? What if Naivas is out of stock — what's the next best option?

Fine-tuning a model was tempting but wrong. Prices change daily. A fine-tuned model would hallucinate yesterday's prices. I needed retrieval-augmented generation: the agent retrieves *exact current prices* at query time, then reasons over them.

The pipeline evolved into:
1. **Intent classifier** — is this a price query, basket optimization, or product discovery?
2. **Query rewriter** — that Sheng message becomes a structured retrieval plan: entities (milk, sugar), categories (dairy, pantry), synonyms (maziwa, sukari), constraints (location, radius, max results).
3. **Hybrid search** — trigram index for exact/partial matches + vector embeddings (all-MiniLM-L6-v2, 384-dim in RediSearch) for semantic queries like "healthy breakfast options". Merged via reciprocal rank fusion.
4. **Prompt builder** — formats a compact, structured context table with product, store, price, unit, last-updated timestamp, and distance.
5. **LLM generation** — with guardrails: every price claim must cite a row, stale data (>24h) triggers a warning, out-of-stock items are excluded but logged for alternatives.

Cost: ~$0.002/query. With 50K weekly queries, that's ~$100/month. Later, Redis caching of frequent query patterns cut this by 60%.

---

## The Night the Botnet Came

October 2025. Normal traffic: ~50K requests/day. 2 AM: alerts firing. CPU 100%. MongoDB OOM killed. WhatsApp webhook timeouts triggering Meta's circuit breaker. The bot went dark for four hours.

Logs showed 2.3M requests in 6 hours from 47K unique IPs. All hitting `/webhook/whatsapp` with valid-looking but nonsensical payloads. Not a volumetric DDoS — a credential-stuffing/inventory-scraping botnet using residential proxies. They rotated IPs, solved challenges, mimicked human timing.

I panicked. *Really* panicked. This was my thing. My users. My responsibility. And I had no idea what to do.

Then I started layering defenses.

**Layer 1 — Cloudflare (immediate):** Orange-clouded the DNS. Enabled Bot Fight Mode + Super Bot Fight Mode. WAF rule: `(http.request.uri.path contains "/webhook/" and not cf.verified_bot)` → Managed Challenge. Edge rate limit: 100 req/min/IP for webhooks. 94% of malicious traffic blocked before hitting my server.

**Layer 2 — fail2ban (behavioral):** Cloudflare stops volume. But sophisticated bots reach the origin. fail2ban watches nginx logs for patterns: repeated 400/403/429 on webhook endpoints, scanner paths (`/phpmyadmin`, `/.env`, `/.git`). Custom action calls Cloudflare API to ban at edge — so even if they rotate IPs, the edge blocks them.

**Layer 3 — Application level:** WhatsApp signature verification in nginx (Lua) — invalid signatures rejected before Python. Telegram secret token validation. Request body limits (64KB). Idempotency keys via Redis (WhatsApp `message_id`, Telegram `update_id`, TTL 24h). Honeypot endpoint `/webhook/fake` that auto-bans anything hitting it.

| Metric | Before | After |
|--------|--------|-------|
| Malicious requests reaching app | ~2M/day | **<50/day** |
| p99 webhook latency | 12s (timeouts) | **180ms** |
| False positive rate | N/A | **0.02%** |
| Monthly Cloudflare cost | $0 | **$0 (free tier)** |

That incident taught me: **security isn't a feature you add. It's a layer cake. No single layer is sufficient. The botnet forced me to build what should've been there from day one.**

---

## Learning to Run a VPS Without `.env` Files

The bot attack was a wake-up call on infrastructure too. My VPS had SSH password auth enabled (lazy), a `.env` file with real secrets (lazier), Docker API exposed on 2375 (I'd forgotten). A proper scan would've owned the box in minutes.

I rebuilt the server from scratch with a simple rule: **no secrets on disk, no open ports except 80/443, automated intrusion response.**

Systemd drop-in units replaced `.env`:

```ini
# /etc/systemd/system/pricepoa-api.service.d/secrets.conf
[Service]
Environment=MONGODB_URI=mongodb://localhost:27017/pricepoa
Environment=REDIS_URL=redis://localhost:6379/0
Environment=WHATSAPP_TOKEN=%h/whapi_token
Environment=OPENAI_API_KEY=%h/openai_key
Environment=TELEGRAM_BOT_TOKEN=%h/tg_token
Environment=WHATSAPP_VERIFY_TOKEN=%h/wa_verify
```

The `%h` expands to `/home/pricepoa`. Actual secrets live in files there, `chmod 600`, owned by the service user. `systemd` reads them at start and injects into the process environment. No shell, no `python-dotenv`, no accidental commits. Rotation: `echo "new_token" > /home/pricepoa/whapi_token && systemctl reload pricepoa-api`. Zero downtime, no code deploy.

Nginx as the only public face: Rate limiting zones (30 r/s for API, 100 r/s for webhooks with burst). Lua-based WhatsApp signature verification at the edge. Security headers (CSP, X-Frame-Options, HSTS). TLS 1.2/1.3 only. UFW default-deny, only 22/80/443 open (22 restricted to my IP via Cloudflare Tunnel). Unattended security upgrades. Each service runs as its own unprivileged user with `PrivateTmp=yes`, `NoNewPrivileges=yes`, `ProtectSystem=strict`.

I'll never go back to `.env` files. This is simpler, more secure, and enables rotation without a deploy.

---

## The Scraping Arms Race (and Why Category Taxonomy Changed Everything)

Kenyan supermarket sites don't want you scraping them. Naivas uses Cloudflare Bot Management. Carrefour uses Akamai. QuickMart uses DataDome. Chandarana uses PerimeterX. Standard Scrapy gets blocked in seconds: TLS fingerprinting, Canvas fingerprinting, behavioral analysis, CAPTCHAs.

I moved to Playwright with `playwright-stealth` and a custom fingerprint profile: disabled `navigator.webdriver`, fake `window.chrome`, realistic plugins/languages, residential proxy pool (Bright Data) with sticky sessions per store. Human-like behavior: randomized delays (2-8s), Bézier curve mouse movements, scroll patterns that mimic reading, session persistence across pages.

But the real breakthrough wasn't evasion — it was what I did with the data.

Raw scraped data is chaos: `"Fresh Milk 500ml"`, `"MILK FRESH 500 ML"`, `"Farm Fresh Milk - 500ml"`, `"Long Life Milk 500ml"`. Without normalization, search fails, RAG retrieves garbage, analytics are meaningless.

I built a three-level category taxonomy (versioned in MongoDB):

```json
{
  "version": "2026-11-15",
  "categories": [
    {
      "id": "dairy",
      "name": "Dairy & Eggs",
      "subcategories": [
        {"id": "milk", "name": "Milk", "aliases": ["maziwa", "fresh milk", "long life milk", "ultra heat treated"]},
        {"id": "yogurt", "name": "Yogurt", "aliases": ["mtindi", "greek yogurt", "drinking yogurt"]},
        ...
      ]
    },
    ...
  ]
}
```

Every scraped product goes through a classification pipeline: rule-based keyword matching (70% coverage) → fine-tuned DistilBERT on 15K labeled products (ambiguous cases) → human review queue for low confidence (retrains model weekly).

The payoff: search queries like `"milk under 100"` now correctly match all milk products regardless of naming variation. RAG context includes category metadata for filtering. Analytics can answer "which category has highest inflation this month?"

Incremental scraping keeps it fresh: daily sitemap diffing → only changed/new URLs. ETag/Last-Modified conditional requests. High-volatility categories (produce, dairy) get 3x/day price-only scrapes. Promo detection (regex for "offer", "discount", "% off") triggers immediate re-scrape. Average daily scrape: 45 minutes. 95% of prices <4h old.

---

## Redis: The Speed Layer That Made It Feel Instant

Even with the trigram index, RAG retrieval + LLM generation added latency. Users in a chat expect sub-second. I needed a cache layer — but not the naive "cache everything" approach that serves stale data.

I mapped out what to cache, with TTLs tied to invalidation triggers:

| Cache Key | TTL | Invalidated By |
|-----------|-----|----------------|
| `search:{query_hash}:{lat}:{lng}:{radius}` | 5 min | Price update for any product in result set |
| `rag_context:{query_hash}` | 10 min | Same as above |
| `product:{product_id}` | 1 hour | Product document update |
| `store_prices:{store_id}:{category_id}` | 15 min | Any price change in store+category |
| `trigram_index:{shard}` | 24 hours | Nightly rebuild |

Redis Stack (RediSearch) for vector embeddings + trigram index sorted sets. Lua scripts for atomic multi-key ops. Read-through pattern: cache miss → async rebuild in background → serve stale data with `X-Cache: STALE` header → fresh data next request. `maxmemory-policy allkeys-lru`, msgpack compression (40% size reduction).

The game-changer: nightly cache warming. Job analyzes query logs, extracts top 500 patterns by frequency, pre-computes and caches results. Morning peak (6-9 AM) hits warm cache — p99 <50ms.

---

## Telegram: The Channel I Didn't Plan For

A user asked: *"Can I use this in our family Telegram group?"* I added a Telegram bot in a weekend — same core logic, different transport. Webhook mode (not polling) for latency. Inline queries: `@pricepoa_bot milk` → instant price cards in any chat. Deep linking for referral tracking. Telegram Stars for premium features (price alerts, export).

Both webhooks hit the same FastAPI app, routed by path. Shared `ConversationManager` handles session state (Redis, 30 min TTL), user preferences (stores, budget, language), message deduplication, per-user rate limiting. The abstraction paid off — adding a third channel would take hours, not weeks.

---

## What I'd Tell Myself Two Years Ago

**1. Observability before features.** I shipped the bot, scraper, and RAG without distributed tracing. Debugging "why is this query slow?" meant reading logs across 5 services. Adding OpenTelemetry + Loki + Grafana cut MTTR from hours to minutes.

**2. Design for partial failure.** Scraper fails? Serve stale prices with a warning. Redis down? Fall back to MongoDB (slower but works). LLM API down? Return rule-based comparison. The system degrades gracefully.

**3. Semantic search needs curation.** Vector embeddings alone retrieve "milk chocolate" for "milk". Hybrid keyword+vector + category filtering + synonym dictionary = usable results. There's no magic — only careful engineering.

**4. Bot mitigation is a layer cake.** Cloudflare (volumetric) + fail2ban (behavioral) + app-level (signature/validation) + honeypots. No single layer is sufficient.

**5. Scraping is a product, not a script.** It needs monitoring (success rate, latency, ban detection), alerting, retry logic, data quality checks, regression tests. Treat it like any other production service.

**6. No `.env` in production.** Systemd + file-based secrets + keyring is simpler, more secure, enables zero-downtime rotation. I'll never go back.

**7. Category taxonomy pays compound interest.** Every downstream system (search, RAG, analytics, recommendations) benefits from clean, hierarchical product categorization. Invest early.

---

## Where We Are (December 2026)

- **Weekly active users:** ~3,200 (WhatsApp: 2,800, Telegram: 400)
- **Weekly queries:** ~18K (65% price comparison, 20% basket optimization, 15% product discovery)
- **Products indexed:** 527K across 4 supermarket chains + 12 independent stores
- **Price freshness:** 95% <4h old, 99% <24h old
- **Infrastructure cost:** ~$45/month (VPS $24, Cloudflare free, Redis/MongoDB on same VPS, residential proxies $15)
- **Uptime:** 99.97% over last 90 days

Still running on that same $24 VPS. The constraints forced creativity — custom index instead of Elasticsearch, systemd secrets instead of Vault, fail2ban + Cloudflare free tier instead of enterprise WAF. Sometimes the best architecture emerges from not being able to buy your way out of problems.

---

## The Real Lesson

I started this project thinking I was building a price comparison bot.

What I actually built was *myself* — as an engineer who knows how to:
- Design search from first principles when the off-the-shelf tools don't fit
- Build RAG systems that don't hallucinate because they're grounded in verified, timestamped data
- Harden a VPS like it's going to be attacked (because it will be)
- Treat scraping as a production service with monitoring, alerting, and quality gates
- Cache aggressively but intelligently, with invalidation tied to the actual data lifecycle
- Abstract transport layers so new channels are hours of work, not weeks

I have no users in the venture-capital sense. No MRR. No growth metrics that would impress investors.

But I have 3,200 people who send me their shopping lists every week and get back answers that save them money and time. I have a system that survived a botnet, handles 18K queries weekly on a $24 VPS, and keeps running because I learned — the hard way — how to build things that don't break.

And I have the knowledge that the next thing I build, I'll build right the first time. Or at least, I'll break it in new and more interesting ways.

That's the real product.

---

*Want to see the code? It's all open source: [github.com/Newton-Mogaka/price-poa](https://github.com/Newton-Mogaka/price-poa)*

*Live demo: [pricepoa.me](https://www.pricepoa.me)*