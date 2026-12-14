# Ad Performance MCP Server

Ask Claude about your ad performance in plain English. This small Python server gives Claude **six read-only tools** that pull campaign metrics, compare periods and flag ad sets that waste money, across **Meta, Google and TikTok**: each one alone, or all three together.

> **Demo data is made up.** Never commit real client data, and say clearly in videos and posts when you are showing demo data.

## The problem

Weekly reporting means exporting from three platforms, calculating CTR, CPA and ROAS by hand, and spotting problems by eye. This server lets Claude do it from a question like:

> "Which ad sets are wasting the most money in the last 30 days if my target CPA is 100?"

## How it works

```mermaid
flowchart LR
    U[You] --> C[Claude Desktop]
    C -- MCP over stdio --> S["server.py: 6 read-only tools"]
    S --> M["metrics.py: CTR, CPC, CPA, ROAS"]
    S --> D[("cache/ files or demo data")]
    R["refresh_*_cache.py"] -- read-only API calls --> A["Meta / Google / TikTok"]
    R --> D
```

The server itself never calls an ad platform. Separate refresh scripts download your data to `cache/`, and the server reads those files.

## Tools

| Tool | What it does |
|---|---|
| `get_data_info` | Which data you are looking at (demo or live), platforms, date range, last refresh |
| `list_campaigns` | Campaigns, platforms and ad sets |
| `get_campaign_metrics` | Spend, clicks, conversions, revenue, CTR, CPC, CPA, ROAS for one campaign and date range |
| `compare_periods` | Two periods side by side with percent change |
| `find_underperformers` | Ad sets with no conversions or CPA above your target, ranked by wasted spend |
| `weekly_summary` | 7-day totals, results by platform, best and worst campaign, change vs previous week |

**Meta only, Google only, TikTok only, or all together:** every tool takes `platform` ("Meta", "Google", "TikTok", or empty for everything that is loaded). Most also take `name_contains` to focus on one client. This works the same for demo and live data.

## Setup (Windows PowerShell)

Requires Python 3.10 or newer. Run these in the project folder, one at a time:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
python generate_data.py              # creates data/ads_sample.csv (only for DATA_SOURCE=csv)
python tests/test_metrics.py         # checks the math
python tests/test_server_safety.py   # checks validation and read-only behaviour
python run_tests.py                  # runs all the tests above in one go
python try_tools.py                  # runs every tool once
```

Using uv instead? `uv venv`, then `uv pip install -r requirements.txt`.

## Connect to Claude Desktop

```powershell
python make_claude_config.py
```

This prints the config with your real paths. Add it to `claude_desktop_config.json`, quit Claude completely from the system tray, reopen it, and start a **new chat**. Run `python check_setup.py` if the tools do not appear.

## Safe by design

- **Read-only.** There are no tools that change budgets, pause ads or write files. A test (`tests/test_server_safety.py`) checks that tools never change the data and that tool names and code stay read-only.
- **Validated input.** Bad dates, reversed ranges, unknown campaigns and bad numbers return clear errors. Unknown campaign names come with suggestions, and "no data" errors show the available date range.
- **Secrets stay out of Git.** Settings go in `.env` (copy `.env.example`). `.env` is in `.gitignore`.
- **Logging to stderr only.** Printing to stdout would break the MCP connection.

## Use your own data

Any CSV with these columns works: `date, platform, campaign, adset, spend, impressions, clicks, conversions, revenue`. Set `ADS_DATA_FILE` in `.env`:

```
ADS_DATA_FILE=C:\path\to\your_export.csv
```

Use anonymized data only.

## Demo mode (for videos and screenshots)

Set `DATA_SOURCE=demo` in `.env` and restart Claude. The server makes up 90 days of ad data in memory, ending yesterday, so "last week" works. Every campaign name ends with `(demo)`.

| Client | Business | Platforms | A "result" is | Typical cost per result |
|---|---|---|---|---|
| **Star Real Estate** | Dubai property | Meta, Google, TikTok | a lead | about $5-21 Meta, $39-111 Google, $17-35 TikTok |
| **Minky Fashion Store** | E-commerce | Meta, Google, TikTok | an order | Google has the best ROAS, Meta is solid, TikTok is cheap reach but weaker sales |
| **PrimeCare Clinic** | Doctor and clinic bookings | Meta, Google, TikTok | a booked appointment | about $69 Meta, $86 Google, $93 TikTok |

For Star Real Estate and PrimeCare Clinic the platforms do not know what a lead or booking is worth, so `revenue` is an **assumed value per lead or booking**, and ROAS there is an estimate.

The data has stories to find: audience fatigue, a budget increase, paused ad sets, a viral TikTok video, weekday and payday patterns, and sale-day spikes for Minky.

Prompts for a demo video:

1. "Show data info."
2. "Compare Meta, Google and TikTok for Star Real Estate last week. Which is cheapest per lead?"
3. "Which PrimeCare Clinic ad sets cost more than $120 per booked appointment?"
4. "Give me last week's summary for Minky Fashion Store on TikTok only, then Meta only."
5. "Which ad sets waste the most money across all three platforms if my target CPA is 60?"
6. "One short report across Meta, Google and TikTok for all three clients."

## Demo or live? They never mix

`DATA_SOURCE` in `.env` decides what Claude sees:

| `DATA_SOURCE` | What Claude sees | Needs |
|---|---|---|
| `csv` | The sample file | nothing |
| `demo` | Made-up Star Real Estate, Minky Fashion Store, PrimeCare Clinic on all three platforms | nothing |
| `meta` | Your real Meta data only | `refresh_meta_cache.py` |
| `google` | Your real Google Ads data only | `refresh_google_cache.py` |
| `tiktok` | Your real TikTok data only | `refresh_tiktok_cache.py` |
| `all` | Real Meta + Google + TikTok together | all three refresh scripts |
| `meta,tiktok` (any list) | Just the live platforms you list | their refresh scripts |

Demo data lives only in memory, and demo code is never loaded in live modes (tests prove it). With `all`, you can still ask for one platform: "Meta only", "Google only", "TikTok only", or "all three". If one platform has no cache yet, the others still work and `get_data_info` tells you which refresh to run.

Check your setup any time (it never prints your tokens):

```powershell
.\.venv\Scripts\python.exe go_live_check.py
```

Refresh all platforms at once: `python refresh_all.py --days 90 --force` (if one fails, the others still run).

## Live data (read-only)

Always: copy `.env.example` to `.env`, fill in the keys, run the refresh script (start with `--days 7 --force`, then `--days 90`), set `DATA_SOURCE`, run `go_live_check.py`, restart Claude from the system tray, and open a **new chat**.

### Meta

1. In Meta Business Settings, create a **system user**, assign your ad account, and generate a token with only **`ads_read`** (not `ads_management`).
2. In `.env`: `META_ACCESS_TOKEN`, `META_AD_ACCOUNT_ID` (digits), `META_CONVERSION=lead` or `purchase`.
3. `python refresh_meta_cache.py --days 90`. Then `DATA_SOURCE=meta`.

### Google Ads

1. Give the Google user you sign in with **Read only** access to the account (Google has no read-only API scope, so this is your safety net).
2. Enable the Google Ads API in Google Cloud and create an OAuth client. You need client ID, client secret and a **refresh token** (scope `https://www.googleapis.com/auth/adwords`).
3. In `.env`: `GOOGLE_ADS_CLIENT_ID`, `GOOGLE_ADS_CLIENT_SECRET`, `GOOGLE_ADS_REFRESH_TOKEN`, `GOOGLE_ADS_CUSTOMER_ID`. Add `GOOGLE_ADS_LOGIN_CUSTOMER_ID` if the account sits under a manager (MCC), and `GOOGLE_ADS_DEVELOPER_TOKEN` only if Google asks for one.
4. `python refresh_google_cache.py --days 90`. Then `DATA_SOURCE=google`. Performance Max shows at campaign level, labelled "(Performance Max)".

