# GNA Athlete: 7 Week Foundation Builder

Single page app for the GNA Performance athlete foundation programme.

Live app: https://greatness-hub-ops.github.io/gna-athlete/

## What it does

* Dashboard with a start date picker, countdown to the end date, rotating mindset quotes, daily protocols and the eating plan for the current week.
* Session timer: 60 minutes of weights, then a notification to move to 30 minutes of core and isometrics. A session only logs as finished when the 90 minutes are done, unless it is cut short for a valid reason (work, emergency, school, family, injury or illness, other).
* Reports: sessions finished, minutes trained, minutes per week and the full session log.

## Where the data lives

Each athlete's log is saved on their own device. When a GitHub token is added in the Profile tab, the log is also written to the private repository `gna-athlete-data` as `athletes/<name>.json`.

To create the token: GitHub, Settings, Developer settings, Fine grained tokens, Generate new token. Repository access: only `gna-athlete-data`. Permissions: Contents, read and write. Paste it into the Profile tab of the app.

## Editing the programme

All programme content (sessions, core, isometrics, mobility, eating plan, quotes) sits in the PROGRAMME DATA block at the top of the script in `index.html`.
