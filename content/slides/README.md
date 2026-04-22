# Slides

Use this folder for slide material connected to talks and clips.

## Recommended practice

For each talk, keep the exported PDF here as the main production source:

`YYYY-MM-DD_short-talk-title.pdf`

The PDF is usually enough for:

- matching transcript moments to slides;
- taking screenshots for reels;
- giving editors visual references;
- reviewing the talk without rebuilding the deck.

## Optional Overleaf source

If the Overleaf project is yours and you expect to edit or reuse the deck, also keep the source project in:

`content/slides/source_projects/YYYY-MM-DD_short-talk-title/`

This is useful for:

- changing slides later;
- extracting figures or tables cleanly;
- preserving Beamer/LaTeX source;
- tracking how the public-facing explanation evolves.

Do not rely only on the Overleaf source for production. Always keep a PDF export too.

## What not to commit

Avoid committing local LaTeX build artifacts such as `.aux`, `.log`, `.out`, `.toc`, `.nav`, `.snm`, and `.synctex.gz`. These are ignored by `.gitignore`.
