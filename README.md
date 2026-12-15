<div align="center">

# MORODIC

### Read. Understand. Remember.

**A multilingual reading and language-learning application built with React Native and Expo.**

*Android preview in active development · Application source code is private*

**React Native · Expo · TypeScript · Supabase · PostgreSQL · EPUB.js**

</div>

---

## Overview

MORODIC brings EPUB reading, contextual language tools, vocabulary organization, and spaced-repetition study into one mobile experience. The goal is to make it easier to move from encountering an unfamiliar word while reading to understanding, saving, and reviewing it.

The project is developed as a personal software engineering project. It is currently tested through Android preview builds and is **not presented as a publicly released, production-ready application**.

## Product highlights

| Area | What it offers |
| --- | --- |
| **EPUB reading** | Import personal EPUB books, adjust reader settings, track reading progress, search within a book, and manage bookmarks and highlights. |
| **Dictionary & translation** | Look up vocabulary across English, Arabic, Romanian, and German; access definitions, examples, grammar information, and contextual language tools where available. |
| **Vocabulary & sets** | Save words into personal collections, browse and search sets, and filter or sort vocabulary for focused study. |
| **Flashcards & exercises** | Review cards with SM-2-based scheduling and practice vocabulary through interactive exercise flows, including Matching. |
| **Learn** | Explore curated grammar and vocabulary material, short quizzes, and learning progress. Content coverage differs by language. |
| **Personal library & Discover** | Organize imported books into a personal library and browse the catalog workflow where available. |
| **Multilingual interface** | English, Arabic, Romanian, and German interface support, including right-to-left layout considerations. |

## Screenshots

*Real Android preview screenshots. MORODIC is in active development, so the interface and features may change.*

| Dictionary & grammar | EPUB reader |
| :---: | :---: |
| <img src="screenshots/01-dictionary.jpg" alt="MORODIC dictionary lookup and Romanian noun grammar" width="270"> | <img src="screenshots/02-epub-reader.jpg" alt="MORODIC EPUB reading view" width="270"> |

| Personal library | Vocabulary sets |
| :---: | :---: |
| <img src="screenshots/03-personal-library.jpg" alt="Personal EPUB library" width="270"> | <img src="screenshots/04-vocabulary-sets.jpg" alt="Saved vocabulary cards" width="270"> |

| Study dashboard | Matching exercise |
| :---: | :---: |
| <img src="screenshots/05-study-exercises.jpg" alt="Flashcards and practice dashboard" width="270"> | <img src="screenshots/06-matching.jpg" alt="Multilingual matching exercise" width="270"> |

| Language home | Reader customization |
| :---: | :---: |
| <img src="screenshots/07-language-home.jpg" alt="Language lookup home and word of the day" width="270"> | <img src="screenshots/08-reader-settings.jpg" alt="EPUB reader theme and appearance settings" width="270"> |

Screenshots reflect a development preview, not a public release. The gallery will be updated as MORODIC evolves.

## Engineering highlights

MORODIC has been a practical exercise in building and maintaining a stateful mobile application rather than a collection of isolated demo screens.

- **Reader integration:** an EPUB rendering engine inside a React Native WebView, with location tracking, reading settings, annotations, and vocabulary actions connected to book context.
- **Local and remote data:** personal EPUB files remain device-managed, while account-scoped metadata and study records use Supabase services. The project includes explicit backup and recovery workflows.
- **Progressive language enrichment:** dictionary responses are handled in stages, so available base information can appear while optional grammar and supplementary details are resolved.
- **Learning-state reliability:** scheduled card reviews and related vocabulary operations use persistent state and synchronization paths, with additional device acceptance still in progress.
- **Large vocabulary browsing:** work on bounded rendering, deferred rich details, filters, sorting, and navigation for sizable saved word collections.
- **Release workflow:** Expo/EAS Android preview builds, over-the-air updates, and documented validation and regression checks.

For a higher-level technical view, see [Architecture](docs/ARCHITECTURE.md) and [Development notes](docs/DEVELOPMENT_NOTES.md).

## Technology

| Layer | Tools |
| --- | --- |
| Mobile | React Native, Expo SDK 54, TypeScript, Expo Router |
| UI and state | React Native Reanimated, Zustand, AsyncStorage |
| Reading | `@epubjs-react-native/core`, React Native WebView |
| Backend services | Supabase Auth, PostgreSQL, Storage, Edge Functions |
| Learning | SM-2-based review scheduling, custom study and practice flows |
| Delivery | EAS Build and EAS Update (Android preview) |

## High-level architecture

```mermaid
flowchart LR
    User[Mobile user] --> App[React Native / Expo app]
    App --> Local[Local EPUB files and device state]
    App --> Reader[EPUB reader / WebView]
    App --> Backend[Supabase services]
    Backend --> DB[(PostgreSQL)]
    Backend --> Storage[Storage]
    Backend --> Edge[Edge Functions]
    Edge --> AI[External language-model providers]
```

This simplified overview intentionally omits private configuration, credentials, internal endpoint names, and deployment details.

## Current status

**In active development.** Several features are implemented and have undergone source-level, automated, or preview validation. Selected Android interaction flows and cross-device scenarios still require acceptance testing. Feature behavior may change during development.

- **Public app download:** not available here.
- **Source code:** private; this repository contains project documentation only.
- **Screenshots:** available above from Android preview builds; visuals and features may change.

See [Project status](docs/STATUS.md) for what is and is not being claimed.

## About the developer

MORODIC is a personal project by **Moaead Barhom**, a software developer and MSc Data Engineering student at Politehnica University Timișoara.

[GitHub profile](https://github.com/Moaead609) · [LinkedIn](https://www.linkedin.com/in/moaead-barhom-99a174302/)

---

<sub>This showcase documents an in-development personal project. It is not the application source repository and does not provide a public service or download.</sub>
