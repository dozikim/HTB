# Ink Doesn't Lie — 400 points

![Points](https://img.shields.io/badge/Points-400-orange)
![Category](https://img.shields.io/badge/Category-Crypto%20%2F%20XOR%20%2B%20JWT-blue)

## Flag

```
HQ11{a6059966b36c257e5900a6fd69f8e4ba}
```

## Overview

A cache dump of sealed session records, all encrypted with a repeating-key XOR whose key is partly leaked in the dump itself. A known-plaintext crib recovers the full key, every record decrypts to a JWT, and only one genuine vault session carries the flag — the four forgeries fail their HMAC signatures.

## Approach

1. Inspect the archive:
   ```bash
   unzip -l Ink_Does_not_Lie-2B5fDCF555.zip
   # -> cache_export_2B5fDCF555.txt, 94 lines, 47 KEY: / VALUE: pairs
   ```
2. Understand the format: 45 keys are `session:<id>`, 1 is `keyring:jwt-hs256`, values are `seal:v1:<base64>`. One key, `keyring:seal`, is plaintext JSON: `{"cipher":"xor","key_hex":"f97d6b..."}` — XOR, key truncated to its first three bytes.
3. Spot the weakness: all ciphertexts start with the same bytes (`9c04214f...`). Identical plaintext prefixes + same key = identical ciphertext prefixes → repeating-key XOR.
4. Confirm with the leaked prefix: `9c ^ f9 = 65 'e'`, `04 ^ 7d = 79 'y'`, `21 ^ 6b = 4a 'J'` → `"eyJ"` — the start of base64 JSON, so the plaintexts are JWTs.
5. Recover the full 25-byte key with the known HS256 header crib `eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.`:
   ```
   f97d6b278de5c3f02671840f1d971800d7e828f489094858fa
   ```
6. Decrypt every record:
   ```python
   key = bytes.fromhex('f97d6b278de5c3f02671840f1d971800d7e828f489094858fa')
   plain = bytes(c ^ key[i % 25] for i, c in enumerate(base64.b64decode(b64)))
   ```
   Sessions decrypt to JWTs; `keyring:jwt-hs256` decrypts to a JWK whose `k` is the HMAC signing key.
7. Find the vault sessions (`"sub":"svc-vault"`): five match. Verify each HMAC-SHA256 signature over `header.payload` — 41 tokens are valid, 4 are forgeries (`78b5505f`, `8ca51dc2`, `9a08f1cd`, `009d87dd`) carrying `HQ!!{...}` decoys. The genuine vault session, `session:8fe1de15`, carries the flag above.

## Root cause

Repeating-key XOR leaks everything when the plaintext is predictable: identical prefixes gave identical ciphertext, a three-byte leak plus the known JWT header recovered all 25 key bytes. The final discriminator wasn't the flag-shaped string — it was the HMAC: the decoys looked right but failed signature verification.

## Screenshots

![Ink Doesn't Lie — cache export and key recovery](assets/screenshot-1.png)
