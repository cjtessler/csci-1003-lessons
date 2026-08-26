# csci-1003-lessons — redirect stub (do not delete)

This repository holds nothing but a redirect. **It exists to keep a name, not to
hold code.**

## Why

The course materials repo was renamed `csci-1003-lessons` → [`cs`](https://github.com/cjtessler/cs)
on 2026-08-26, because it long ago outgrew a single course (it now carries CSCI
1003, CSCI 2003, DATA 1003, SDEV 1003, and the in-person section). Its content is
published at **https://cs.tessler.dev**.

The problem with renaming: rendered lesson pages that were already imported into
MyFire (D2L) have absolute URLs baked into their HTML —

    https://cjtessler.github.io/csci-1003-lessons/interactives/sorting-demo.html
    https://cjtessler.github.io/csci-1003-lessons/website/schedule/csci1003-fall-2026.html

44 pages embed an interactive that way, plus the Fall 2026 schedule iframe. Those
copies live inside D2L and cannot be fixed by editing the repo — only by
re-importing every affected module. Renaming the repo would have blanked all of
them.

So this stub keeps the old name, and its Pages site forwards every legacy path to
the same path on `cs.tessler.dev`.

## How

GitHub Pages serves `404.html` for any path it cannot match. Since this repo has
no other files, *every* legacy URL hits `404.html`, which strips the
`/csci-1003-lessons/` prefix and redirects to `https://cs.tessler.dev/<rest>`,
preserving the query string and hash (the lesson viewer routes on `?course=` and
`#m/<module>/i/<page>`).

## Don't

- **Don't delete this repo**, and don't rename it. Both break live course content.
- **Don't add content here.** Any real file would be served instead of being
  redirected, silently reintroducing a second copy of the site.
- **Don't disable Pages** on it.

New content should never link here. The rule, recorded in `cs`'s `CLAUDE.md`, is
that absolute URLs in course material point at `https://cs.tessler.dev/`.
