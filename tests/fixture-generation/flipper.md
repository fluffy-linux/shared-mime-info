# Flipper Zero detection fixtures

Run the following commands in an empty scratch directory. The outputs are
synthetic and contain no captured signals or credentials.

```sh
printf '\011\000\000\000\010\000\000\000\001\000\000\000\201' > sprite.fxbm
printf '%s\r\n' 'Filetype: Flipper SubGhz RAW File' 'Version: 1' > flipper-raw.sub
printf '%s\r\n' 'Filetype: IR signals file' 'Version: 1' > flipper-infrared-crlf
```

`sprite.fxbm` contains three little-endian 32-bit integers: the number of
remaining bytes (9), the width (8), and the height (1). The last byte (`0x81`)
is the single row of pixels. See the [FXBM writer][writer] for the layout.

Both header fixtures end each line with CRLF on purpose. The infrared fixture
also has no extension so the file is recognized by its header alone.

[writer]: https://github.com/flipperdevices/flipperzero-game-engine/blob/8946381a4f50b0130c32dc4c26856a3bf87f6f95/scripts/sprite_builder.py
