# pipette-typing-data

Curated [Tatoeba](https://tatoeba.org) sentence packs that power the Typing Test
feature of the [Pipette](https://github.com/darakuneko) ecosystem.

This repo is the public, CDN-served home of the `tatoeba` typing-test packs —
the same role monkeytype's own repo plays for its word lists. The Pipette Hub
bundles only a small manifest whose `downloadUrlBase` points at this repo's raw
URL pinned to a commit; clients fetch each pack directly from GitHub's raw CDN.

## Layout

```
tatoeba/<language>.json    # { "name": "<language>", "words": ["sentence", ...] }
```

Each `words` entry is a full sentence (not a single word). Files are UTF-8, with
sentences trimmed, de-duplicated, length-filtered (10–80 characters), sorted,
and capped at 10000 per language.

The `japanese_hiragana` and `japanese_katakana` packs are kana renderings of
Japanese sentences, derived from Tatoeba's furigana transcriptions (reviewed or
high-confidence readings only) and converted to a single kana script.

## Consumption contract

Clients download `<downloadUrlBase>/<name>.json` and validate that the file's
UTF-8 byte length matches the `fileSize` advertised in the Hub manifest, so the
files here are byte-for-byte immutable snapshots. Regenerating a pack changes
the Hub manifest's pinned commit and `fileSize`.

## Licensing & attribution

Sentence data is from Tatoeba and carries two licenses depending on the pack:

- **CC0 1.0** (public domain, no attribution): `english`, `bangla`, `kabyle`, `russian`
- **CC BY 2.0 FR** (attribution required): all other packs

See [`NOTICE`](./NOTICE) for the full attribution. Credit: "Tatoeba.org and its
contributors", used under [CC BY 2.0 FR](https://creativecommons.org/licenses/by/2.0/fr/).
These packs are a curated, modified snapshot of the Tatoeba corpus.

## Regeneration

The build script lives in the Pipette Hub repository
(`scripts/build-tatoeba-dataset.mjs`) and writes packs here via
`TATOEBA_PACK_DIR`. Tatoeba's `sort=random` is not reproducible, so the
committed files are the source of truth.
