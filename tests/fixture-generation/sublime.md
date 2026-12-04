# Sublime Text package

`example.sublime-package` is a [Sublime Text package](https://www.sublimetext.com/docs/packages.html)
containing a single settings file at the archive root. The suffix identifies
the package. Its bytes alone identify a ZIP archive.

Run with Python 3 in an empty directory. The fixed timestamp and stored
member make the output independent of the clock and compression library.

```sh
python3 - <<'PY'
from zipfile import ZipFile, ZipInfo

entry = ZipInfo('Example.sublime-settings', (2020, 1, 1, 0, 0, 0))
entry.create_system = 3
entry.external_attr = 0o100644 << 16
with ZipFile('example.sublime-package', 'w') as package:
    package.writestr(entry, b'{"word_wrap": true}\n')
PY
```
