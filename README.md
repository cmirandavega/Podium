# Podium
 
Cross-sport fantasy sports app built with Flutter. Leagues can be single- or multi-sport, with unified scoring, live updates, trades, prediction wagers, and AI-assisted lineup and trade analysis.
 
Real stats come from API-Sports through a sports ingestion script, with one data adapter per sport. NFL and Premier League soccer adapters exist today. NBA and MLB can be picked when creating a league, but no stats are loaded for them yet.
 
CSC 4350 Software Engineering, Group 8, Fall 2026
Abdoulaye Barry, Amyas Hayes, Christopher Miranda Vega, Nabia Lavala, Tiwobista Belachew
 
## Tech stack
 
- **Frontend:** Flutter (Dart), targeting Android, iOS, and web
- **Authentication:** Firebase Authentication (email and password)
- **Database:** Cloud Firestore
- **Server:** Cloud Functions for Firebase (2nd gen, Node 24) on the Blaze plan
- **AI:** Gemini through Firebase AI Logic (Gemini Developer API)
- **Notifications:** in-app notifications written by Cloud Functions; push through Firebase Cloud Messaging is in progress
- **Sports data:** API-Sports, loaded into Firestore by `scripts/sports-ingest` (the app never calls the sports API directly)
- **CI:** GitHub Actions runs `flutter analyze`, `flutter test`, and the ingestion script's tests on every pull request
## Quick start: run the app
 
Anyone can run the app against the team's Firebase project (`podium-e5862`). No Firebase setup, keys, or accounts are needed beyond installing Flutter.
 
### Prerequisites
 
