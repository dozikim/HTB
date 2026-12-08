# Cipher Spice — 300 points

![Points](https://img.shields.io/badge/Points-300-orange)
![Category](https://img.shields.io/badge/Category-Reverse%20engineering-blue)

## Flag

```
HQ11{7b2ad9e2d864ac69301593a9a786776f}
```

## Overview

An unstripped ELF binary that transforms the input with one XOR and a one-bit rotate, then compares it against 38 hidden bytes. Reverse the transform and the flag falls out.

## Approach

1. Unpack and run it:
   ```bash
   unzip Cipher_Spice-1eF2c851a7.zip
   file cipherspice_1eF2c851a7
   chmod +x cipherspice_1eF2c851a7
   ```
2. Read strings and symbols — the binary isn't stripped, so `TARGET_BYTES`, `spice_cipher` and `rotate_left` are visible:
   ```bash
   strings cipherspice_1eF2c851a7 | less
   nm cipherspice_1eF2c851a7 | grep -i -E "target|cipher|rotate"
   ```
3. Disassemble: `spice_cipher` does `xor eax, 0x69`, then `rotate_left` by 1; `main` loops `0x26` (38) times comparing against `TARGET_BYTES`. Input must be exactly 38 bytes.
   ```bash
   objdump -d -M intel cipherspice_1eF2c851a7 | less
   ```
4. Dump the hidden bytes at file offset `0x2020`:
   ```bash
   xxd -s 0x2020 -l 38 cipherspice_1eF2c851a7
   ```
5. Reverse it — the program does `out = rotl8(in ^ 0x69, 1)`, so rotate right by 1, then XOR `0x69`:
   ```bash
   python3 - <<'EOF'
   d = open('cipherspice_1eF2c851a7','rb').read()[0x2020:0x2020+38]
   flag = bytes((((t >> 1) | (t << 7)) & 0xff) ^ 0x69 for t in d)
   print(flag.decode())
   EOF
   ```
6. Verify: `echo '<flag>' | ./cipherspice_1eF2c851a7` → `[+] Correct flag.`

## Root cause

The whole cipher was two operations — XOR `0x69`, rotate left 1 — on a 38-byte target sitting in the binary in plain sight. The unstripped symbols gave the game away before disassembly started; reversing a transform is just running it backwards.

## Screenshots

![Cipher Spice — strings and symbols](assets/screenshot-1.png)

![Cipher Spice — reversing the transform](assets/screenshot-2.png)
