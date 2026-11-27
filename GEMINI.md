# Userworthy

Userworthy checks the user's live apps from the outside and keeps a history per site. All tools are read-only. They never run new checks against the user's site and never change anything.

- Call `list_sites` first when you don't know which site the user means.
- `site_status` tells what is broken right now, since when, and the uptime.
- `site_history` lists what changed on a site (the change log).
- `reminders_due` lists upcoming deadlines such as domain renewals.
- `fix_message` gives a ready message the user can paste into their AI app builder to fix a red or yellow check.

Answer in plain language for someone who doesn't code. If a check says "unknown", say that Userworthy could not tell, never that it failed.
