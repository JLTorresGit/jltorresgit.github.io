# Prompt: add an app to the JLTorres Apps catalog

> **How to use:** paste everything below the line into Claude (or another AI coding assistant) from inside the
> **app's own project**, and fill in the two paths in *Inputs*. To update an app that's already listed, use the same
> prompt and say so in the *Inputs*.

---

You are adding an app to my public app catalog, a GitHub Pages site. Each app in the catalog has an **app page** and a
**privacy policy** in English and Spanish. The privacy policy URL is the one I give to Google Play Console (or other
stores), so it must be accurate. Work from the app's real source code, not from guesses.

## Inputs

- **App project:** `<path to the app's source code>` (usually the current folder)
- **Catalog repo:** `<path to the jltorresgit.github.io checkout>` (the folder that contains `docs/` and `templates/`)
- **Mode:** new entry | update existing entry `<Slug>`
- **Anything else I want said** (optional): `<notes, store link, status, etc.>`

## How the catalog works

The site is Jekyll, built by GitHub Pages from `docs/` on `main`. There's no build step: files go in, push, done.

| What | File | Published at |
|---|---|---|
| App page | `docs/_apps/<Slug>.md` | `https://jltorresgit.github.io/<Slug>/` |
| Privacy policy | `docs/<Slug>/privacy/index.md` | `https://jltorresgit.github.io/<Slug>/privacy/` |
| Icon and screenshots | `docs/assets/apps/<Slug>/` | used by the app page |

The templates explain every field. **Read them first, plus at least one existing entry:**

- `templates/app.md` and `templates/privacy.md`
- `docs/_apps/*.md` and `docs/*/privacy/index.md`: copy the tone, structure and level of detail of the most recent
  ones.

Don't edit layouts, includes, CSS or `_config.yml` unless I ask.

## Step 1: Learn the app from its source

Before writing anything, find facts in the code and note where each one came from. For Android, check at least:

- **Identity:** app name, `applicationId` (package), `versionName`, `minSdk` (map it to an Android version, e.g.
  26 → Android 8.0), supported languages (`values-*/strings.xml`), the launcher icon and its main color.
- **Permissions:** every `<uses-permission>` in the manifest, including ones merged in from libraries (check the merged
  manifest if you can build it). For each one: what it's used for, whether it's optional, and when it's requested.
- **Network:** is `INTERNET` declared? If so, list every host or service the app contacts (maps, APIs, fonts, crash
  reporting) and what each one receives.
- **Third-party SDKs:** look in the Gradle dependencies for analytics, ads, crash reporting, Firebase, Play
  Services, or anything else that sends data. If there are any, say so plainly in the policy. Never write "no
  analytics" without checking.
- **What's stored:** databases (Room entities, SQLite), DataStore or SharedPreferences, files and photos, caches,
  automatic safety copies (and how many are kept), and whether anything is cleared on exit.
- **Backups:** `android:allowBackup`, `fullBackupContent` and `dataExtractionRules`. Is cloud backup on or off? Is
  device-to-device transfer allowed? Is the backup end-to-end encrypted? Also note what manual backups, exports or
  automatic backups the user can make, and where they go.
- **Sharing in and out:** intents the app receives from other apps, share sheets, file pickers, email or "buy me a
  coffee" links.
- **Sensitive features:** location, camera and photos, biometrics, Bluetooth, notifications, background work,
  contacts, microphone.
- **Features:** the main screens and what users can do, taken from the code and strings, for the app page.

For iOS, web or desktop apps, do the same with that platform's equivalents (Info.plist usage strings, entitlements,
package dependencies, network calls, storage).

If a fact can't be found in the code, **don't make it up**. Put it on the questions list for Step 5.

## Step 2: Pick the slug

- Take the app name in PascalCase with no spaces or symbols, e.g. `TM Timer` → `TMTimer`. It must not already exist
  in `docs/_apps/`.
- **The slug is permanent once published**, because it's the privacy policy URL in the store listing. If updating,
  keep the existing slug, whatever it is.

## Step 3: Write the privacy policy (`docs/<Slug>/privacy/index.md`)

Start from `templates/privacy.md`. Front matter:

```yaml
---
title: <App Name> — Privacy policy
layout: privacy
app: <Slug>
---
```

Rules:

- **English first, then `---`, then Spanish.** Both halves say exactly the same things. Write the Spanish naturally
  for Mexico (e.g. *capturas*, *respaldo*, *celular/teléfono*); don't translate word for word.