- [Flutter SDK](https://docs.flutter.dev/get-started/install), latest stable. The project needs **Dart 3.13.5 or newer**; check with `flutter --version`. If `flutter pub get` reports an SDK version error, run `flutter upgrade`.
- One place to run it:
  - **Web:** Google Chrome (easiest, no emulator needed)
  - **Android:** Android Studio with an emulator, or an Android phone with USB debugging enabled
  - **iOS:** a Mac with Xcode (see the iOS note below)
Run `flutter doctor` to confirm your setup.
 
### Run it
 
```bash
git clone https://github.com/cmirandavega/Podium.git
cd Podium
flutter pub get
flutter run -d chrome      # or: flutter run   (with an emulator or phone connected)
```
 
- Start the Android emulator before `flutter run`. If more than one device is connected, list them with `flutter devices` and pick one with `flutter run -d <device-id>`.
- In Chrome, an incognito window works as a second signed-in user, which is handy for testing trades, chat, and wagers.
- Register an account in the app. New accounts are regular players. To make an account an admin, set its `role` field to `"admin"` in the `users` collection in the Firebase console (team members only).
**iOS note:** the iOS Firebase options are in `lib/firebase_options.dart`, so the app runs, but there is no `GoogleService-Info.plist` or APNs setup yet, so push notifications do not work on iOS.
 
### Using the app
 
The app opens on a bottom tab bar:
 
| Tab | What it shows |
|---|---|
| **Home** | Your league, this week's matchup, shortcuts (Live scores, Make picks, Leaderboard, Trade AI, Mock draft), commissioner controls, and Create / Join league |
| **Picks** | Prediction wagers: pick sides on this week's games and post them with Podium coins |
| **Matchup** | This week's head-to-head with a player-by-player lineup comparison (points show once lineups lock) |
| **Leaders** | Your league's standings, or the global leaderboard |
| **Coach** | The AI Assistant Coach |
 
Tapping **My team** on Home opens the league tools screen (Draft, My Team, Teams, Matchups, Standings, Weekly Analysis, Trades, Prediction Wagers, League Chat, AI Coach). The bell icon opens the notifications inbox. The account menu (your initials, top right of Home) has Profile, Scores, Report a user, Log out, and the admin screen for admins.
 
## Features implemented
 
**Sprint 2: User management**
- Registration with unique usernames
- Login, logout, and password reset
- Persistent sessions across app restarts
- Roles: players and admins; admins can suspend and reactivate accounts
**Sprint 3**
- Live Scoring from real NFL stats (sports ingestion script), notifications inbox, user reporting and admin review, mock draft simulator, leaderboard
**Sprint 4: the full season loop**
- Leagues (Use Case 2): create single- or multi-sport leagues, join with a 6-character invite code, commissioner edits sports before the season
- Team Builder (Use Case 3): a live snake draft run by the commissioner (only the team on the clock can pick, with auto-pick for absent teams), then free-agent adds and drops, starters and bench, lineup locks
- League Chat (Use Case 7): live chat with report, delete, and mute. Messages are sent through a Cloud Function that checks membership, mutes, and inappropriate language, and new messages notify the other league members
- Matchups and playoffs (Use Case 15), standings (Use Case 11), and Weekly Analysis (Use Case 5): round-robin schedule, weekly scoring from starters, 2- or 4-team playoffs, recaps with lineup efficiency
- Trades (Use Case 8): propose, counter, accept, reject, withdraw; rosters swap in one transaction
- AI Trade and Team Analyzer (Use Case 4) and AI Assistant Coach (Use Case 12): Gemini through Firebase AI Logic, grounded in the user's real roster and stats
- Prediction Wagers (Use Case 13): head-to-head wagers on matchups with Podium coins (no cash value), settled when the week is scored
**Mockup UI (December 2026)**
- Bottom-tab layout (Home, Picks, Matchup, Leaders, Coach), commissioner controls on Home, restyled chat and mock draft, Inter and Barlow Condensed fonts
## Demo walkthrough (team members)
 
The demo scripts write to Firestore with the Firebase Admin SDK, so they need a **service account key for `podium-e5862`**. Only people with access to the Firebase project can create one. Someone outside the team can still run the app and play through a league with friends; they just can't load stats or add bot teams.
 
### One-time script setup
 
You need **Node.js 20.6 or newer** for the scripts.
 
1. **Service account key:** in the Firebase console, go to **Project settings → Service accounts → Generate new private key**. Save a copy as `serviceAccountKey.json` in **both** `scripts/sports-ingest/` and `scripts/firestore-seed/`. These files are gitignored; never commit them.
2. **API-Sports key:** create a free account at [api-sports.io](https://api-sports.io) and copy your key from **Account → My Access**.
3. Install and configure the scripts:
```bash
cd scripts/sports-ingest
npm install
cp .env.example .env        # Windows PowerShell: Copy-Item .env.example .env
# open .env and set APISPORTS_KEY to your key
cd ../firestore-seed
npm install
```
 
The free API-Sports plan allows 100 requests a day and can't pull current-season stats, so the demo uses the 2024 season. One NFL week costs about 17 requests the first time and nothing after that (responses are cached). See [`scripts/sports-ingest/README.md`](scripts/sports-ingest/README.md) for the full request budget, soccer commands, and the Firestore collections it writes.
 
### Run the demo
 
1. Load stats for a few weeks, from `scripts/sports-ingest`:
```bash
node --env-file=.env ingest.js --sport nfl --season 2024 --week 1
```
   Repeat for weeks 2 through 5. Add `--dry-run` to score a week without writing.
2. In the app, create a league (NFL, 4 teams, 3 regular-season weeks, 2 playoff teams) and copy the invite code.
3. Fill the other teams with bots, from `scripts/firestore-seed`:
```bash
node demo-league.js <INVITE_CODE>
```
   Then open the league's **Draft**, tap **Start draft**, and pick when you're on the clock. Bots pick on their own while the commissioner has the Draft screen open. Add `--fill-rosters` to skip the live draft and fill every roster instantly.
4. Ask the AI Coach about your lineup, propose a trade and analyze it, and post a wager from **Picks**.
5. As commissioner, use the controls on **Home** (or the league's **Matchups** screen): **Start season**, **Lock lineups**, **Score week**. Check Standings, Weekly Analysis, and wager payouts, then repeat through the playoffs.
 
## AI features
 
The AI Trade Analyzer and AI Assistant Coach call Gemini through
[Firebase AI Logic](https://firebase.google.com/docs/ai-logic/get-started) using the Gemini Developer API. The Gemini API key is created and stored in the Firebase project; never add it to the app code.
 
AI Logic is **already enabled for `podium-e5862`**, so nothing is needed to use these features. Only if you point the app at a new Firebase project:
 
1. In the Firebase console, open **AI Services → AI Logic** and click **Get started**
2. Choose **Gemini Developer API**
3. Deploy the Firestore security rules, which enforce the daily AI limits (read the warning under Cloud Functions first)
Shared AI code lives in `lib/services/ai/`:
 
- `ai_service.dart`: the only place that calls Gemini (chat turns and structured JSON, with retries and fallback models)
- `ai_usage_service.dart`: daily request limits in the `aiUsage` collection (10 per day for the Trade Analyzer, 30 for the Coach)
- `ai_prompts.dart`: the grounding rules and the DATA block that keep answers based on the user's real roster and stats
- `ai_exceptions.dart`: errors shown to the user when a request fails or a limit is reached
## Cloud Functions (team members)
 
The project is on the Blaze plan. Functions live in `functions/` (`podium_features.js`, input checks in `validation.js`), with a global cap of 10 instances.
 
Extra prerequisites: [Firebase CLI](https://firebase.google.com/docs/cli) (`npm install -g firebase-tools`, then `firebase login`) and Node 24 for local runs.
 
Deployed:
 
- `podiumSendMessage`: sends a league chat message after checking membership, mutes, and language
- `podiumModerateChat`: commissioner or admin deletes a message or mutes a member
- `podiumChatNotify`: Firestore trigger that writes a notification for the other league members when a message is saved
Written but **not deployed** (they use a different data model from the current app and need migration first): `podiumCreateLeague`, `podiumUpdateSports`, `podiumJoinLeague`, `podiumRosterAction`, `podiumProposeTrade`, `podiumRespondTrade`.
 
Test locally (no billing needed):
 
```bash
cd functions && npm install
node --test test/          # validation tests
cd ..
firebase emulators:start --only functions,firestore
```
 
The app itself always talks to the live project, not the emulators, so the emulators are for testing functions on their own.
 
Deploy one function at a time by name:
 
```bash
firebase deploy --only "functions:podiumSendMessage"
```
 
> **Warning:** never run a plain `firebase deploy`. It also deploys `firestore.rules`, and the rules file in the repo has not been reviewed against what is live. Deploy rules only after the team reviews them.
 
## Tests
 
```bash
flutter test                                  # app tests in test/
cd scripts/sports-ingest && npm test          # parser and scoring tests (no key needed)
cd functions && node --test test/             # Cloud Functions validation tests
```
 
## Project structure
 
```
lib/
  main.dart              App entry point
  firebase_options.dart  Firebase config for Android, iOS, and web
  theme.dart             Colors, fonts, and theme
  models/                Data models (user, league, team, draft, matchup, trade, wager, chat, reports, AI)
  services/              Firestore and app logic, one service per feature (auth, leagues, draft,
                         teams, matchups, season engine, scoring, trades, wagers, chat, notifications)
  services/ai/           Gemini calls, prompts, and daily limits
  screens/               UI, one folder per area:
                           home (tab shell), auth, leagues, draft, team, matchups, trades,
                           wagers, chat, coach, scores, leaderboard, notifications,
                           reports, admin, profile
  widgets/               Reusable UI components
  utils/                 Validators
test/                    Flutter unit and widget tests
assets/fonts/            Inter and Barlow Condensed (SIL Open Font License)
scripts/
  firestore-seed/        seed.js (sample data), demo-league.js (bot teams), remove-emails.js
  sports-ingest/         Loads real stats from API-Sports (adapters for NFL and soccer)
functions/               Cloud Functions (chat send, moderation, notifications)
web/                     Flutter web build files
firestore.rules          Firestore Security Rules
firestore.indexes.json   Firestore composite indexes
.github/workflows/ci.yml CI checks
```
 
## Other scripts (team members)
 
All of these need `serviceAccountKey.json` in `scripts/firestore-seed/` (see the demo setup above) and run from that folder after `npm install`.
 
- `node seed.js`: creates all Firestore collections with sample documents
- `node demo-league.js <INVITE_CODE> [botCount] [--fill-rosters]`: adds bot teams to a league
- `node remove-emails.js`: one-time cleanup that removed the `email` field from `users` documents (Sprint 4 security fix); already run, kept for reference
These use the Admin SDK and bypass security rules, so run them only against the Podium project.
 
## Contributing
 
1. Update main: `git checkout main` then `git pull`
2. Create a feature branch: `git checkout -b feature/your-feature`
3. Commit, push, and open a pull request into `main`; CI must pass
4. Never push directly to `main`
Deploy security rule changes with `firebase deploy --only firestore:rules`, but only after the team has reviewed them against the rules live in the Firebase console.
