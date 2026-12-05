# fiestaboard-library

Lists, mappings and pixel art for the FiestaBoard plugin [Library Manager](https://github.com/lukenukemmp3/fiestaboard-plugin--library-manager).

## Usage

Copy the raw link of a file and paste it as its own line into the entries of a list or mapping, or into the pixel art field, in Library Manager:

```
https://raw.githubusercontent.com/lukenukemmp3/fiestaboard-library/main/mappings/soccer-clubs.txt
```

Library Manager loads the file after saving and keeps it up to date. Local lines win over linked ones, so single values can be overridden locally.

## Format

- Lists: one entry per line, `\n` inside an entry forces a paragraph break.
- Mappings: one `key = value` per line.
- Pixel art: one `id;name;categories;[[codes…]]` per line, codes as a 6×22 (Flagship) or 3×15 (Note) JSON array.
- Lines starting with `#` are comments. UTF-8, at most 1 MB per file.

## License

MIT
