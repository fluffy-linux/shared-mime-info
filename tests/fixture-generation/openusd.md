# OpenUSD detection fixtures

Synthetic USDA 1.0 scene and uncompressed USDZ containing it, with the payload aligned to 64 bytes. USDZ has no unique ZIP prefix. ASCII magic recognizes the published 1.0 version only.

`registered-scene.usd` is a copy of the ASCII scene. `registered-crate.usd`
uses the same bytes as `registered-crate.usdc`. The shared `.usd` suffix
exercises content detection for both representations. The `#usda 1.00` near
miss checks the end of the text version header.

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
