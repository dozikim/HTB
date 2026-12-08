# Identity Leak — 100 points

![Points](https://img.shields.io/badge/Points-100-orange)
![Category](https://img.shields.io/badge/Category-Crypto%20%2F%20X.509-blue)

## Flag

```
HQ11{519f2daf7847183ae1809d31edf7a9d3}
```

## Overview

A flag hidden in a rarely-used X.509 extension field. The private key shipped alongside the certificate is a distraction.

## Approach

1. Extract both archive layers:
   ```bash
   unzip Identity_Leak-3DB24E2B56.zip
   unzip identity_leak_3DB24E2B56.zip
   # -> cert_3DB24E2B56.pem, key_3DB24E2B56.pem
   ```
2. Identify the files — the certificate is the document; the key is the decoy:
   ```bash
   head -1 cert_3DB24E2B56.pem  # -----BEGIN CERTIFICATE-----
   head -1 key_3DB24E2B56.pem   # -----BEGIN PRIVATE KEY-----
   ```
3. Dump the certificate. Subject and issuer are both `CN=auth.hackquest.local` (self-signed, ECDSA P-256, valid 2026-12-05 to 2027-12-05):
   ```bash
   openssl x509 -in cert_3DB24E2B56.pem -noout -text
   ```
4. Spot the hiding place in the X509v3 extensions — a Netscape Comment, a free-text field rarely present on real certificates:
   ```
   Netscape Comment:
   SFExMXs1MTlmMmRhZjc4NDcxODNhZTE4MDlkMzFlZGY3YTlkM30=
   ```
5. Recognise the encoding: alphanumeric with trailing `=` padding is Base64.
6. Decode it — the Base64 value above decodes to the flag in the Flag section. *(Source text was truncated at this step; this is the only direct completion of the data shown.)*
   ```bash
   echo 'SFExMXs1MTlmMmRhZjc4NDcxODNhZTE4MDlkMzFlZGY3YTlkM30=' | base64 -d
   ```

## Root cause

Data was hidden in a certificate extension most tooling never displays. Dump the whole structure — extensions, comments and metadata are classic hiding places, and the private key was there only to pull attention away from the certificate.

## Screenshots

![Identity Leak — certificate extensions with the Netscape Comment](assets/screenshot-1.png)
