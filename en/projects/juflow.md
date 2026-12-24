> For AI agents: the complete documentation index is available at /en/llms.txt, the full documentation bundle is available at /en/llms-full.txt.

# JuFlow: aggregate subscriptions and notifications

[Project README and source](https://github.com/rockbenben/juflow)

Follow several content platforms in one reader.

## Start with one subscription

1. Follow the Docker Compose instructions, generate configuration and start the service. Do not expose development database ports.
2. Sign in, select Add subscription, and paste the author's profile URL; WeChat accounts can be entered by name.
3. Select a reasonable refresh interval. Confirm the correct author and content before adding more or importing OPML.
4. Configure WeCom, Telegram or email in Settings → Notifications. Verify a source before setting quiet hours.

## Errors and account security

For sites requiring cookies, sign in normally. Cookies are sensitive: use a server you trust. If one source fails, check its URL, login, service restrictions and refresh interval. If all stop, inspect the worker and scheduler. Administrators should trust adapter code before installing; restart the worker as documented. OPML backs up subscriptions, not full articles or credentials.
