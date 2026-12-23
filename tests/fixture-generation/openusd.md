# OpenUSD detection fixtures

Synthetic USDA 1.0 scene and uncompressed USDZ containing it, with the payload
aligned to 64 bytes. USDZ has no unique ZIP prefix.

`registered-scene.usd` is a copy of the ASCII scene. `registered-crate.usd`
uses the same bytes as `registered-crate.usdc`. The shared `.usd` suffix
exercises content detection for both representations.

`registered-scene-1.{1,2,3,4}.usd` are hand-written single-prim scenes.
The [OpenUSD writer] can introduce new minor versions. The `#usda 1.`
prefix identifies the family without validating the minor version, so
`#usda 1.00` and `#usda 1.30` match by content too. The `.txt` fixture
also checks that the filename still selects plain text in combined lookup.

[OpenUSD writer]: https://github.com/PixarAnimationStudios/OpenUSD/blob/dev/pxr/usd/sdf/usdaFileFormat.cpp

The Crate fixtures contain a synthetic bootstrap header, without the table
of contents or scene data. The negative changes the last identifier byte.

```sh
python3 - <<'PY'
from pathlib import Path
from struct import pack
from zipfile import ZipFile, ZipInfo

scene = b'#usda 1.0\n\ndef Xform "Example"\n{\n}\n'
Path('registered-scene.usda').write_bytes(scene)
Path('registered-scene.usd').write_bytes(scene)
entry = ZipInfo('scene.usda', (2020, 1, 1, 0, 0, 0))
entry.create_system = 3
entry.extra = pack('<HH20x', 0x1986, 20)
with ZipFile('registered-scene.usdz', 'w') as archive:
    archive.writestr(entry, scene)

header = pack('<8s8sQ64x', b'PXR-USDC', bytes((0, 9, 0)), 88)
Path('registered-crate.usdc').write_bytes(header)
Path('registered-crate.usd').write_bytes(header)
Path('registered-not-crate.bin').write_bytes(header[:7] + b'X' + header[8:])
PY
```

References:
https://www.iana.org/assignments/media-types/model/vnd.usda
https://www.iana.org/assignments/media-types/model/vnd.usdz+zip
https://openusd.org/release/spec_usdz.html
https://openusd.org/release/glossary.html#crate-file-format
https://github.com/PixarAnimationStudios/OpenUSD/blob/release/pxr/usd/sdf/crateFile.h
