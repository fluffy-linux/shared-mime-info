# DXF detection fixtures

Run in an empty directory with Bash 5. The synthetic `dxf-binary-header`
contains the 22-byte sentinel shared by R12 and R2000 (compare the first
22 bytes of GDAL's `autotest/ogr/data/dxf/bin_dxf_r12.dxf`). `dxf-bad-sentinel`
inserts X before the final NUL; `dxf-header-lookalike` has only the printable line.

`dxf-ascii-header` reproduces the first six lines of a GDAL 3.13.4
`ogr2ogr -f DXF` point export. `dxf-commented` starts with group 999.
`dxf-entities` and `dxf-tables` omit HEADER and use unpadded and padded
codes respectively. `dxf-multiple-comments` puts the first section beyond
byte 80. `dxf-padded-crlf` uses single-space padding and Windows line endings.
`dxf-section-lookalike` matches because the section name is not validated.
The other controls test incorrect codes, reversed records and a lone HEADER.

```bash
printf 'AutoCAD Binary DXF\r\n\032\0' > dxf-binary-header
printf 'AutoCAD Binary DXF\r\n\032X\0' > dxf-bad-sentinel
printf 'AutoCAD Binary DXF\nThis is plain text.\n' > dxf-header-lookalike
printf '  0\nSECTION\n  2\nHEADER\n  9\n$ACADVER\n' > dxf-ascii-header
printf '999\nExample creator\n  0\nSECTION\n  2\nHEADER\n  0\nENDSEC\n  0\nEOF\n' > dxf-commented
printf '999\nExample drawing exported by a CAD editor\n999\nDrawing units: millimeters\n999\nModel space\n 0\nSECTION\n 2\nENTITIES\n 0\nENDSEC\n 0\nEOF\n' > dxf-multiple-comments
printf ' 0\r\nSECTION\r\n 2\r\nENTITIES\r\n 0\r\nENDSEC\r\n 0\r\nEOF\r\n' > dxf-padded-crlf
printf '0\nSECTION\n2\nENTITIES\n0\nENDSEC\n0\nEOF\n' > dxf-entities
printf '  0\nSECTION\n  2\nTABLES\n  0\nENDSEC\n  0\nEOF\n' > dxf-tables
printf '0\nSECTION\n2\nENTITIES-OTHER\n' > dxf-section-lookalike
printf '10\nSECTION\n12\nENTITIES\n' > dxf-wrong-code
printf '999\nExample creator\n2\nHEADER\n0\nSECTION\n' > dxf-swapped
printf 'some notes\nHEADER\nmore notes\n' > dxf-notes
```
