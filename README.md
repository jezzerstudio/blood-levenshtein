# levenshtein

Edit distance and did-you-mean suggestions for [Blood](https://blood.dev)
0.0.28 (pre-alpha). Distances count Unicode code points, not bytes.

## API

```blood
levenshtein.distance("kitten", "sitting")   // 3
levenshtein.damerau("form", "from")         // 1 (adjacent transposition)
levenshtein.similarity("kitten", "sitting") // f64 in [0.0, 1.0]
levenshtein.closest("comit", words)         // Option<str>
levenshtein.closest_within("comit", words, 2)
levenshtein.suggestions("comple", words, 3, 2)
levenshtein.rank("comit", words)            // Vec<Scored>, best first
```

Ties break alphabetically, so results are stable regardless of candidate
order.

## CLI

```
levenshtein kitten sitting
levenshtein --closest comit words.txt
levenshtein --help | --version
```

## Limits

`damerau` is the optimal-string-alignment variant (each substring edited
at most once), not unrestricted Damerau-Levenshtein. `rank` sorts with a
simple selection sort and computes a full distance per candidate — fine
for command/keyword lists, not for scanning a large dictionary per
keystroke. No case folding or normalization: compare pre-normalized text.

## Build

```
blood check . && blood test . && blood build .
```

MIT licensed.
