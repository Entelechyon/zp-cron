# zp-cron

A timer. Every 15 minutes it asks zanepriddle.com to run its readiness and
maintenance job. There is no business code here: all the work happens on the
site, and the log shows only counts.

Settings (Settings, Secrets and variables, Actions):
- Secret `LIVE_CRON_SECRET`: the same value as `LIVE_CRON_SECRET` in Vercel.
- Variable `LIVE_READINESS`: `on` to run, anything else to pause.

GitHub pauses scheduled jobs in a public repo after 60 days with no commits
and emails a warning first. Press "Enable workflow" in the Actions tab, or make
any commit, to keep it going.

In Actions, look for a **schedule** event to confirm the timer fired automatically.
