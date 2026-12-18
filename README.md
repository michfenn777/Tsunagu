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
| **Kanji** | 1,026 kanji (school grades 1 to 6) in 206 lessons of five. Each kanji shows readings, meanings, and example words. |
| **Phrases** | 94 everyday phrases in 11 situations (greetings, restaurant, shopping, directions and trains, hotel, emergencies and health, and more), with alternative ways to say each one. Searchable. |
| **Words** | 96 beginner words with sound and pronunciation help. |
| **Dictionary** | A built-in Japanese-English dictionary of about 191,000 entries. One search box covers words, kanji and phrases. Search in English, kana, kanji or romaji. |
| **Review** | Spaced review of what you have learned, using quizzes that make you recall the answer. |
| **AI Practice** | A conversation partner. **Not available yet.** It needs a server and is still being developed. |
| **Why** | The reasoning behind how the app teaches. |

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
- **No kanji stroke order** is shown yet.
- **Some search results can look odd**, because ranking uses word frequency and simple matching.
- **Progress is saved on the device and browser you use.** It does not sync between devices, and clearing the browser's site data erases it.
- **Not yet tested on a wide range of phones.** Audio quality depends on the Japanese voice installed on each device.
- **AI Practice is a placeholder.**

## Planned

- AI conversation practice through a small server that keeps the AI provider's key secret, with message limits.
- Review of phrases and pitch accent by a native speaker.
- Kanji stroke order.
- App store versions.

## Credits and licenses

The dictionary and kanji information come from the **Electronic Dictionary Research and Development Group (EDRDG)**:

- **JMdict** (Japanese-English dictionary) and **KANJIDIC2** (kanji information), used under the [Creative Commons Attribution-ShareAlike 4.0 license](https://creativecommons.org/licenses/by-sa/4.0/). See the [EDRDG license statement](https://www.edrdg.org/edrdg/licence.html).
- The data was taken from the `jamdict-data` package.

The EDRDG license requires credit to the source and share-alike terms for the dictionary data. If you plan to sell the app, read the license first, and get legal advice if you are unsure how it applies.

**Code license:** choose one for the rest of the project and add a `LICENSE` file. Until you do, the code is not licensed for others to reuse.

## Contributing

Corrections to Japanese content are the most useful contribution: wrong readings, unnatural phrases, or incorrect pitch accent. Please open an issue and say what you changed and why.
