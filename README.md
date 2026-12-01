# 🔗 RSS-Bridge Bangla

[![Bangla](https://img.shields.io/badge/UI-Bangla%20%2B%20English-orange)](#)

**Make RSS feeds for Bangla sites that publish none — follow YouTube channels, X accounts, subreddits and any page from your own feed reader.**

> বাংলা সংস্করণ নিচে আছে। / Bangla version below.

## ✨ Features

- `docker-compose.yml` — ready to run on port 8080, with the config mounted read-only and a persistent cache volume.
- `config.ini.php` — ready config: timezone `Asia/Dhaka`, all bridges enabled, file cache for 1 hour (3600 seconds) so sites are not hammered on every refresh,
polite user agent (`RSS-Bridge-Bangla/1.0`).
- `bangla-bridges.md` — which bridge to use for which Bangla-site problem: `YoutubeBridge` (channel or search), `TwitterBridge` / `TwitterV2Bridge` (X
accounts), `RedditBridge` (e.g. r/bangladesh), `CssSelectorBridge` (any site's HTML list), `FeedExpanderBridge` (full text for title-only feeds),
`FeedMergeBridge` (combine feeds, e.g. Prothom Alo + BBC Bangla into one).
- `bangla-feeds.opml` — the same 5 verified Bangla news feeds (Prothom Alo, BBC Bangla, bdnews24 Bangla, The Daily Star, Channel i Online), one-click import
into any reader.

## 📁 What's inside

| File | What it is |
| --- | --- |
| `docker-compose.yml` | RSS-Bridge server, port 8080, config mounted read-only, persistent cache volume |
| `config.ini.php` | Ready config: Asia/Dhaka timezone, all bridges enabled, 1-hour file cache, polite user agent |
| `bangla-bridges.md` | Which bridge to use for which Bangla-site problem |
| `bangla-feeds.opml` | 5 verified Bangla news feeds, one-click import into any reader |

## 🚀 How to use

```bash
# 1. Start the bridge server
docker compose up -d

# 2. Open http://localhost:8080 — pick a bridge, fill the form, copy the feed URL

# 3. Paste that feed URL into your reader (Miniflux / FreshRSS / any reader)
#    (see bangla-bridges.md for Bangla-site examples)
```

## ⚠️ Honest limits

- Some sites block bridges or change their pages — a bridge that works today can break tomorrow, and bridge names change between releases (check the list at
`http://localhost:8080`).
- Check first whether a site already has RSS — many Bangla news sites do (e.g. Prothom Alo: `https://www.prothomalo.com/stories.rss`). If it does, no bridge is
needed.
- `CssSelectorBridge` needs the right CSS selector for the site's HTML — a wrong selector gives an empty feed.
- Self-hosted: you need Docker, and feeds only update while the server runs.

## 🇧🇩 বাংলা

**RSS-Bridge বাংলা — যেসব সাইটে RSS নেই, তাদের ফিড বানান।**

- `docker compose up -d` — `http://localhost:8080`-এ চলে, ঢাকা টাইমজোন, ১ ঘণ্টার ক্যাশ।
- `bangla-bridges.md` — কোন সাইটের জন্য কোন bridge (ইউটিউব, X, Reddit, যেকোনো পাতা)।
- `bangla-feeds.opml` — ৫টা যাচাই করা বাংলা ফিড।
- কোনো সাইট bridge ব্লক করলে বা পাতা বদলালে ফিড বন্ধ হতে পারে — আগে দেখুন সাইটে আসলেই RSS নেই কি না।

## 🔗 Related repos

Part of the Bangla news/RSS cluster. **[newsnow-bangla](https://github.com/tunnabri-ops/newsnow-bangla) is the flagship** — the main reader of the cluster. The other repos are the self-hosted feed tools and bridges that supply feeds to a reader.

- [newsnow-bangla](https://github.com/tunnabri-ops/newsnow-bangla) — **flagship reader**: 4 Bangla news sources in one page
- [rss-bangla](https://github.com/tunnabri-ops/rss-bangla) — mobile-first RSS reader page with 5 feeds
- [miniflux-bangla](https://github.com/tunnabri-ops/miniflux-bangla) — self-hosted Miniflux reader with 5 verified Bangla feeds (Docker)
- [freshrss-bangla](https://github.com/tunnabri-ops/freshrss-bangla) — self-hosted FreshRSS reader with 5 verified Bangla feeds (Docker)
- [newsblur-bangla](https://github.com/tunnabri-ops/newsblur-bangla) — self-hosted NewsBlur reader with 5 verified Bangla feeds (Docker)
- [rsshub-bangla](https://github.com/tunnabri-ops/rsshub-bangla) — self-hosted RSSHub server that turns sites without RSS into feeds
- [rss-bridge-bangla](https://github.com/tunnabri-ops/rss-bridge-bangla) — this repo: self-hosted RSS-Bridge server that makes feeds for Bangla sites that publish none

How the cluster fits together: **newsnow-bangla** is the reader; **miniflux-bangla**, **freshrss-bangla** and **newsblur-bangla** are self-hosted readers you can run yourself; **rsshub-bangla** and **rss-bridge-bangla** create feeds for sites that don't publish RSS, and those feeds can be read in any of the readers above.

## 📄 License

MIT — use it however you like; credit is appreciated.