- The cross-links under each title use Jekyll's automatic heading IDs: lowercase, with the em dash becoming `--`, e.g.
  `[Español](#tm-timer--política-de-privacidad)` and `[English](#tm-timer--privacy-policy)`. Make sure they match
  the actual headings.
- The effective date is today for a new policy, and changes only when the content changes:
  *Effective November 12, 2026* / *Vigente desde el 12 de noviembre de 2026*.
- Keep the usual sections, in this order: intro · What the app stores, and where · Network, ads and analytics ·
  Permissions · Backups · Your control · Children · Changes · Contact. Leave out a section only if it really doesn't
  apply. Add one only if something big needs it (e.g. Bluetooth).
- **Style:** short, plain sentences. Put the key facts in **bold** (*on your phone*, *no account and no server*,
  *no ads, no analytics and no tracking*). The intro says what the app does and that it "was made by one developer."
- **Be precise and honest:** name every permission and every network destination. Say what is optional and what is
  off by default. Say where user-made backups end up ("where you choose, for example Google Drive… under that
  service's own privacy terms"). Anything not true for this app comes out.
- Contact: `jltorres@mexicomail.com`.

## Step 4: Write the app page (`docs/_apps/<Slug>.md`)

Start from `templates/app.md`, keep its field order, and remove the instructional comments. Conventions used by the
existing entries:

- `name` and `title`: the app name. `permalink: /<Slug>/`. `order`: one more than the highest `order` in use.
- `platform`: e.g. `Android`. `status`: `Coming soon` until the store listing is live, then `Available` (or `Beta`).
- `version`: the current `versionName`.
- `color`: the launcher icon's main color in hex, with a comment like `# The launcher icon's red`. Keep it dark
  enough that white text on it is readable, because it's used for buttons.
- `icon: /assets/apps/<Slug>/icon.png`: export the launcher icon as a **512×512 PNG** to that path (the Play Store
  hi-res icon or `ic_launcher` from the highest-density folder). If you can't produce it, leave `icon: ""` and the
  site shows the app's initials.
- `tagline` / `tagline_es`: one sentence each on what the app does, aimed at the user, not "an app that…".
- `links.play_store`: the store URL if it's live. Otherwise `""` with a comment that holds the expected URL:
  `# https://play.google.com/store/apps/details?id=<applicationId>`. `source`: `""` unless the code is public.
- `highlights`: 3–6 short chips for "Privacy at a glance". **Each one must be backed by the policy you just wrote**
  (e.g. "No internet access" only if `INTERNET` isn't declared, "Location off by default" only if that's true).
- `features`: 4–8 cards, each with a short `title` and 1–2 concrete `text` sentences taken from what the code really
  does. Avoid marketing claims.
- `screenshots: []` unless I provide images. If I do, put them in `docs/assets/apps/<Slug>/screen-N.png` (phone
  portrait).
- `details`: `Platform`, `Requires` (from `minSdk`), `Languages`, `Price`. Leave out anything you can't confirm.
- Body: 1–2 short paragraphs (what it does, and the privacy summary in one sentence). English only, because the
  taglines carry the Spanish.

## Step 5: Check, then report

Before you finish:

1. Check that the YAML front matter parses (indentation, quoted `"#hex"` colors, no tabs).
2. The `slug`, `permalink`, the privacy folder name, the policy's `app:` and the asset folder all use the **same
   case-sensitive slug**.
3. Every highlight and feature matches the policy and the code. The English and Spanish halves match each other.
4. The anchor links between the two languages match their headings.
5. If Ruby/Jekyll is available, run `jekyll build` in `docs/` and open the two new pages. Otherwise say it wasn't
   built.
6. Change nothing else. **Don't commit or push** unless I say so.

Then give me:

- the files you created or changed,
- the two URLs the pages will have, and the privacy URL to paste into the store listing,
- a short table of the facts you used and where each one came from (file and line, or "asked you"),
- **questions** for anything you couldn't confirm, and any field you left empty on purpose.

## When updating an existing entry

- Keep the slug and the URLs.
- Bump `version`, update `status`/`links`, and add or adjust features and highlights to match the current code.
- If the app's data handling changed (a new permission, network use, SDK, backup behavior or stored data), update
  **both** halves of the policy and set a new effective date. If only the wording changed, keep the date.
- List what changed, and why, in your report.
