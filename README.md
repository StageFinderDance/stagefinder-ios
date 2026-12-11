# Stage Finder for iPhone

The iPhone app for [Stage Finder](https://www.stagefinderdance.com): a [Capacitor](https://capacitorjs.com) shell that opens the website full screen and adds two things the website can't do on its own:

- **Add to Calendar** using the iPhone's own calendar
- **Push notifications** for Stage Finder Plus alerts

## Building

Builds run on **Codemagic** (`codemagic.yaml`): every push to `main` builds the app on a Mac, signs it and uploads it to App Store Connect, where it appears in TestFlight. Codemagic signs with an App Store Connect API key connected under **Teams → Integrations → Developer Portal**, named `Stage Finder ASC`.

`.github/workflows/build-ios.yml` does the same on GitHub's Macs, started by hand, if GitHub offers Mac machines to this account later (secrets `ASC_KEY_ID`, `ASC_ISSUER_ID`, `ASC_PRIVATE_KEY`).

Nothing private is stored in this repository's files.
