# Flai Google Privacy Policy

This policy describes the Flai Google plugin (`flai-google`) published by FlaiData, including its two local Google MCP connections and its reporting skill. The plugin is designed for read-only analysis of Google Analytics 4 and Google Ads data in a user's AI client.

## Data processed and why

- **Account configuration and authentication.** The plugin reads the local profile and credential files that you configure, including Google credentials, project and account identifiers, and an optional Google Ads developer token. These are used to authenticate and route requests to the selected Google service. Credential files can contain personal identifiers. The launcher checks file permissions and does not print credential contents.
- **Queries and results.** When you request analysis, your AI client passes the relevant parameters to the Google MCP server on your computer. The server retrieves account, property, campaign, performance, or other reporting data available through your Google permissions. Depending on the fields and account data you request, the results may contain personal or confidential information. Results are returned to your AI client so it can answer your request.
- **Troubleshooting.** Optional connectivity diagnostics perform unauthenticated network checks against Google endpoints. Do not include credentials or personal or confidential account data in diagnostic reports or public support requests.

## Where data goes

The plugin runs locally and uses the separately installed, pinned official Google Analytics and Google Ads MCP packages. The selected MCP server uses your Google credentials to communicate with Google APIs. Your AI client receives tool results through local standard input/output and may process them using its own service. FlaiData does not operate a hosted proxy for the plugin, receive your Google credentials or reporting results, or send them to a separate FlaiData service. The reporting skill does not instruct the assistant to send data to other services. The optional Slack reporter elsewhere in the repository is a separate workflow and is not included in the plugin.

Google and your AI provider process information under their own applicable terms and privacy policies. For more information, see [Google Privacy Policy](https://policies.google.com/privacy) and [Anthropic Privacy Policy](https://www.anthropic.com/legal/privacy). If you use another AI client, consult its privacy policy as well.

## Retention and control

The plugin does not maintain a hosted database or collect analytics telemetry, conversation history, or reporting results for FlaiData. FlaiData does not retain data it receives from Claude through this plugin because the plugin sends no such data to FlaiData. Your setup profile and Google credential files remain on your computer until you remove them. Google and your AI client may separately retain data under their own policies and settings. Local client or diagnostic logs may also contain information depending on your configuration. You can stop using the plugin, remove its local configuration, delete local credentials, and revoke or restrict Google access through your Google account or administrator. Manage or delete conversation data using your AI client's controls.

## Security and intended audience

The plugin is intended for adult users managing or analyzing authorized business accounts. It configures both MCP connections for reading and does not expose general campaign or budget modification tools. Use dedicated Google identities with minimum required permissions, keep credentials private, and avoid passing unnecessary personal information into your AI client. The Google Ads OAuth scope itself can permit changes, so Google account permissions are an important additional safeguard.

## Contact and changes

If you have a question about this policy, privacy controls, or plugin behavior, contact FlaiData through the [project support channel](https://github.com/FlaiData/google-analytics-ads-ai/issues). Do not post secrets, private account data, or personal information in public issues. For security or sensitive privacy concerns, request a private contact route without including the sensitive details. Updates to this policy will be published with the project at [this policy URL](https://github.com/FlaiData/google-analytics-ads-ai/blob/main/plugins/flai-google/PRIVACY.md).
