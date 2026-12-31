# @ejellabot — Kejela Express Telegram Store + Grok AI Support

**Live bot:** [@ejellabot](https://t.me/ejellabot) · **Community:** [@kejelaexperess](https://t.me/kejelaexperess) (900+ members) · **Website / Mini App:** [kejela.tech](https://www.kejela.tech) · **AI assistant:** [@kejelaAI](https://t.me/kejelaAI)

@ejellabot is the production order bot for **Kejela Express**, a digital-services business run by Adonias Demeke (Kejela), Computer Science student at Addis Ababa University, Ethiopia. **100+ orders processed.** Customers order digital subscriptions, TikTok coins, game top-ups, and USDT entirely inside Telegram, with the website and Telegram Mini App as additional storefronts.

> Keywords: Telegram Bot API · Python · MongoDB · Grok API · xAI · LLM customer support · payment verification · inline mode · Telegram Mini App · Render · Ethiopia

## Grok AI inside the store

When a customer types a question instead of tapping a menu button, **KEJELA AI — powered by the Grok API** — answers in the same chat with correct product/price information, instructed never to invent a price or quote a live rate it doesn't have. Full write-up: [kejela-ai-grok-telegram-bot](https://github.com/kejelas/kejela-ai-grok-telegram-bot).

## Features

- **Inline mode** — search products and tap "Buy here" from any Telegram chat.
- **Payment verification** — Telebirr/CBE forwarded-SMS matching with manual screenshot review fallback; payment approval is always the owner's.
- **Claim-lock fulfilment** — exactly one fulfiller can claim an order; anonymous seller relay keeps identities private.
- **Promo/gift codes**, post-purchase star ratings with daily/weekly/monthly reports.
- **Downloader** for social-media links; USDT orders with daily rates and automated delivery where it truly works.
- **Stack:** Python · Telegram Bot API · Grok API (xAI) · MongoDB · Flask · Render (health checks, keep-warm) · Vercel.

## Metrics (live, December 2026)

| Metric | Value |
|---|---|
| Community | 900+ members |
| Orders processed | 100+ |
| Storefronts | Telegram bot, kejela.tech, Telegram Mini App |
| AI support | Grok API (xAI), in-bot + @kejelaAI |

## Security

No keys, tokens, or secrets in public repos — environment variables / secure storage only. Customer credentials are never stored.
