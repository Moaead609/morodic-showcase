# MORODIC: architecture overview

> Public, high-level architecture notes. Implementation details and credentials remain in a private application repository.

## Application layers

### Mobile client

The mobile application uses **React Native + Expo + TypeScript**, with **Expo Router** for navigation. Its main surfaces include language lookup, Learn, saved vocabulary, exercises, the EPUB library and reader, and account settings.

**Zustand**, **AsyncStorage**, and device-secure storage serve different local state and session needs. The codebase also contains UI component reuse, theming, and multilingual/RTL handling.

### Reader and personal data

EPUB rendering is built around `@epubjs-react-native/core` inside a WebView. Reading progress and user-created annotations are tied to the book-reading context. Personal EPUB file bytes are managed separately from cloud metadata, with explicit import and recovery workflows.

### Cloud services

**Supabase** provides authentication, PostgreSQL-backed records, object storage, and Edge Functions. Vocabulary, study data, and account-owned reading metadata are coordinated between the client and the backend.

### Language services

Dictionary and translation-related requests pass through backend-controlled language-service functions. The client can present base lexical information before later optional grammar and supplementary information arrives. Cached entries, user-owned fields, and backend validation are distinct concerns.

### Learning and review

Saved vocabulary provides candidates for scheduled review and free practice. SM-2-based review scheduling, offline/retry handling, and study-session data have received dedicated engineering work. Matching and other exercise flows have staged implementations and remain subject to device acceptance.

## Important engineering constraints

- **Book identity:** retained reading positions, bookmarks, highlights, and linked vocabulary should not be lost when a local EPUB is reattached.
- **Account ownership:** cached and persisted content must respect the active user and avoid cross-account display.
- **Large collections:** vocabulary browsing should avoid loading and rendering every rich card at once.
- **Progressive responses:** an optional language-information request must not overwrite previously saved user fields incorrectly.
- **Preview versus production:** automated checks, browser tests, hosted tests, and physical-device tests are separate evidence levels.

## Scope of this document

No public API or backend is exposed by this showcase. Diagrams are conceptual, not a fully enumerated schema or deployment manifest.
