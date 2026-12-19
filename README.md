# Tsunagu (つなぐ)

A Japanese-learning app for complete beginners. *Tsunagu* means "to connect".

It runs in a web browser, as a home-screen app on iPhone, and as an Android app. All lessons and the dictionary work offline once the app is loaded.

**Try it:** `https://YOUR-USERNAME.github.io/YOUR-REPO/` (replace with your own address after you turn on GitHub Pages)

> **Status:** early version. See [Known limitations](#known-limitations) before you rely on it for study.

## What's inside

| Tab | What it does |
|---|---|
| **Home** | Your progress: time spent, words learned, phrases completed, kana and kanji learned, days practiced, and a weekly goal. |
| **Learn** | A path of short lessons, starting with あいうえお. |
| **Kana** | All hiragana and katakana, in 36 lessons. Each one has a listening step, a quiz, and tracing with your finger or mouse. |
| **Kanji** | 1,026 kanji (school grades 1 to 6) in 206 lessons of five. Each kanji shows an animated stroke order (1,008 of them), readings, meanings, and example words. |
| **Phrases** | 94 everyday phrases in 11 situations (greetings, restaurant, shopping, directions and trains, hotel, emergencies and health, and more), with alternative ways to say each one. Searchable. |
| **Words** | 96 beginner words with sound and pronunciation help. |
| **Dictionary** | A built-in Japanese-English dictionary of about 191,000 entries. One search box covers words, kanji and phrases. Search in English, kana, kanji or romaji. |
| **Review** | Spaced review of what you have learned, using quizzes that make you recall the answer. |
| **Grammar** | 23 beginner grammar points (は and です, particles, ます forms, adjectives, て-form, たい and more), each with a short explanation, three examples with audio, and three practice questions. |
| **Settings** (on Home) | Daily reminder (Android notification, or a repeating calendar event on other devices), Japanese voice choice, and backup and restore of your progress with a copy-and-paste code or a file. A welcome flow asks your goal and daily time the first time you open the app. |
| **Play** | Short role-plays where you are Tsunakon: ordering food, the grocery store, office co-workers, meeting someone on the sidewalk. Easy, Medium and Hard (Easy shows romaji and English, Medium shows romaji, Hard is Japanese only). Finishing a scene pays Tsubucks: 10 / 20 / 35 at Easy / Medium / Hard, scaled by accuracy, +12% for a run with no mistakes, 40% when you replay a cleared scene. The shop for new outfits comes next. |
| **AI Practice** | A difficulty picker (Easy, Medium, Hard) changes the missions, the opening lines and how the AI speaks. Daily 60-second missions (konbini, train directions) and roleplays (izakaya, Tokyo friend, job interview, doctor, and more) with Tsuna. Objectives tick off live, choose casual, polite or keigo and see a vibe check, show furigana, kanji, kana or romaji, tap any word to see it in the dictionary and add it to your flashcards, get reply ideas when stuck, shadow a line with a clarity check, and finish with a report card. Free users get one short mission a day and a score; Pro unlocks everything else. Needs the tester server. |

### How the learning is designed

- Short lessons with a quiz after each step, so you recall answers instead of only reading them.
- Review that comes back after 10 minutes, then 1, 3, 7 and 16 days.
- Writing practice by tracing.
- A weekly goal and a fixed daily cue, with no punishing streak counter.
- Pronunciation help: sound-by-sound breakdowns, long vowels, small っ, and ん, and a polite or casual tag on phrases. Voice comes from your device's own Japanese voice.

## Use it

### In a browser or on an iPhone

1. Open the web address above in Safari or another current browser.
2. On iPhone, tap **Share**, then **Add to Home Screen**.

The dictionary is a large file. The first load takes a moment, and the dictionary says when it is ready.

### On Android

The Android version is the same web app inside a small Android wrapper. The project is in the `android` folder (if you have added it). To build it:

1. Install [Android Studio](https://developer.android.com/studio).
2. Open the project, then choose **Build > Build Bundle(s) / APK(s) > Build APK(s)**.
3. Copy `app-debug.apk` to your phone and open it.

When you update the app, replace `app/src/main/assets/index.html` with the new `index.html` and build again.

## Publish your own copy with GitHub Pages

1. Put `index.html` in the root of this repository.
2. Go to **Settings > Pages**, choose **Deploy from a branch**, pick `main` and `/ (root)`, and save.
3. Wait a minute or two. The address appears on that page.

Never put an API key or any other secret in this repository. Anything in it can be read by anyone.

## Known limitations

- **Pitch accent is unverified.** The pitch lines for about 55 words were written from memory and have not been checked against a reference.
- **Phrase variations need review.** The alternative ways to say each phrase were written without a native speaker. Have one check them before you depend on them.
- **The built-in dictionary is from 2021.** It is the JMdict release in the `jamdict-data` package (191,541 entries). Newer entries are missing.
- **Native audio** is one speaker, 2 to 3 example words per kanji (3,018 clips). Words without a clip use the phone's voice.
- **Some search results can look odd**, because ranking uses word frequency and simple matching.
- **Progress is saved on the device and browser you use.** It does not sync between devices, and clearing the browser's site data erases it.
- **Not yet tested on a wide range of phones.** Audio quality depends on the Japanese voice installed on each device.
- **AI Practice is in testing.** It talks to a small server that holds the AI key, so it only works with an access code. Pro is unlocked by a second code; real purchases are not built yet. It can make mistakes in its Japanese, and the clarity check is not a native speaker's judgement.

## Planned

- Real payments (Google Play Billing and Apple in-app purchase), accounts, and server-side usage limits before a public AI launch.
- Review of phrases and pitch accent by a native speaker.
- App store versions.

## Credits and licenses

The dictionary and kanji information come from the **Electronic Dictionary Research and Development Group (EDRDG)**:

- **JMdict** (Japanese-English dictionary) and **KANJIDIC2** (kanji information), used under the [Creative Commons Attribution-ShareAlike 4.0 license](https://creativecommons.org/licenses/by-sa/4.0/). See the [EDRDG license statement](https://www.edrdg.org/edrdg/licence.html).
- The data was taken from the `jamdict-data` package.

The EDRDG license requires credit to the source and share-alike terms for the dictionary data. If you plan to sell the app, read the license first, and get legal advice if you are unsure how it applies.

**Code license:** choose one for the rest of the project and add a `LICENSE` file. Until you do, the code is not licensed for others to reuse.

## Contributing

Corrections to Japanese content are the most useful contribution: wrong readings, unnatural phrases, or incorrect pitch accent. Please open an issue and say what you changed and why.

Stroke-order animations come from **Kanji alive** (https://kanjialive.com), licensed [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Keep this credit and link in the app, the store listing, and your website. Do not use the Kanji alive name or logo as your own.

Native example-word audio is from the same source. The files are in `kanji/anim/` (12 MB) and `kanji/audio/` (21 MB). For GitHub Pages, upload the `kanji` folder next to `index.html`. For Android, it is already inside the project's `assets` folder.

## Tsunakon's wardrobe

On the Home tab, the Wardrobe card lets you dress Tsunakon in a hat, coat, glasses and shoes, and later in items bought in the Shop. He wears them everywhere in the app until you change them. Backups include the outfit. The app icon always stays the plain Tsunakon.

## Security notes

- The app has a Content Security Policy: it can only talk to its own files, Google Fonts and the AI server, and cannot load outside scripts, frames or plugins.
- Android: app data is not included in phone backups (allowBackup off), plain http traffic and file access from the web view are off, only http, https and mailto links leave the app, and the boot receiver is not exposed to other apps.
- Backups are checked on restore: unexpected fields are dropped, outfit and shop items must be real ones, and your AI code and tier are never read from a backup.
- The AI server limits request size, limits message length, locks an address out for 10 minutes after 10 wrong codes, and never shows provider errors unless DEBUG is set. Delete DEBUG after testing. Keep API keys and codes only as Cloudflare secrets. Add a Cloudflare Rate Limiting rule on /chat and a monthly spend limit at your AI provider.

## Backup reminders

Once there is real progress to lose, the Home tab (and the Play results and Shop pages) show a "Back up your progress" card. It appears if you have never backed up, if your last backup is over 7 days old, or if you have earned a lot since. Copying the code marks you as backed up. "Remind me in 3 days" hides it for 3 days.
