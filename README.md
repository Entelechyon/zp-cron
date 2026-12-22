# zp-cron

The backup timer. zanepriddle.com runs its own readiness and maintenance job
every 15 minutes on a Vercel schedule. About once an hour this asks for the
same job, and shows red when the main timer has stopped (the site also emails
Zane). GitHub skips many scheduled runs, so gaps of several hours are normal. There is no business code here: all the work happens on the
site, and the log shows only counts.

Settings (Settings, Secrets and variables, Actions):
- Secret `LIVE_CRON_SECRET`: the same value as `LIVE_CRON_SECRET` in Vercel.
- Variable `LIVE_READINESS`: `on` to run, anything else to pause.

GitHub pauses scheduled jobs in a public repo after 60 days with no commits
and emails a warning first. Press "Enable workflow" in the Actions tab, or make
any commit, to keep it going.

In Actions, look for a **schedule** event to confirm the timer fired automatically.
