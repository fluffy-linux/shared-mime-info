# Esri spatially-enabled SQLite detection

These synthetic empty SQLite databases test the documented Esri application ID,
not the presence of any spatial tables or extensions. They contain no
third-party data. Generate them with Python's standard library:

```python
from pathlib import Path
import sqlite3

with sqlite3.connect("esri-spatial-database") as connection:
    connection.execute("PRAGMA page_size=512")
    connection.execute("PRAGMA application_id=0x45737269")
data = Path("esri-spatial-database").read_bytes()
for filename, contents in {
    "esri-spatial-database.sqlite": data,
    "esri-spatial-database.sqlite3": data,
    "esri-spatial-invalid-header": bytes(16) + data[16:],
    "esri-spatial-invalid-terminator": data[:15] + b"X" + data[16:],
    "esri-spatial-wrong-offset": data[:60] + data[68:72] + data[64:68] + bytes(4) + data[72:],
    "esri-spatial-wrong-endian": data[:68] + data[68:72][::-1] + data[72:],
}.items():
    Path(filename).write_bytes(contents)
for filename, application_id in (("esri-spatial-unknown-id", 0x12345678),
                                 ("esri-spatial-plain-sqlite", 0)):
    with sqlite3.connect(filename) as connection:
        connection.execute("PRAGMA page_size=512")
        connection.execute(f"PRAGMA application_id={application_id}")
```

The MIME name `application/x-esri-spatially-enabled-db` is defined by Apache
Tika. The SQLite application ID `0x45737269` is ASCII `Esri`. The `.sqlite`
and `.sqlite3` copies check that both shared suffixes fall back to SQLite3
by name and resolve to Esri when their contents are available. The rule
does not identify arbitrary SpatiaLite databases, GeoPackages, or all Esri
geodatabases.

References:

- https://github.com/apache/tika/blob/4.2.0/tika-core/src/main/resources/org/apache/tika/mime/tika-mimetypes.xml#L5381-L5388
- https://www.sqlite.org/src/doc/trunk/magic.txt
- https://www.sqlite.org/fileformat.html#application_id
- https://pro.arcgis.com/en/pro-app/latest/tool-reference/data-management/create-sqlite-database.htm
# Working directory

Run generation commands from `tests/mime-detection/`, not this directory.
