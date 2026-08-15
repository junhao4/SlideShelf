# Page composition interaction prototype

> **THROWAWAY PROTOTYPE** — this is a discussion artifact, not production application code.

Three variants of SlideShelf's Page-composition experience, switchable via `?variant=A`, `?variant=B`, or `?variant=C`, on a standalone prototype page because the application has no routes yet.

Run from the repository root:

```sh
python3 -m http.server 4173 --bind 127.0.0.1 --directory prototypes/page-composition
```

Then open <http://localhost:4173/?variant=A>.

The prototype keeps all state in memory. Reloading the page restores the sample Document.

Variant C includes two in-memory Page-navigation modes: top-to-bottom scrolling and left-to-right swiping. Use the `↕` / `↔` button in its compact toolbar to switch modes.
