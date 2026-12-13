# START_HERE — XenoBot Bundles Archive

This repository is a **lossless, self-describing bundle archive** of the author's
original XenoBot scripts (`.lua`, `.txt`, `.xbst`), plus a `manifest.csv` that maps
every original file to the bundle that contains it.

## What this repo contains

- `bundle_0001.txt` … `bundle_0503.txt` — 503 text bundles.
- `manifest.csv` — one row per original file: `bundle,path,ext,bytes`.

## Bundle format (exact)

Every original file inside a bundle is wrapped like this:

```
<<<FILE_START>>>
PATH: Scripts\<subfolder>\<file>.<ext>
SIZE: <bytes>
<<<CONTENT>>>
...raw bytes of the original file...
<<<FILE_END>>>
```

Nothing is split, nothing is truncated, nothing is deduplicated.

## Guarantees (verified at creation time)

- Files found:   3,697
- Bundles:       503
- Input bytes:   73,735,317
- Payload bytes: 73,735,317
- Verification:  PASS — no data lost

## How an AI should use this repo

1. Fetch `manifest.csv`:
   `https://raw.githubusercontent.com/Samo-Coding/xenobot-bundles/main/manifest.csv`
   Search it for the filename or subfolder the user mentioned. The `bundle` column
   tells you which `bundle_NNNN.txt` holds it.
2. Fetch that bundle:
   `https://raw.githubusercontent.com/Samo-Coding/xenobot-bundles/main/bundle_NNNN.txt`
3. Locate the file inside the bundle between `<<<FILE_START>>>` and `<<<FILE_END>>>`
   by matching the `PATH:` line. Everything between `<<<CONTENT>>>` and
   `<<<FILE_END>>>` is the exact original file.

Example URL pattern:
`https://raw.githubusercontent.com/Samo-Coding/xenobot-bundles/main/bundle_0002.txt`

## Recommended workflow for AI sessions

- Always fetch `manifest.csv` first to locate the bundle for a given filename.
- Fetch only the bundles needed for the request (bundles are ~100–200 KB each).
- When the user provides a filename (e.g. `Follow Person.lua`), look it up in
  `manifest.csv` first, then fetch that bundle only.
- To search across many files by keyword, fetch bundles in order and use text search
  on the `PATH:` headers to scope to the right file.

## Sibling repo

The **original folder tree** (unbundled) plus full inventory
(`files.csv`, `folders.csv`, `extensions.csv`, `inventory.json`, `SUMMARY.txt`)
is in:
`https://github.com/Samo-Coding/XenoBot_Feed_Data`

Prefer this bundles repo when you need to fetch many files quickly.
Prefer `XenoBot_Feed_Data` when you need a single specific file by path.

## Do not

- Do not parse bundle files as Lua. They are containers; the original Lua lives
  inside the `<<<CONTENT>>> … <<<FILE_END>>>` block.
- Do not assume each bundle = one file. Bundles can contain many files.
- Do not assume bundle order matches alphabetical or path order — always use
  `manifest.csv`.