# Screenshots: capture and publication checklist

Use screenshots from the **real Android app**, not generative recreations presented as product evidence.

## Recommended gallery

| Filename | What to capture | Why it matters |
| --- | --- | --- |
| `01-language-search.png` | Dictionary result with a useful word and readable definitions | Core language value |
| `02-epub-reader.png` | Real EPUB page, reading controls, or text selection | Reading integration |
| `03-personal-library.png` | Book library with demo/public-domain covers | Organization and navigation |
| `04-vocabulary-sets.png` | Saved words, sorting, and set browsing | Vocabulary management |
| `05-study-exercises.png` | Flashcards or Matching with sample terms | Learning workflow |
| `06-learn.png` | Grammar/vocabulary lesson or quiz | Structured Learn content |

## Privacy and rights

Before publishing, check for:

- personal names, account email, notifications, or other identifying details;
- API keys, debug panels, internal URLs, and environment information;
- confidential book titles/covers or copyrighted pages without display rights;
- saved private vocabulary/annotations or user data;
- unfinished screens that could misrepresent actual app availability.

Use a demo account, synthetic vocabulary, and a public-domain or rights-cleared EPUB. Prefer a consistent Android device resolution and crop out the status bar when it contains personal information. Do not claim that a screenshot represents a public app release.

## When files are ready

Put approved images in this `screenshots/` directory, then add a small gallery to the root `README.md`. Do not add broken image references before the image files exist.

Example Markdown, after uploading the files:

```md
| Dictionary | EPUB reader | Vocabulary |
| --- | --- | --- |
| ![Dictionary](screenshots/01-language-search.png) | ![Reader](screenshots/02-epub-reader.png) | ![Vocabulary](screenshots/04-vocabulary-sets.png) |
```
