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

## Kuhle: Off Season Builder (`/kuhle/`)

Live: https://greatness-hub-ops.github.io/gna-athlete/kuhle/

* Start 2 December 2026, end date set by the athlete in Profile (default 12 January 2027). Weeks are split in half: hypertrophy (Creeping Death) first, then strength and power.
* Six sessions a week Monday to Saturday: four gym sessions and two running blocks (intervals, tempo and shuttles, Bronco, repeat sprints). Sunday afternoon is a light session.
* Usual days off (Hamiltons, school) are set in Profile; one off clashes are ticked on the day. The week rebuilds around them: running blocks double up with an upper body day, and anything left is shown as still owed.
* A session counts only once it passes 1 hour and closes itself at 1 hour 30.
* Data file: `athletes/<name>-off-season.json` in `gna-athlete-data`.
