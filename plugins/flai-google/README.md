# 📊 Flai Google | Google Analytics 4 & Google Ads for Claude

**Open-source marketing analytics · Read-only MCP · By FlaiData**

Flai Google connects your Google Analytics 4 (GA4) and Google Ads accounts to Claude Code and compatible local AI agents. Ask questions about campaign performance, ad spend, traffic, landing pages, and conversions using the Google accounts you already have access to.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🔹 What you can analyze

- **Google Ads** — compare spend, clicks, CPC and conversions by campaign or reporting period.
- **Google Analytics 4** — examine sessions, traffic sources, landing page performance and key events.
- **Google Ads account audit** — check conversion tracking, budgets and impression share, bidding, network and location settings, Quality Score, ads and assets, then get a short list of fixes in order.
- **Wasted spend and search terms** — find Search and Performance Max queries that cost money without converting, and draft negative keywords to apply yourself.
- **GA4 key event check** — see which key events are defined, which stopped firing and what to verify before trusting the numbers.
- **Cross-platform reporting** — compare paid-search performance in Ads with sessions and key events in GA4. Keep each platform’s attribution and conversion definitions visible.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## ⚙️ How it works

| Component | What it does |
| --- | --- |
| `analytics` MCP server | Reads available GA4 properties and runs analytics reports |
| `ads` MCP server | Lists accessible Ads accounts and runs read-only queries |
| `google-reporting` skill | Guides account selection, date comparisons and interpretation of results |
| `google-ads-account-audit` skill | Audits measurement, campaigns, settings, keywords, ads and automation, and ranks the fixes |
| `google-ads-wasted-spend` skill | Reviews search terms and keywords, separates proven waste from too little data, drafts negative keywords |
| `ga4-key-event-check` skill | Checks key event setup and recent volume, and lists what to verify |

The Google MCP servers run locally using credentials you configure. Setup requires Python 3.11+, Google API access, and permission to read the relevant properties or accounts. The documented setup supports macOS and Linux. Claude’s web interface cannot start the local MCP servers.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🧭 Developer and project engineering

**FlaiData · Developer.** FlaiData builds open-source tools that bring marketing data into the AI workspace. Flai Google gives analysts, performance marketers and teams a way to investigate campaign results with the Google access they already control.

**Project engineer · MCP integration and reporting.** The project engineer built the local integration around two separate Google connections and turned reporting habits into a reusable skill: verify the account, compare complete periods of equal length, and keep Ads conversions distinct from GA4 key events. That discipline matters most when both platforms seem to tell different stories about the same campaign.

━━━━━━━━━━━━━━━━━━━━━━━━━━

## ℹ️ Access and limitations

- The plugin exposes read-only reporting tools. It does not edit campaigns, bids or budgets.
- Google controls account access and API quotas. The Google Ads OAuth scope can allow writes outside this plugin.
- Google and your AI client process data under their own policies. FlaiData does not operate a hosted proxy for this plugin.
- The plugin is free and open source. AI subscriptions and third-party service requirements may apply.

[Claude Directory](https://claude.ai/plugins/id/40ea8484-a5d7-4229-bc8b-a0a93047ecbc%40anthropic-plugin-directory) · [Privacy policy](https://github.com/FlaiData/google-analytics-ads-ai/blob/main/plugins/flai-google/PRIVACY.md) · [Support](https://github.com/FlaiData/google-analytics-ads-ai/issues)

## Set up Google access

You need Python 3.11+, a Google Cloud project with the appropriate API access, and access to your GA4 property and Google Ads account. Follow the detailed [Google connection guide](https://github.com/FlaiData/google-analytics-ads-ai/blob/main/docs/MCP_SETUP.md) through creating separate credentials and `~/.config/flai-google/profile.json`. Google Ads production access may require an application. Google authorization and access approval may require your administrator.

In a macOS or Linux terminal, install the pinned upstream MCP packages into a dedicated virtual environment:

```sh
mkdir -p "$HOME/.config/flai-google"
chmod 700 "$HOME/.config/flai-google"
python3 -m venv "$HOME/.config/flai-google/venv"
"$HOME/.config/flai-google/venv/bin/python" -m pip install 'analytics-mcp==1.1.0' 'google-ads-mcp==0.0.6'
```

Keep your private profile and credential files outside any repository with permissions `600`, and never paste their contents into an assistant. The guide explains how to obtain separate Google identities, configure the developer token, and create the profile. Both MCP servers use this local profile. This plugin currently supports macOS/Linux local execution; it does not run on remote or web clients without an equivalent environment.

## Install for Codex

```sh
codex plugin marketplace add https://github.com/FlaiData/google-analytics-ads-ai.git
codex plugin add flai-google@flaidata-google-tools
```

Alternatively open the project's marketplace in the Codex desktop Plugins directory and install FlaiData Google Insights. Start a fresh session. To refresh the marketplace use `codex plugin marketplace upgrade flaidata-google-tools`, then follow your Codex client's plugin update instructions. Existing plugins and credentials remain yours; do not overwrite their configuration.

## Install for Claude Code

```sh
claude plugin marketplace add FlaiData/google-analytics-ads-ai
claude plugin install flai-google@flaidata-google-tools
```

Restart Claude Code and use `/mcp` to check both connections. To update, run `claude plugin marketplace update flaidata-google-tools` followed by `claude plugin update flai-google@flaidata-google-tools`, and restart Claude Code.

## Try it

Ask: “Show the Google Ads campaigns I can access, then compare the last three full days against the preceding three full days.” Check the chosen account, dates, time zone and currency. Also ask: “Compare landing page traffic and conversion events in GA4 over the last seven full days.” For a combined comparison, ask: “Compare Google Ads spend and conversions with GA4 paid-search sessions and key events over the last seven complete days, and explain any differences in attribution.” Data interpretations and attribution differ between platforms.

For the focused checks, ask: “Audit my Google Ads account for the last 30 days,” “Find wasted spend in my Google Ads search terms and suggest negative keywords,” or “Check my GA4 key events: did any tracking break in the last 28 days?” Negative keywords are suggested as text; you add them in Google Ads.

The plugin does not change advertising campaigns or budgets and does not create scheduled Slack reports. The repository's separate GA4 Slack reporter is optional and requires its own setup and an always-on machine. A successful plugin install does not mean that Google's API or account permissions have been granted. No client credentials are included. This independent project is not endorsed by Google, OpenAI or Anthropic.

## TLS troubleshooting

If a real request fails with a certificate verification error, see [TLS diagnostics and an optional approved CA bundle](../../docs/MCP_SETUP.md#tls-certificate-errors-diagnose-before-changing-trust). A CA bundle does not configure a proxy or guarantee a fix.