### TikTok

1. In the TikTok for Business developer portal, create an app with **reporting (read) access** and get an access token for your advertiser account.
2. In `.env`: `TIKTOK_ACCESS_TOKEN`, `TIKTOK_ADVERTISER_ID` (digits; Ads Manager calls it "Ad Account ID"). Set `TIKTOK_CONVERSION_METRIC` to the result you care about (default `conversion`). `TIKTOK_REVENUE_METRIC` is optional.
3. `python refresh_tiktok_cache.py --days 90`. Then `DATA_SOURCE=tiktok`.

The TikTok and Google MCP connectors you added to Claude are separate. This server uses its own loaders so all three platforms share one format and one set of tools.

### Read this before trusting the numbers

Each platform counts conversions differently, so compare with care and use the same currency across accounts. Check one campaign against each platform's own dashboard before you trust totals. **Never commit real ad data or tokens.** If a token leaks, revoke it in that platform's settings.

## Troubleshooting (Windows)

- **`No module named 'mcp.server.fastmcp'`:** MCP Python SDK 2.x renamed `FastMCP` to `MCPServer`. `server.py` handles both, and `requirements.txt` pins `mcp[cli]<2`.
- **`.venv\Scripts\activate` fails in PowerShell:** start the path with `.\` and use `Activate.ps1`.
- **Claude says it cannot see your campaigns:** the server is not loaded. Windows Store builds of Claude can keep their config in `%LOCALAPPDATA%\Claude-Data\claude_pzs8sxrjxfjjc\claude_desktop_config.json` instead of `%APPDATA%\Claude`. Run `python check_setup.py` to find the right folder.
- **Edit Config or Developer is missing:** you can edit the config file directly with `python make_claude_config.py --merge "<path>"`.

## Results (fill in with your own numbers)

| Task | By hand | With the server |
|---|---|---|
| Weekly performance report | [X] min | [Y] min |

## Roadmap

- [x] Meta, Google Ads and TikTok loaders (read-only)
- [x] Demo mode with three realistic clients
- [ ] Demo video
