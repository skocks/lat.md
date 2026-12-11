---
'@lat.md/core': patch
'lat.md': patch
---

Speed up `lat check` on large vaults. Resolving a wiki link that omits a file's h1 heading scanned every section id once per link; the root headings of each file are now indexed once per check. On a vault with 606 Markdown files (3.3 MB), `lat check` went from 1.55 s to 0.48 s with identical output.
