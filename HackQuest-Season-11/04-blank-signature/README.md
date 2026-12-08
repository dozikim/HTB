# Blank Signature — 100 points

![Points](https://img.shields.io/badge/Points-100-orange)
![Category](https://img.shields.io/badge/Category-Web%20%2F%20JWT-blue)

## Flag

```
HQ11{8051e66c0f6ec7af0ad4b1079e2ff21e}
```

## Overview

A login page that leaks its own credentials in client-side JavaScript, and a JWT whose signature is never properly verified — change `role` from `user` to `admin` and the app lets you in as an administrator.

## Approach

1. Open the login page at `http://challenge.tcshackquest.com:14559` and watch the DevTools console while submitting random credentials.
2. The console leaks the valid credentials (the console messages themselves are not reproduced in the source):
   ```
   Username: cyberpunk
   Password: edgerunners
   ```
3. Log in and capture the JWT from the auth cookie:
   ```
   eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VybmFtZSI6ImN5YmVycHVuayIsInJvbGUiOiJ1c2VyIiwiaWF0IjoxNzk2NDUyNzk1LCJleHAiOjE3OTY0NTI4NTV9.NHONqW-1p1YXeH2UR_3QRhCUYYFH4v7b6j6UoH3flv8
   ```
   Decoded payload: `{"username": "cyberpunk", "role": "user", "iat": 1796452795, "exp": 1796452855}`
4. Modify the JWT cookie, changing `"role": "user"` to `"role": "admin"`, and reload. The app accepts the tampered token — its signature is not enforced.
5. The admin view returns the flag above. *(The source ends at the refresh, so nothing is claimed about what the admin page displayed beyond the flag.)*

## Root cause

Two failures stacked: credentials leaked through client-side JavaScript, and the JWT signature was not verified, so a tampered payload was accepted. A JWT is only as trustworthy as its signature check — without it, `role` is a field the user fills in for themselves.

## Screenshots

![Blank Signature — login page](assets/screenshot-1.png)

![Blank Signature — console hints](assets/screenshot-2.png)

![Blank Signature — captured JWT](assets/screenshot-3.png)

![Blank Signature — role changed to admin](assets/screenshot-4.png)
