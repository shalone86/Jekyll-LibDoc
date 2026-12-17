# Daily

A small to-do app for your phone that backs everything up to a GitHub repository.

- **Daily:** habits that reset every morning. Each check adds to that habit's total and streak.
- **To do:** one-off tasks. When you check a task, it moves to the archive. Nothing is ever deleted.
  - **Categories:** color-code tasks (Church, Groceries, Basic, or your own). Tap a category chip to see only those tasks; tasks you add while it's selected go into it. ✎ adds, renames or recolors categories.
  - **⋯ on any task:** set its category, add **subtasks** (or make it a subtask of the task above), and **link a note**. The 📝 link opens that note in the Notes tab.
  - **Links** in a task show as short, tappable links (like `vc.va.gov/…`). Tap the text next to them to edit.
- **Jump bar:** Daily · To do · Symptoms · Limits at the top of Today, so a long list doesn't hide the rest.
- **Symptoms today:** choose mild, moderate or acute, then tap a symptom from the list (or type a new one, which then joins the list). Log it again each time it happens. You can add a note to any entry, and they clear from the Today screen at midnight.
- **Symptoms tab:** a summary and day-by-day log for any date range, with a large-text **Read to doctor** view, **Share .txt** (email, messages, …) and **Copy**.
- **Notes tab:** notes with search, written in a what-you-see-is-what-you-get editor: headings, bold, italic, underline, strikethrough, **highlight**, bullet, numbered and check lists (with indent), links. **Σ** adds up the numbers in a selection or the whole note, and typing `12*4 + 3 =` fills in the answer. Typing `- ` or `1. ` at the start of a line starts a list. Notes are still saved as Markdown files, so they open anywhere. **Share** a link or text from your browser or any app to Daily and it is saved here; for a link the app reads the article and saves its text. Notes from the old Scriptorium app are imported once, the first time Daily syncs.
- **Home-screen widget (Android app):** long-press your home screen → Widgets → Daily to add your to-do list. Tap the circle on a task to check it off (the app finishes the job the next time it opens), tap the title to open the app, and tap **+** to jump straight to adding a task. It works with the app closed.
- **Albums tab:** one card per album you're working on, each with its own step list, a session log and a "last worked on" date. Albums untouched for 2 weeks show a 💤 reminder on Today.
- **Projects tab:** the same as albums, for anything that isn't music.
- **Finished** albums and projects go straight to the Archive (with Undo), where you can reopen them.
- **Which album?** When you check a daily habit marked with 🎵 (Daily → Edit → 🎵), the app asks which album you worked on and lets you add a note. Unchecking takes that session back.
- **To buy tab:** things to buy later, each with a *when* (someday, **when 100% VA pay**, a month, a season, or tax time in April) and an optional cost. Items are grouped by month with cost totals. When an item's month arrives it shows as one line at the top of Today and a count on the tab; tap **Later** to push it back a month. Checking an item marks it bought and archives it.
- **Limits** (bottom of Today): things with a maximum, like a pill you can take once every 6 hours or 2 oz of wine an hour and 4 oz a day. Each shows how much you've had against each rule and, when you're at a limit, the time you can have more. Logging past a limit needs a second tap.
- **Show or hide parts of the app:** Settings has a tick box for each Today section (Daily, To do, Symptoms today) and each tab (Notes, Limits, To buy, Albums, Projects, Archive, Symptoms). Hiding only hides, nothing is deleted, and ticking it again brings it back. It is a setting of the device you change it on.
- **Archive:** everything you've finished, grouped by day, with totals. You can move any task back to your list.
- Drag the `⋮⋮` handle to reorder items. Tap an item's text to edit it.
- Works offline. Changes are saved on the device and sent to GitHub after every edit, or as soon as the phone is back online.

## Where your data goes

Every change is committed to a GitHub repository you choose, in this layout:

```
Todo/
  data.json               everything the app knows (this is what a new phone loads)
  Todo.md                 today's habits and open tasks, as a normal markdown checklist
  Archive/2026-09-24.md   what you finished that day
  Symptoms/2026-09-24.md  symptoms logged that day
  Albums/Night Drives.md  an album's steps and session log
  Projects/Church AV.md   a project's steps and session log
Notes/
  My note title.md        one file per note (front matter + text), next to the Todo folder
```

The `.md` files are plain Obsidian-style checklists. If your Obsidian vault is in that repository (for example through the Obsidian Git plugin), set the app's **Folder** to a folder inside the vault. The app writes those files, so edit your lists in the app rather than in Obsidian; edits made in Obsidian get overwritten.

If you lose your phone, open the app on a new one and enter the same settings. Everything comes back. Also revoke the old token on GitHub.

## Setup

1. **Create a private repository for the data**, for example `todo-data`. It can be empty.
2. **Create a token** at GitHub → Settings → Developer settings → Fine-grained tokens:
   - Repository access: *Only select repositories* → `todo-data`
   - Permissions: **Contents → Read and write**
3. **Host the app:**
   - **GitHub Pages:** in this repository, go to Settings → Pages → Source: *GitHub Actions*, then push to `master`. The workflow publishes the `app/` folder. On the free plan, Pages only works for public repositories. The app code contains no personal data, so it's safe for this repository to be public.
   - **Cloudflare Pages** (works with a private repository): Workers & Pages → Create → Pages → connect this repository, set the build command to empty and the output directory to `app`.
4. On your phone, open the site, then use **Share → Add to Home Screen** (iPhone) or **Install app** (Android).
5. Tap the ⚙ button, enter your GitHub username, `todo-data` and the token, then tap **Save & sync**.

The ⚙ settings screen also has **Download backup**, which saves a JSON copy of everything.

## Android app

`android/` is a tiny Android app that opens the site full-screen, with no browser bar. The built, signed APK is published with the site as `daily.apk` (Settings → **Get the Android app**). Everything the app does lives on the website, so it only needs rebuilding if `android/` changes:

```
cd android
ANDROID_HOME=/path/to/android-sdk gradle assembleRelease
cp app/build/outputs/apk/release/app-release.apk ../app/daily.apk
```

Bump `versionCode` in `android/app/build.gradle` when you do. `android/build-apk.sh` builds it with only the Android SDK (no Gradle downloads): `ANDROID_HOME=… android/build-apk.sh`.

In the Android app, 📝 note links open the Scriptorium app when it's installed (version 1.1 or later), otherwise the browser. The APK is signed with `android/daily.keystore`, which is kept in the repo so every rebuild installs as an update over the previous one. It's a personal signing key for a sideloaded app, not a Play Store identity.

## Running locally

```
python3 -m http.server -d app 8000
```

Then open http://localhost:8000.
