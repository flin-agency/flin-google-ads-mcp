# flin-google-ads-mcp

Read-only Google Ads reporting in Claude Desktop.

## Start on Mac (Apple Silicon M1 or newer)

1. [Download the Mac extension](https://github.com/flin-agency/flin-google-ads-mcp/releases/latest/download/flin-google-ads-mcp.mcpb). The same package also supports Intel Macs.
2. In Claude Desktop, open **Settings → Extensions → Advanced settings → Install Extension…** and select the `.mcpb` file. Use a Claude version supporting the MCPB UV runtime.
3. Enter the **OAuth Desktop app client ID and client secret** supplied by your administrator/password manager. Customer and manager IDs are optional. An existing refresh token belongs in its sensitive settings field, never in chat.
4. Enable the extension. Without an existing token, ask Claude to run `get_auth_url`, open (or copy) the Google link in the browser profile you want to use on this Mac, choose the authorised Google account and approve. The MCP does not open a browser; the local callback saves the token automatically.
5. Run `connection_status` for a local setup check, then `connection_status(check_live=true)` to test Google Ads access. Run `list_accessible_customers`, select your account and ask for `get_campaigns` with that customer ID and `limit=5`.

The **extension version** describes the installed starter/settings. `connection_status.server_version` is the **running server version**. The new starter updates to stable `>=0.1.13,<0.2` servers at the next restart; it excludes prereleases. Running sessions, settings and local tokens are preserved. Import the current package once to remove the old developer-token field and give older starters this boundary; future starter/UI changes can also require an import. Existing 0.1.12 starters still receive this server update; 0.1.10/0.1.11 starters do too, but have no upper version bound.

Internet is required at startup. There is no automatic offline fallback. See [setup, update limits and recovery](docs/claude-desktop-mac.md); versioned packages remain on the [release page](https://github.com/flin-agency/flin-google-ads-mcp/releases/latest).

[Privacy](PRIVACY.md) · [Security](SECURITY.md) · [Support](SUPPORT.md)

## Why this server

- Read-only by design
- No create/update/delete campaign operations
- Browser sign-in automatically captures and stores the refresh token; access tokens renew automatically
- Easy local testing with MCP Inspector

## Exposed MCP tools

- `connection_status` (local by default; optional explicit live check)
- `health_check`
- `list_accessible_customers`
- `get_customer_clients`
- `find_customer_clients`
- `get_campaigns`
- `get_ad_groups`
- `get_ads`
- `get_insights`
- `get_conversion_insights`
- `get_keywords`
- `get_search_terms`
- `get_change_events`
- `auth_status`
- `get_auth_url`
- `save_refresh_token_from_code`
- `clear_auth_token`

`get_ads` includes RSA content fields (headlines/descriptions/paths/final URLs) when available.

`get_insights` supports:
- `campaign`
- `ad_group`
- `ad`
- `customer` (account-level metrics)
- `account` (alias of `customer`)

`get_search_terms` is backed by `search_term_view`, so it returns actual user search terms rather than configured keywords. Pass `segment_by_date=true` when you need daily search-term rows with a `date` field instead of one aggregate row per search term for the requested range.

Search-term conversion filters:

- `conversion_action_id`
- `conversion_action_name`

Search-term optional segmentation:

- `segment_by_date`

`get_change_events` is backed by the Google Ads `change_event` resource. It returns recent account changes with user, client type, changed resource, operation, changed field paths, and old/new values where the API returns them. Google Ads requires a finite `change_event.change_date_time` window within the past 30 days and a `LIMIT`; pass `start_date` and `end_date` as `YYYY-MM-DD`.

Example:

```json
{
  "tool": "get_change_events",
  "args": {
    "customer_id": "1234567890",
    "login_customer_id": "0987654321",
    "start_date": "2026-06-01",
    "end_date": "2026-06-15",
    "resource_type": "CAMPAIGN",
    "limit": 50
  }
}
```

## Conversion insights

Use `get_conversion_insights` when you need conversion-only reporting by day or conversion action, for example "which campaigns had lead conversions each day last week."

It supports the same levels as `get_insights`:
- `campaign`
- `ad_group`
- `ad`
- `customer` (account-level metrics)
- `account` (alias of `customer`)

Optional segmentation:
- `segment_by_date`
- `segment_by_conversion_action`

Optional conversion-action filters:

- `conversion_action_id`
- `conversion_action_name`

Rules:
- pass at most one of the two parameters
- `conversion_action_id` must be a Google Ads resource name such as `customers/1234567890/conversionActions/555`
- `conversion_action_name` matches `segments.conversion_action_name`
- `get_conversion_insights` returns only `metrics.conversions` and `metrics.conversions_value`

Use `get_insights` for general performance metrics such as impressions, clicks, CTR, CPC, and cost. Use `get_conversion_insights` for conversion-action or daily conversion breakdowns.

## Developer requirements

1. Python 3.10+
2. Node.js v25.8.1+ (only for MCP Inspector testing)
3. Google Ads API credentials:
- `GOOGLE_ADS_CLIENT_ID`
- `GOOGLE_ADS_CLIENT_SECRET`

No developer token is required. Google [sunset developer tokens on September 9, 2026](https://developers.google.com/google-ads/api/docs/api-policy/developer-token); API access is managed by the Google Cloud project that owns these OAuth credentials. Enable the Google Ads API in that project and verify its access level in the [Google Cloud Console](https://console.cloud.google.com/apis/api/googleads.googleapis.com/overview). Production accounts require Explorer access or higher, as well as the signed-in user's Google Ads account permissions.

Server 0.1.13 and later ignore any existing `GOOGLE_ADS_DEVELOPER_TOKEN` setting, so old configurations keep working. You can remove it without changing your OAuth credentials or saved refresh token. The included `google-ads>=35.0.0,<36` SDK supports requests without a developer token.

Optional:

- `GOOGLE_ADS_REFRESH_TOKEN` (backwards-compatible override; normally generated with MCP auth tools)
- `GOOGLE_ADS_AUTH_FILE` (defaults to `~/.config/flin-google-ads-mcp/auth.json`)
- `GOOGLE_ADS_OAUTH_REDIRECT_URI` (optional loopback callback override; automatic sign-in defaults to `http://127.0.0.1:<available-port>/`)
- `GOOGLE_ADS_LOGIN_CUSTOMER_ID`
- `GOOGLE_ADS_CUSTOMER_ID` (default customer if no `customer_id` argument is passed)
- `GOOGLE_ADS_USE_PROTO_PLUS` (`true` by default)

For MCC flows, you can also pass `login_customer_id` directly per tool call.

## Auth flow

The MCP client config no longer needs `GOOGLE_ADS_REFRESH_TOKEN`.

1. Configure `GOOGLE_ADS_CLIENT_ID` and `GOOGLE_ADS_CLIENT_SECRET`.
2. Run `auth_status`.
3. If it reports `missing_refresh_token`, run `get_auth_url`.
4. Open the returned `authorization_url` (`auth_url` is still supported) yourself or paste it into the browser profile you want to use **on the same computer**. Google asks you to choose the account before approving access. Keep the MCP server running and finish within ten minutes. The browser confirms success; the local callback stores the refresh token without pasting any code or callback URL into chat.
5. Run `connection_status`, then `connection_status(check_live=true)` and `list_accessible_customers` to verify live account access. Choose the customer account for your first report.

The stored refresh token is written to `~/.config/flin-google-ads-mcp/auth.json` by default and is never returned by MCP tools. The Google client automatically renews access tokens using that refresh token. Stored credentials survive restarts; expired or revoked refresh tokens require another browser sign-in.

`auth_status` includes `oauth_flow_status` for pending, successful, denied, expired or failed sign-ins. A new `get_auth_url` cancels the previous flow. The temporary HTTP receiver binds only to loopback, validates state and PKCE, and closes after completion or ten minutes. `clear_auth_token` also cancels pending sign-in. A configured callback port must be free; leave `GOOGLE_ADS_OAUTH_REDIRECT_URI` unset to select an available port. This automatic flow requires the browser and MCP server to run on the same computer.

An existing refresh token can still be supplied through the extension's sensitive field or `GOOGLE_ADS_REFRESH_TOKEN`; it takes precedence over the file, so remove a stale override before reauthorizing. `save_refresh_token_from_code` remains a legacy manual fallback, not a required setup step.


## Quick flow: "Example Customer spend yesterday"

1. Find the subaccount by name under the manager:

```json
{
  "tool": "find_customer_clients",
  "args": {
    "manager_customer_id": "0987654321",
    "login_customer_id": "0987654321",
    "name_query": "Example Customer",
    "direct_only": false,
    "include_hidden": false,
    "include_self": false,
    "status": "ALL",
    "limit": 50
  }
}
```

2. Use the returned `client_customer_id` with account-level insights:

```json
{
  "tool": "get_insights",
  "args": {
    "customer_id": "1234567890",
    "login_customer_id": "0987654321",
    "level": "account",
    "date_range": "YESTERDAY",
    "limit": 10
  }
}
```

## Date ranges

`get_insights`, `get_conversion_insights`, `get_keywords`, and `get_search_terms` support:

- `TODAY`
- `YESTERDAY`
- `THIS_WEEK_MON_TODAY`
- `THIS_WEEK_SUN_TODAY`
- `LAST_WEEK_MON_SUN`
- `LAST_WEEK_SUN_SAT`
- `LAST_7_DAYS`
- `LAST_14_DAYS`
- `LAST_30_DAYS`
- `LAST_60_DAYS`
- `LAST_90_DAYS`
- `THIS_MONTH`
- `LAST_MONTH`
- `CUSTOM` (requires `start_date` and `end_date` in `YYYY-MM-DD`)

## Quickstart (from source)

```bash
uv sync --extra dev
cp .env.example .env
# Fill .env values
uv run flin-google-ads-mcp
```

## Quickstart (as published package)

```bash
uvx --prerelease disallow --from "flin-google-ads-mcp>=0.1.13,<0.2" flin-google-ads-mcp
```

## Developer configuration (published via uvx)

```json
{
  "mcpServers": {
    "flin-google-ads-mcp": {
      "command": "uvx",
      "args": ["--prerelease", "disallow", "--from", "flin-google-ads-mcp>=0.1.13,<0.2", "flin-google-ads-mcp"],
      "env": {
        "GOOGLE_ADS_CLIENT_ID": "xxx",
        "GOOGLE_ADS_CLIENT_SECRET": "xxx",
        "GOOGLE_ADS_CUSTOMER_ID": "1234567890",
        "GOOGLE_ADS_LOGIN_CUSTOMER_ID": "1234567890"
      }
    }
  }
}
```

## Claude integration (local development)

```json
{
  "mcpServers": {
    "flin-google-ads-mcp-local": {
      "command": "uv",
      "args": [
        "run",
        "--directory",
        "/absolute/path/to/flin-google-ads-mcp",
        "flin-google-ads-mcp"
      ],
      "env": {
        "GOOGLE_ADS_CLIENT_ID": "xxx",
        "GOOGLE_ADS_CLIENT_SECRET": "xxx",
        "GOOGLE_ADS_CUSTOMER_ID": "1234567890",
        "GOOGLE_ADS_LOGIN_CUSTOMER_ID": "0987654321"
      }
    }
  }
}
```

## How to test

Detailed guide: [docs/testing.md](docs/testing.md)
- Release checklist: [docs/release.md](docs/release.md)

Operational usage guide:
- [docs/mcp-usage-guide.md](docs/mcp-usage-guide.md)

Fast path:

```bash
uv sync --extra dev
python3 -m pytest
python3 -m compileall src
```

Then run live smoke tests with MCP Inspector (see the testing guide).

## Release on GitHub + PyPI

This repository publishes automatically with GitHub Actions:
- CI: `.github/workflows/ci.yml`
- Release: `.github/workflows/release.yml` (triggered by git tags `v*`)

### 1) Configure PyPI Trusted Publisher (one-time)

In PyPI project settings for `flin-google-ads-mcp`, add a Trusted Publisher with:

- Owner: `flin-agency`
- Repository: `flin-google-ads-mcp`
- Workflow: `release.yml`
- Environment: `pypi`

### 2) Cut a release

Follow [the release checklist](docs/release.md) to keep the server, starter, stable download alias and published packages in sync.

Every `v*` release automatically builds and tests both packages, publishes to PyPI using OIDC, verifies the published files and the extension startup against PyPI, then publishes the Mac MCPB and Python packages to GitHub. See [the release checklist](docs/release.md).

## CI

GitHub Actions validates:

- unit tests
- import/compile checks
- package build
