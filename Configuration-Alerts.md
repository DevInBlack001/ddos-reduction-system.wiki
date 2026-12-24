# Alerts

> Covers **2.x** (current) and **1.x** (previous). Sensor flags live on the main
> [Configuration](Configuration) page; this page covers Discord, Email,
> Telegram and the custom webhook.

Configured on the dashboard's alerts page, stored in
`stage2/alerts_config.json` with owner only permissions. Four channels,
each independently enabled, all going through the same bounded background
queue, so a slow or hanging send cannot stall detection.

**Discord** needs a webhook URL from your server's own integration
settings.

**Email** uses SMTP with STARTTLS. For Gmail you need an app password,
separate from your account password; getting one requires two factor
authentication to be enabled on the account first.

**Telegram** (1.8.0) needs a bot token and a chat ID. Create the bot
through Telegram's own `@BotFather`, add it to the target chat or channel,
and use that chat's ID here.

**Custom Webhook** (1.8.0) posts one fixed JSON body to a URL you give,
with optional extra HTTP headers for an `Authorization` or API key
header. The body carries `subject`, `message`, `text`, and `title`
fields together, covering what a Slack- or Teams-compatible incoming
webhook, ntfy, or a custom receiver each expect. A receiver with its
own payload shape (PagerDuty's Events API, for instance) needs a small
adapter of your own in front of it.

A credential field (`discord_webhook_url`, `smtp_app_password`,
`telegram_bot_token`, `webhook_url`, and the custom webhook's header
values) is not returned by the config API once saved. The dashboard's
"leave blank to keep the current one" pattern is how each gets updated
without re-sending it every time. Any logged error also strips these
same values before it's shown anywhere.

Alerts fire on classification changes into and out of an attack state,
and on hard blocks. Repeats for the same address are suppressed for as
long as the block lasts. Soft rate limits do not alert, since under
load they would fire constantly. Since 1.8.0, a [playbook's](Playbooks) `notify`
stage can also fire an alert on a scripted delay, on top of this baseline
one. It can be restricted to one channel or sent to `all`.

There is a test button for each channel, scoped to that channel alone, so
testing Telegram doesn't also fire Discord. It confirms delivery without
needing a live attack.

Alert failures are logged and swallowed; a broken webhook cannot interfere
with enforcement.
