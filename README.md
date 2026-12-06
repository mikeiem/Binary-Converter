# Binary Converter

Convert text to and from **8-bit binary, 16-bit binary and hex**, plus many other formats programmers use every day: number bases, bitwise operations, hashes, a character inspector and an ASCII table.

**▶ Live app: https://mikeiem.github.io/Binary-Converter/**

It's one self-contained `index.html` file (HTML, CSS and JavaScript together), with nothing to install and no build step. Open the live link, or download the file and double-click it. Everything runs in your browser; nothing is uploaded.

## Features

- **The original six conversions**, in the original yellow-on-black style: text ⇄ 8-bit binary (UTF-8 bytes), text ⇄ 16-bit binary (UTF-16 code units), text ⇄ hex. Hex input accepts `48 65`, `4865`, `0x48,0x65`, `\x48` and `%48`.
- **Read from File / Write To File**, like the desktop app: open a local text file into the input box (or drop it on either box), and download each result as a `.txt` file.
- **More formats:** octal, decimal bytes, Unicode code points (U+), Base64, Base64URL, URL encoding, HTML entities, JSON string, `\u` escapes, ROT13, ROT47 and Morse code, each both ways.
- **Number bases:** convert a whole number between any bases from 2 to 36, with `0x` / `0b` / `0o` prefixes detected, two's complement for negatives, IEEE-754 bits for decimals, widths from 8 to 128 bits, and clickable bits.
- **Bitwise:** AND, OR, XOR, NOT, shifts and rotates on two values at 8 to 64 bits, shown in binary, hex, unsigned and signed.
- **Hashes:** CRC-32, SHA-1, SHA-256, SHA-384 and SHA-512 of either box or a file.
- **Character inspector:** every character with its code point, UTF-8 bytes and UTF-16 code units (emoji and surrogate pairs included).
- **ASCII table:** 0–127, with an optional Latin-1 extension to 255. Click a row to insert the character.

## Controls

| Key | Action |
|---|---|
| `Alt`+`1` / `Alt`+`2` | Text → 8-bit binary / 8-bit binary → text |
| `Alt`+`3` / `Alt`+`4` | Text → 16-bit binary / 16-bit binary → text |
| `Alt`+`5` / `Alt`+`6` | Text → hex / hex → text |
| `Alt`+`O` | Read from file |
| `Alt`+`W` | Turn Write To File on or off |
| `Ctrl`+`Enter` / `Ctrl`+`Shift`+`Enter` | Encode / decode with the format chosen under *More formats* |
| `Alt`+`S` | Swap input and output |
| `Alt`+`C` | Copy output |
| `Alt`+`L` | Clear both boxes |
| `?` or `F1` | Help |
| `Esc` | Close help |

## About

This is a browser version of my **VB.NET** Windows Forms app *Convert Text to Binary*, with extra tools added for programmers.

## License

[MIT](LICENSE)
