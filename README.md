# legal

Privacy policies (and later any terms) for every app published by Seanchas, in one place.

The Play Console and the App Store both need a public privacy policy URL for each app. Rather than a website per app,
this one public repo is served by GitHub Pages, with a folder per app:

| App | Folder | Policy URL | Status |
| --- | --- | --- | --- |
| Camino Diary | [`camino-diary/`](camino-diary/) | `/camino-diary/privacy/` (terms of service: `/camino-diary/terms/`; deletion requests: `/camino-diary/delete-data/`) | Published 11 Dec 2026: crash reports and usage counts (Sentry, opt-out), the one-off unlock (RevenueCat), map downloads through Google Play. Cloud backup is built but not live; its section is a `WHEN` comment in the policy |
| Wild Swim Log | [`wild-swim-log/`](wild-swim-log/) | `/wild-swim-log/privacy/` (terms of service: `/wild-swim-log/terms/`; deletion requests: `/wild-swim-log/delete-account/`) | Ready; the privacy policy describes the free live-warning check, so merge this branch with the release that ships it |
| Line of Fire | [`line-of-fire/`](line-of-fire/) | `/line-of-fire/privacy/` (terms of service: `/line-of-fire/terms/`) | Updated 15 Nov 2026 for Sentry (opt-in), RevenueCat purchases, the access code and local co-op (Nearby permissions); merge before the production release |

## Rules

- **One policy per app.** Each must match that app's Play Data safety form and App Store privacy labels, and the apps
  collect different things. Shared wording is fine; a shared policy is not.
- **Write what the app does today**, not what it might do. When an app starts sending data somewhere new (crash
  reports, purchases, sync), the policy changes in the same release. Each policy marks the sections that must change
  with HTML comments (`<!-- WHEN ... -->`), which don't show on the page.
- **Stable URLs.** Each page sets its `permalink` in front matter, so the URL never depends on the file name. The URL
  is baked into the app and its store listing; don't change it.
- **Plain language**, short sentences, no legal boilerplate the app doesn't need.
- **Every change is a commit**, and each policy's "Last updated" date changes with it. The git history is the record of
  what each version said.

## Publishing

GitHub Pages builds the Markdown with Jekyll (Settings → Pages → Deploy from branch `main`, folder `/`). Pages from a
public repo is free.

Before an app's URL goes into the app or a store listing:

1. Fill every `TODO` in its policy and remove the draft notice.
2. Set the "Last updated" date.
3. Ideally put a custom domain in front of the site first (Settings → Pages → Custom domain, plus a `CNAME` file),
   so the hosting can move later without changing a URL inside a shipped app.
