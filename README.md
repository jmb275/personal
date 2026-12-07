# Bradley family pages

Personal site, served by GitHub Pages at https://personal.justinmbradley.com/ (the `CNAME` file
sets that domain; jmb275.github.io/personal/ redirects there).

## Rules for anything published here

- The repo is public. Private pages are committed **only** in encrypted form, made with
  [StatiCrypt](https://github.com/robinmoisson/staticrypt). The unencrypted HTML is built outside
  this repo and is never committed, not even temporarily: git history is public too.
- Passwords never go in this repo or in commit messages. They are kept in Justin's private notes.
- Every page carries `<meta name="robots" content="noindex, nofollow">` in its outer (unencrypted)
  page. That keeps it out of search engines; it does not hide it from anyone with the link.

## Pages

| Path | Page |
|---|---|
| `trips/2026_oahu/` | Oahu trip plan, December 2026 (source kept privately, outside this repo) |

To update a page: copy the source to a temp folder outside Dropbox, add the head tags (doctype,
viewport, `noindex`), encrypt with `staticrypt <file> -p <password> -d <outdir> --short --remember 30`,
add the `noindex` meta to the output's `<head>`, and copy only the encrypted output here.
