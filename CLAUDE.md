# Mecres Camcorder (com.mecres.camcorder)

Android app: records video, keeps it out of DCIM/Google Photos, uploads it to the user's own YouTube.
Design only for now. **Do not start app implementation until the owner says so explicitly.**

## Every change to the app (owner rule, 2026-12-24)

For any change to the app's screens, wording or behaviour, ask the developer to do these in order:
1. Update the clickable demo (`design/prototype/index.html`).
2. Review it and get approval.
3. Commit and push to https://github.com/developer-mecres/mecres-camcorder (public repo).
4. Update the demo on the mecres.com product page.

Do not implement, commit, push or deploy a step before the earlier ones are done.

## Primary action always visible (owner design rule, all Mecres products)

On every screen, dialog and window size, the primary call to action must be visible without scrolling: pin it and let the content above it scroll. Check it on small screens and large text before showing or shipping UI.

## Never commit

Sentry DSN, PostHog keys or tokens, or any other secret. They are injected from untracked `local.properties` / CI secrets.
