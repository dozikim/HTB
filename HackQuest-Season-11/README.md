# TCS HackQuest Season 11 — Round 1 Writeups

![TCS HackQuest Season 11](assets/hackquest-11.png)

![Season 11](https://img.shields.io/badge/HackQuest-Season%2011-blue)
![Round 1](https://img.shields.io/badge/Round%201-Online%20CTF-green)
![Challenges](https://img.shields.io/badge/Challenges-10%20solved-brightgreen)
![Points](https://img.shields.io/badge/Points-2100-orange)
![Date](https://img.shields.io/badge/Date-5%20Dec%202026-lightgrey)

Post-contest writeups for the six-hour online CTF on **5 December 2026, 10:00–16:00 IST** — crypto, web, forensics, DFIR, reverse engineering and steganography.

## Score

### 10 / 10 solved — 2100 points

| # | Challenge | Category | Points | Writeup |
| --- | --- | --- | --- | --- |
| 1 | Identity Leak | Crypto / X.509 | 100 | [01-identity-leak](01-identity-leak/) |
| 2 | Click Bait | ClickFix / XOR | 100 | [02-click-bait](02-click-bait/) |
| 3 | Spin Your Luck | Web / Client-trusted logic | 100 | [03-spin-your-luck](03-spin-your-luck/) |
| 4 | Blank Signature | Web / JWT | 100 | [04-blank-signature](04-blank-signature/) |
| 5 | The Forgotten Agent | DFIR / AI agent | 500 | [05-the-forgotten-agent](05-the-forgotten-agent/) |
| 6 | Murphy's Echoes | Forensics / PCAP | 300 | [06-murphys-echoes](06-murphys-echoes/) |
| 7 | Secret Kickoff | Crypto / Custom cipher | 100 | [07-secret-kickoff](07-secret-kickoff/) |
| 8 | Ink Doesn't Lie | Crypto / XOR + JWT | 400 | [08-ink-doesnt-lie](08-ink-doesnt-lie/) |
| 9 | Cipher Spice | Reverse engineering | 300 | [09-cipher-spice](09-cipher-spice/) |
| 10 | Built Different | Stego / JPEG | 100 | [10-built-different](10-built-different/) |
| | **Total** | | **2100** | |

## How to read

Each folder is a self-contained writeup: flag, step-by-step approach, root cause, and screenshots. Start with the 500-point DFIR chain in [The Forgotten Agent](05-the-forgotten-agent/), or the short jackpot bypass in [Spin Your Luck](03-spin-your-luck/).

## Structure

```
├── README.md
├── assets/hackquest-11.png
├── 01-identity-leak/ … 10-built-different/
│   ├── README.md
│   └── assets/screenshot-*.png
```

## Notes

Transcribed from the submitted Round 1 report. Click Bait appeared twice in the report and is published once; the report's Table 11 mislabels Built Different as "Secret Kickoff" — corrected here. Where the source text was truncated, only the step following directly from the data shown was completed, and it is flagged in that writeup.


<!-- quick badge check -->
