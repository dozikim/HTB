# Secret Kickoff — 100 points

![Points](https://img.shields.io/badge/Points-100-orange)
![Category](https://img.shields.io/badge/Category-Crypto%20%2F%20Custom%20cipher-blue)

## Flag

```
HQ11{d0f5293a0fef0a8269eaa4bf65c72643}
```

## Overview

Two friends hide a meeting plan in a mailbox file with a "custom cipher": decimals that are really alphabet positions, plus a Caesar shift keyed by a stray letter in a signature. The decoded words are the message — not the flag.

## Approach

1. Open `secret-kickoff.mbox` (1,567 bytes): three emails between Aarav and Vivaan. The first is quoted-printable (cosmetic only); the third holds the ciphertext and a stray `-G` signature.
2. Convert the 27 decimals: each is a multiple of 1/26 (0.038 ≈ 1/26 … 1.000 = 26/26). Multiply by 26 → alphabet positions A=1…Z=26:
   ```
   9 25 16 14 15 1 20 8 25 22 22 21 10 22 21 16 13 12 25 22 2 26 11 2 21 12 26
   ```
   As letters: `IYPNOATHYVVUJVUPMLYVBZKBULZ` — gibberish, so another layer is needed.
3. Use the key: G is the 7th letter, so Caesar-shift by 7 (subtract 7, wrap around).
4. Confirm: of all 26 shifts, only shift 7 gives readable English:
   ```
   BRIGHTMAROONCONIFEROUSDUNES
   ```
   i.e. **BRIGHT MAROON CONIFEROUS DUNES**.

## Note — decoded text vs flag

The decode gives `BRIGHT MAROON CONIFEROUS DUNES`. That is the decoded meeting message. It is **not** the flag — the submitted flag is the one in the Flag section above.

## Root cause

A "custom cipher" was just two textbook layers: fractions of 1/26 encoding alphabet positions, then a Caesar shift keyed by the sign-off letter G (= 7). The giveaway was the stray `-G` in a signature that didn't match the sender's name.

## Screenshots

![Secret Kickoff — the mailbox file](assets/screenshot-1.png)

![Secret Kickoff — decimals to letters](assets/screenshot-2.png)

![Secret Kickoff — Caesar shift 7 gives readable English](assets/screenshot-3.png)
