# CalmSpace

A mental health app with mood tracking, guided journaling and breathing exercises.

> Based on [shipschematic/mindeased-app](https://github.com/shipschematic/mindeased-app) by shipschematic, released under the MIT License. Renamed and polished by Vazir Singh.

## Features

- Mood check-ins with the reason behind each mood
- Guided breathing exercises
- Guided journal

## Tech stack

React Native 0.88, Expo SDK 58, TypeScript, Zustand, TanStack Query, React Navigation, Firebase Auth and Firestore

## Getting started

```bash
npm install
cp .env.example .env
npx expo start
```

You need your own Firebase project: add the web values to `.env`, and add `google-services.json` and `GoogleService-Info.plist` to the project root.

Full setup details, architecture notes and scripts are in [docs/PROJECT_NOTES.md](docs/PROJECT_NOTES.md).

## Credits

This app started from [shipschematic/mindeased-app](https://github.com/shipschematic/mindeased-app) by shipschematic. Thanks to the original author for publishing it under the MIT License.

## License

MIT. See [LICENSE](LICENSE). The original copyright notice is kept as the license requires.
