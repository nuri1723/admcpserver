# Ad Performance MCP Server

Ask Claude about your ad performance in plain English. This small Python server gives Claude five **read-only** tools that pull campaign metrics, compare periods, and flag ad sets that waste money.

> **The included data is synthetic.** Never commit real client data.

## The problem

Weekly performance reporting means exporting data from several platforms, calculating CTR, CPA and ROAS by hand, and spotting problems by eye. This server lets Claude do the lookups and calculations from a question like:

> "Which ad sets are wasting the most money in the last 30 days if my target CPA is 100?"

## How it works

```mermaid
flowchart LR
    U[You] --> C[Claude Desktop]
    C -- MCP over stdio --> S["server.py: 5 read-only tools"]
    S --> M["metrics.py: CTR, CPC, CPA, ROAS"]
    S --> D[("data/ads_sample.csv")]
    D -. phase 2 .-> A["Google Ads / Meta APIs (read-only)"]
```

## Tools

| Tool | What it does |
|---|---|
| `list_campaigns` | Campaigns, platforms, ad sets and the date range of the data |
| `get_campaign_metrics` | Spend, clicks, conversions, revenue, CTR, CPC, CPA, ROAS for one campaign and date range |
| `compare_periods` | Two periods side by side with percent change |
| `find_underperformers` | Ad sets with no conversions or CPA above your target, ranked by wasted spend |
| `weekly_summary` | 7-day totals, results by platform, best and worst campaign, change vs previous week |

## Example prompts (sample data covers 1 Aug to 29 Oct 2026)

- "List my campaigns."
- "Give me a weekly summary starting 2026-10-23."
- "Which ad sets are wasting the most money if my target CPA is 100?"
- "Compare Retargeting - Site Visitors for 4 Sep to 1 Oct against 2 Oct to 29 Oct."
- "How did Search - Brand do from 1 to 7 October 2026?"

## Setup (Windows PowerShell)

Requires Python 3.10 or newer. Run these in the project folder, one at a time:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
python generate_data.py              # creates data/ads_sample.csv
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

## Live Meta (Facebook) Ads data (read-only)

The server itself never calls Meta. A separate script downloads your ad data into `cache/meta_insights.csv`, and the server reads that file. Your token is only used by the script, and `cache/` and `.env` are in `.gitignore`.

1. In Meta Business Settings, create a **system user**, assign your ad account to it, and generate a token with only the **`ads_read`** permission.
2. Copy `.env.example` to `.env` and fill in:

   ```
   DATA_SOURCE=meta
   META_ACCESS_TOKEN=your_token
   META_AD_ACCOUNT_ID=1234567890
   META_CONVERSION=lead        # or purchase
   ```
3. Download the data (last 90 days, ending yesterday):

   ```powershell
   python refresh_meta_cache.py --days 90
   ```
4. Restart Claude and ask: "Use the ad-performance tool to show data info." Then ask your normal questions.
5. Run step 3 again whenever you want fresh numbers (`--force` skips the 1-hour cache check).

Rate limits are handled with waiting and retries. Numbers use the Ads Manager attribution setting. Check a campaign against Ads Manager before you trust the totals. To go back to the sample data, set `DATA_SOURCE=csv`.

**Never commit real ad data or tokens.** If a token leaks, revoke it in Meta Business Settings.

Google Ads is the next data source on the roadmap.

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

- [ ] Google Ads API loader (read-only)
- [x] Meta Marketing API loader (read-only)
- [ ] Response caching and rate-limit retries
- [ ] Demo video
