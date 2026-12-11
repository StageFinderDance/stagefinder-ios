# Stage Finder for iPhone

The iPhone app for [Stage Finder](https://www.stagefinderdance.com): a [Capacitor](https://capacitorjs.com) shell that opens the website full screen and adds two things the website can't do on its own:

- **Add to Calendar** using the iPhone's own calendar
- **Push notifications** for Stage Finder Plus alerts

## Building

Every push to `main` (or **Actions → Build iPhone app → Run workflow**) builds the app on a GitHub Mac.

- Without the App Store Connect secrets it only checks that the app compiles.
- With them it signs the app and uploads it to App Store Connect, where it appears in TestFlight.

Secrets (Settings → Secrets and variables → Actions): `ASC_KEY_ID`, `ASC_ISSUER_ID`, `ASC_PRIVATE_KEY` (the whole `.p8` file's text).

Nothing private is stored in this repository's files.
