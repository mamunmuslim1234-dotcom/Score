# CricketMania Android

Ad-free Android cricket scores starter project with Dark/Light/System theme and a Node.js API proxy.

## Requirements
- Android Studio Ladybug or newer
- JDK 17
- Android SDK 35
- Node.js 20+ for the backend
- CricketData API key from https://cricketdata.org/

## 1. Start the backend (keep your API key private)
```bash
cd backend
cp .env.example .env
# Edit .env and set CRICKET_API_KEY=your-real-key
npm install
npm start
```
The backend listens on port 8080. Test: `http://localhost:8080/health`

Deploy this backend to a HTTPS host before using it on a physical phone. Do not put the CricketData key in the Android app.

## 2. Configure Android API URL
Open `app/build.gradle.kts` and replace `API_BASE_URL` with your deployed backend URL, ending in `/`.
For Android emulator + local backend, use `http://10.0.2.2:8080/`.
For a physical phone, use your computer's LAN IP during local testing (and allow cleartext only for development; HTTPS is recommended).

## 3. Open and run
Open this folder in Android Studio, let Gradle sync, then Run `app`.

## Current integration
- Live matches: `/api/live` -> CricketData `currentMatches`
- Fixtures/recent results feed: `/api/scores` -> CricketData `cricScore`
- Refresh button and pull-to-refresh style action
- Dark / Light / System theme preference (saved locally)

## Important limitations
This is source code, not a signed APK. Build an APK from Android Studio (`Build > Build Bundle(s) / APK(s) > Build APK(s)`).
The CricketData free plan is documented as 100 hits/day and data may be a few minutes behind real time. The app refreshes manually to avoid wasting API quota. Full scorecard/ball-by-ball endpoints depend on the subscription and should be added after verifying access in your member dashboard.

## Build APK in GitHub Actions (if Android Studio is not installed)
1. Create a new GitHub repository and upload the contents of this project.
2. Open the repository's **Actions** tab.
3. Run **Build CricketMania APK** (or push to `main`/`master`).
4. Download the `CricketMania-debug-apk` artifact from the completed workflow run.

This workflow builds a debug APK. It does not sign a Play Store release APK.
