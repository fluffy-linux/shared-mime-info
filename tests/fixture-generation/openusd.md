# OpenUSD detection fixtures

Synthetic USDA 1.0 scene and uncompressed USDZ containing it, with the payload
aligned to 64 bytes. USDZ has no unique ZIP prefix.

`registered-scene.usd` is a copy of the ASCII scene. `registered-crate.usd`
uses the same bytes as `registered-crate.usdc`. The shared `.usd` suffix
exercises content detection for both representations.

`registered-scene-1.{1,2,3}.usd` are hand-written single-prim scenes. They use
the headers the [OpenUSD writer] emits when selecting USDA for a new `.usd`
file and setting `USD_WRITE_NEW_USDA_FILES_AS_VERSION` to 1.1, 1.2, or 1.3;
the scenes do not need features specific to those versions. ASCII magic
requires an exact 1.0, 1.1, 1.2, or 1.3 header followed by LF or CRLF. The
`#usda 1.00` and `#usda 1.30` near misses check that a longer version does not
match a supported prefix.

[OpenUSD writer]: https://github.com/PixarAnimationStudios/OpenUSD/blob/ee47c679abde5b467a7b6a41f3b2285564a4222e/pxr/usd/sdf/usdaFileFormat.cpp#L40-L85

The Crate fixtures contain a synthetic bootstrap header, without the table
of contents or scene data. The negative changes the last identifier byte.

```sh
python3 - <<'PY'
from pathlib import Path
from struct import pack

header = pack('<8s8sQ64x', b'PXR-USDC', bytes((0, 9, 0)), 88)
Path('registered-crate.usdc').write_bytes(header)
Path('registered-crate.usd').write_bytes(header)
Path('registered-not-crate.usd').write_bytes(header[:7] + b'X' + header[8:])
PY
```

References:
https://www.iana.org/assignments/media-types/model/vnd.usda
https://www.iana.org/assignments/media-types/model/vnd.usdz+zip
https://openusd.org/release/spec_usdz.html
https://openusd.org/release/glossary.html#crate-file-format
https://github.com/PixarAnimationStudios/OpenUSD/blob/release/pxr/usd/sdf/crateFile.h
