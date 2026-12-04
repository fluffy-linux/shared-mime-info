# draw.io detection fixtures

`drawio-declaration-crlf` tests a Windows line ending between the XML
declaration and the diagram. Run in an empty directory with Bash:

```bash
printf '%s\r\n' '<?xml version="1.0" encoding="UTF-8"?>' '<mxfile host="app.diagrams.net"><diagram name="Page-1"/></mxfile>' > drawio-declaration-crlf
```

From `tests/mime-detection`, run `cp test.png diagram.drawio.png`. The
identical PNG tests a different filename: the intermediate `.drawio`
must not override the final `.png`. The hand-written `diagram.drawio.svg`
also contains a literal diagram tag in CDATA, not at the document root.
