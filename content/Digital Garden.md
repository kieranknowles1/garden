---
permalink: index
publish: true
modified: 2026-12-22T22:27:49.000Z
---
Welcome to the root of my 100% human-made [Digital Garden](https://forestry.md/).
![[AI-0]]
# What's Here?
Whatever I feel like. If a table shows up as empty, assume I haven't published anything that it would link to.

I use [VirtFolder](https://community.obsidian.md/plugins/virt-folder) instead of filesystem folders, which Quartz doesn't support, so navigation may be a bit awkward.
```base
views:
  - type: table
    name: View
    filters:
      and:
        - categories.isEmpty()
        - publish == true
        - link(file) != this
    order:
      - file.name

```
