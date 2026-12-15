# Selected development work

These notes highlight engineering problems addressed during MORODIC's development. They are **not claims that every behavior has passed final device acceptance**.

## 1. EPUB reading inside a mobile app

The reader integrates an EPUB engine with React Native and a WebView. Features include personal book imports, saved positions, bookmarks, highlights, and in-book language actions. Work has also focused on preserving content and reading state when books are reattached or local file availability changes.

**Remaining work:** large-book import latency, pagination/scrolling improvements, and selected physical Android interaction checks.

## 2. Dictionary and translation reliability

Dictionary lookup supports multilingual requests and incremental presentation of base information, grammar, and optional extras. Several engineering passes have addressed cache reuse, linguistic validation, write consistency, and conflicts between old and new results.

**Remaining work:** acceptance for specific lexical edge cases, backend behavior, and mobile interactions.

## 3. Scalable vocabulary browsing

Saved vocabulary can grow into large sets. Iterations on its browsing experience include compact versus richer card presentation, sort and filter choices, bounded rendering windows, jump navigation, and account-scoped preferences.

**Remaining work:** final Android performance and navigation verification on large sets.

## 4. Study and exercise continuity

Flashcards use SM-2-based scheduling. The app also includes integrated practice flows, such as Matching, and progress-related screens. Work has addressed preserving operations across retries and making state changes account-aware.

**Remaining work:** device-level and multi-device acceptance for recently integrated exercises.

## 5. Preview delivery and testing

Development uses Expo and Android preview builds with over-the-air updates. Documentation in the private source repository separates local automated regressions, hosted service checks, and physical acceptance.

**Public claim boundary:** no release or benchmark is presented as independently verified by this showcase.
