# Built Different — 100 points

![Points](https://img.shields.io/badge/Points-100-orange)
![Category](https://img.shields.io/badge/Category-Stego%20%2F%20JPEG-blue)

## Flag

```
HQ11{4e791f1966f49430744d86892cf44361}
```

## Overview

A LEGO Sherlock Holmes bust that looks ordinary — until you notice the header lies about its own height. The JPEG declares 1432 rows, but the scan data holds more; patch the height, re-decode, and a line of red text appears below the bust.

> **Correction note:** the source report mislabels this challenge as "Secret Kickoff". Its archive is `Built_Different-5cBD18f19a.zip`, so it is published here under its correct title.

## Approach

1. Check the archive:
   ```bash
   unzip -l Built_Different-5cBD18f19a.zip
   # -> 5cBD18f19a.jpg (468,701 bytes)
   ```
2. Rule out the easy hiding places:
   ```bash
   file 5cBD18f19a.jpg
   strings -n 6 5cBD18f19a.jpg | tail -30
   binwalk 5cBD18f19a.jpg
   ```
   JPEG 1024×1432 with an odd Exif header (height=0), no appended text, no embedded files.
3. Parse the JPEG markers by hand: SOF0 declares height `0x0598` = 1432, and the file ends with a valid FFD9 (EOI) — but 468 KB of scan data is more than 1432 rows should need.
4. Form the hypothesis: a decoder stops at the declared SOF0 height, so extra rows may be encoded after it.
5. Patch the height and re-decode: real image data extends past row 1432, with non-flat rows up to about row 1543.
6. Inspect the hidden region: below the bust, on the blue background, red monospaced text reads `Secret:` followed by the flag above.

## Root cause

The image data was always there — the header just told every decoder to stop early. A JPEG's declared dimensions are metadata, not a limit on scan data, so a tampered SOF0 height hides whole rows in plain sight. When a file's size doesn't match its declared dimensions, parse the segments by hand.

## Screenshots

![Built Different — the LEGO Sherlock Holmes image](assets/screenshot-1.png)

![Built Different — file identification](assets/screenshot-2.png)

![Built Different — JPEG segment walk](assets/screenshot-3.png)

![Built Different — height patched, hidden rows appear](assets/screenshot-4.png)

![Built Different — hidden region](assets/screenshot-5.png)

![Built Different — the flag in red text](assets/screenshot-6.png)
