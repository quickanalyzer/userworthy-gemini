# Userworthy for Gemini CLI

Ask Gemini about your live apps: "Is anything broken on my apps right now?"

[Userworthy](https://userworthy.app) checks apps made with AI app builders from the outside, the way a stranger sees them: uptime, redirects, HTTPS, keys in the browser code, database tables strangers can read, email setup and whether new data is still coming in. This extension connects Gemini CLI to your Userworthy account. It is read-only.

## Install

```sh
gemini extensions install https://github.com/quickanalyzer/userworthy-gemini
```

The first time Gemini uses it, your browser opens. Sign in to Userworthy and press "Allow". You need a Userworthy account with at least one proven site. It is free for 1 site.

## What it can do

| Tool | What it answers |
|---|---|
| `list_sites` | Which sites you have in Userworthy |
| `site_status` | What is broken right now, since when, and the uptime |
| `site_history` | What changed on a site |
| `reminders_due` | Upcoming deadlines, such as domain renewals |
| `fix_message` | A ready message to paste into your AI app builder |

Nothing here writes to your account or runs new checks against your site. Limits: 60 tool calls an hour per connection, and at most 5 connections per account.

## Remove it

```sh
gemini extensions uninstall userworthy
```

Then delete the connection under "Connect your AI chat" on https://userworthy.app/sites.

More help: https://userworthy.app/docs/ai-chat

Privacy: https://userworthy.app/privacy · Terms: https://userworthy.app/terms

© 2026 QuickAnalyzes AS. All rights reserved.
