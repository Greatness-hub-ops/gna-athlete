# GNA Athlete: 7 Week Foundation Builder

Single page app for the GNA Performance athlete foundation programme.

Live app: https://greatness-hub-ops.github.io/gna-athlete/

## What it does

* Dashboard with a start date picker, countdown, rotating mindset quotes, the greatness meter, daily core, daily protocols and the fuel rules for the current week.
* Every session opens with the Creeping Death 1 warm up protocol (full or short on time), then the main block, core and isometrics.
* A session is done well when every muscle group of the day has at least one set ticked and the athlete answers "Did I give my best today?". Cut short for a valid reason it still counts; with no reason it is logged but not counted. There is no timer.
* Greatness meter: a daily score out of 100 (session 40, core 15, protocols 20, fuel 15, warm up 5, isometrics 5; recovery days score core, protocols and fuel) averaged over the programme so far.
* Tracker: daily scores, sessions done well, best effort answers, habits kept and the full session log.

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

## Recalibration and Birthday Bash (root app, default programme)

* 22 to 27 Dec: Wake up week, very light 30 to 60 minute sessions. Christmas Day and Sunday rest.
* 28 Dec to 2 Jan: Flow week, light gym at about 6 out of 10 and easy running. 29 Dec is a travel day off.
* 3 to 10 Jan: summer camp, no sessions; core, mobility and fuel still score.
* From 11 Jan: Birthday Bash build (Base, Build, Peak, then Bash week). Mon Strength A, Tue 1 km repeats, Wed recovery, Thu Strength B, Fri tempo, Sat Bash simulation (4 rounds rising to 14), Sun rest.
* The Bash: 26 rounds of 1 km plus 3 exercises. The date and the 3 exercises are set in Profile; the build resizes to fit the date (default 10 weeks, Bash on 20 Mar 2027).
* Profile switches between this and the Foundation Builder; both logs are kept.

## Fuel tab (root app)

* The 2027 eating plan from 11 January: the original day (1 907 kcal, protein 220 g, carbs 59 g, fat 90 g) with like for like swaps for every meal, rotated through the week. Swap changes the meal for that day only.
* Build up from 29 December to 2 January (one more plan meal each day), camp rules for 3 to 10 January, then the full plan.
* Food log per meal with calories, protein, carbs and fat against the day's target: log the planned meal in one tap, pick from the built in food list, search Open Food Facts for packaged products, or type your own from a label.
* Supplement stack: what each one does, what to check, where to buy it in South Africa. Mark one as bought and it joins the daily tick list.
* Optional session carbs on training days, a week shop list and a 7 day summary.
* All meals, swaps, supplements and the food list sit in the FUEL block near the end of the script in `index.html`. The log is saved in the same athlete file as the training log.

## The GNA Power Station (`/powerstation/`)

Live: https://greatness-hub-ops.github.io/gna-athlete/powerstation/

Chiky's cookbook, powered by GNA. A personal app, not for sale.

* Tabs: Christmas (Nkalashe's Christmas Menu 2026, every dish with its recipe or a slot to add it), Everyday, and one tab per GNA programme (Foundation Builder, Recalibration and Birthday Bash, Off Season Builder) showing that programme's fuel rules with recipes that fit it.
* Each recipe: servings scaling, ingredient tick off, step timers, notes, edit.
* Shopping list combines the recipes you add and scales them to your servings; copy or share it from the phone.
* Built in recipes sit in the COOKBOOK DATA block at the top of the script in `powerstation/index.html`. Recipes added in the app are saved on the phone; use Add, Backup to save or load a backup file.

## E and C (`/enc/`)

Live: https://greatness-hub-ops.github.io/gna-athlete/enc/

* A shared planner for two people: look back questions, who we are in four areas, daily and monthly standards, a wedding budget and savings table, dreams, and a private space each.
* Google sign in through the same Firebase project as the Power Station. Shared data sits under `enc/main` in Firestore and each person's private notes under `encPrivate/<uid>`. Nothing personal is stored in this repository.
* Anyone can sign in with any Google account. The first two accounts to sign in become the members (`encMembers/main`), and the Firestore rules let only members read or write the space. A member can open one more place from the Setup tab.
* Setup tab: names, backup download, and import from a backup or from the first artifact version.
