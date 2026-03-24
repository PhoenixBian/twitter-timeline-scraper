# Twitter Timeline Scraper

Pure CDP + Python asyncio. No pip install, no Selenium, no Puppeteer.

Connects to your Chrome via WebSocket, intercepts Twitter's GraphQL API responses, and paginates with cursor. Request pattern is identical to normal browsing — Twitter can't distinguish it from you scrolling.

## What it does

**`scraper.py`** — Home timeline (For You / Following)
- Intercepts `HomeTimeline` GraphQL response to capture auth headers
- Fetches subsequent pages via `fetch()` in page context
- Auto-refreshes page when recommendation pool is exhausted
- Rate limit detection + auto-wait
- Real-time JSONL output (crash-safe)

**`user_scraper.py`** — Any user's full tweet history
- Navigates to user profile, captures `UserTweets` request
- Supports batch: `python3 user_scraper.py @user1 @user2 @user3`
- Gets up to ~3200 tweets per user (Twitter API limit)

## Fields collected

Text, username, handle, followers, likes, retweets, replies, views, bookmarks, quotes, created_at, language, media URLs, hashtags, is_retweet, is_quote.

## Prerequisites

- Python 3.8+
- `websockets` (usually pre-installed, or `pip install websockets`)
- Chrome running with remote debugging:

```bash
/Applications/Google\ Chrome.app/Contents/MacOS/Google\ Chrome \
  --remote-debugging-port=9222 \
  --user-data-dir="$HOME/Chrome-Profiles/twitter" &
```

Then log into Twitter in that Chrome window.

## Usage

### Home timeline

```bash
# Collect 500 tweets from For You
python3 scraper.py -n 500

# Collect from Following tab
python3 scraper.py -n 500 --following

# No limit (stops when pool exhausted)
python3 scraper.py -n 99999
```

### User timelines

```bash
# Single user
python3 user_scraper.py @elonmusk

# Multiple users
python3 user_scraper.py @user1 @user2 @user3

# With tweet limit per user
python3 user_scraper.py @elonmusk -n 100
```

### Output

Results saved to `output/` as both `.jsonl` (real-time) and `.json` (final).

Stats printed at the end: total tweets, engagement averages, language distribution, top 10 by likes.

## How it works

1. Connects to Chrome DevTools Protocol via WebSocket (port 9222)
2. Navigates to `x.com/home` (or user profile)
3. Enables `Network` domain, listens for `HomeTimeline`/`UserTweets` GraphQL requests
4. Captures the request URL, headers, variables, and features
5. Uses `Runtime.evaluate` to run `fetch()` in page context with the captured auth
6. Paginates by extracting cursor from each response
7. Deduplicates by tweet ID across all pages

No cookies are exported. No tokens are hardcoded (except Twitter's public Bearer token which is the same for everyone). Auth comes from your logged-in Chrome session.

## Rate limits

Home timeline: ~150 requests per 15 minutes. At 3s interval, you can collect ~1500 tweets before hitting the limit.

User timeline: more lenient. 5 users x 3200 tweets each is fine in one session.

## License

MIT
