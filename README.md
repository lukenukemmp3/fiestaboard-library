# fiestaboard-library

Lists and mappings for the FiestaBoard plugin [Library Manager](https://github.com/lukenukemmp3/fiestaboard-plugin--library-manager).

## Usage

Copy the raw link of a file and paste it as its own line into the entries of a list or mapping in Library Manager:

```
https://raw.githubusercontent.com/lukenukemmp3/fiestaboard-library/main/mappings/fussball-vereine.txt
```

Library Manager loads the file after saving and keeps it up to date. Local lines win over linked ones, so single values can be overridden locally.

## Contents

| File | Type | Content |
|---|---|---|
| [`mappings/fussball-vereine.txt`](mappings/fussball-vereine.txt) | Mapping | German football clubs, shortened for the Vestaboard (22 tiles) |
| [`mappings/mario-kart.txt`](mappings/mario-kart.txt) | Mapping | Mario Kart track names, shortened |

## Format

- Lists: one entry per line, `\n` inside an entry forces a paragraph break.
- Mappings: one `key = value` per line.
- Lines starting with `#` are comments. UTF-8, at most 1 MB per file.

## License

MIT
