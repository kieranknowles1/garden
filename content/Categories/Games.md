---
cssclasses:
  - full-width
publish: true
modified: 2026-12-01T20:23:15.000Z
---

```base
properties:
  file.name:
    displayName: Name
  note.genres:
    displayName: Genres
views:
  - type: cards
    name: Table
    filters:
      and:
        - categories.contains(link("Games"))
    order:
      - file.name
      - genres
    image: note.cover
    imageAspectRatio: 1.5
    imageFit: contain

```
