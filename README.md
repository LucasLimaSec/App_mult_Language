# Multi-Lingua — personal language learning app

A native Android app built with React Native + Expo to study **English** (intermediate → fluent speaking), **Spanish** (zero → B1) and **Mandarin Chinese** (zero → HSK 2) in one 15–20 minute daily session.

The MVP works **fully offline and with no AI API**: lessons, flashcards and speaking practice with scripted dialogues are bundled with the app. AI voice conversation comes in a second stage, behind a toggle, without rewriting the app.

## Features

- Short lessons, flashcards and dialogues packaged as JSON
- Spaced repetition with the FSRS algorithm (`ts-fsrs`)
- Listen-and-repeat for every sentence: system text-to-speech (`expo-speech`) and on-device speech recognition
- Simple pronunciation scoring by comparing the transcript with the target sentence
- Chinese: pinyin and tones (`pinyin-pro`), stroke order (`hanzi-writer-data` + `react-native-svg`) and an offline CC-CEDICT dictionary in SQLite
- All data stays on the device, with exportable backups

## Tech stack

| Layer | Choice |
|---|---|
| App | React Native + Expo (TypeScript), Expo Router |
| Styling | NativeWind (Tailwind for React Native) |
| Local data | `expo-sqlite` + Drizzle ORM |
| Build | EAS Build / EAS Submit (Google Play) |
| Stage 2 backend | Serverless functions on Vercel to keep AI API keys out of the app |

## Running

```bash
npm install
npm start            # Expo dev server
npm run typecheck
npm test
```

The full development plan (in Portuguese) is in [`PLANO.md`](PLANO.md).
