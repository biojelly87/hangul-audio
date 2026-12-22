# My First Hangul · Audio Companion

**Free Korean audio companion for _My First Hangul_ (WorkingNotion Book 1).**

Scan the QR code in the book, tap any card, and hear clear Korean. No app, no login, no ads.

🔊 **Live site: https://biojelly87.github.io/hangul-audio/**

## What's inside

| Section | Contents |
| --- | --- |
| Consonants | 14 basic consonants (ㄱ–ㅎ) with Korean names, romanization, sound hints |
| Vowels | 10 basic vowels (ㅏ–ㅣ) with English sound hints |
| Syllables | 140 syllable blocks (14 consonants × 10 vowels) in 14 tap-able rows, plus an expandable all-rows chart |
| Words | First Korean words by theme: Animals, Food & Drinks, Family & Body, Colors & Nature, and Numbers 1–10 (Native & Sino-Korean) |

Every tile plays a real recorded Korean MP3 clip (218 clips in total), with the Web Speech API as a graceful fallback.

## Design

Warm cream, deep navy, sage and coral — matching the _My First Hangul_ book cover. Built as a single self-contained `index.html` with mobile-first CSS and vanilla JavaScript. Hosted with GitHub Pages.

## Structure

```
index.html          single-page app (inline CSS + JS + content data)
assets/             WorkingNotion logo, book cover thumbnail, icons
audio/              recorded Korean MP3 clips
  consonants/       14 clips
  vowels/           10 clips
  syllables/        140 clips
  words/            52 clips
  welcome.mp3       English welcome clip
  welcome-ko.mp3    Korean welcome clip
```

## Run locally

Open `index.html` in a browser, or serve the folder with any static file server:

```
python3 -m http.server 8000
```

---

WorkingNotion · My First Hangul — Book 1
