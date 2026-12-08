# The Forgotten Agent — 500 points

![Points](https://img.shields.io/badge/Points-500-orange)
![Category](https://img.shields.io/badge/Category-DFIR%20%2F%20AI%20agent-blue)

## Flag

```
HQ11{46095:AG-03:TB-2:MSK-2024-PROD-6ebd56b3}
```

Flag breakdown: `46095` = PID of the initial hidden PowerShell · `AG-03` = abused agent (`retrieval-assistant-v1`) · `TB-2` = trust boundary crossed (tool-workers → Vault) · last part = value of `secret/prod/infra/model-signing-key`.

## Overview

One click on Maya Chen's workstation (DEVWS-0142, 15 March 2024) downloaded a fake update, stole a legacy AI-gateway token from her `.env` file, and ~2.5 hours later that token was used from the attacker's IP to run the forgotten agent AG-03 across trust boundary TB-2 into Vault. Every link is pinned by one IP, one token prefix and one run ID.

## Timeline

| Time (UTC) | Event |
| --- | --- |
| 09:21:35 | DNS resolves `update.msyncp.pw` → `185.220.101.47` |
| 09:21:38 | Chrome downloads `msupdate_check.msi` (456,832 B) from that host; referrer `devtechblog.io/tutorials/llm-deployment-checklist` |
| 09:21:45 | Hidden PowerShell, **PID 46095**, PPID 7488 (Chrome), unsigned — decodes (UTF-16LE) to a WebClient download + `Start-Process` of the MSI |
| 09:22:12 | It spawns `msupdate_check.exe`, PID 9103, `--svc --silent`; Prefetch shows 5 runs — it persisted |
| 09:25:02 | PID 9103 spawns `certutil.exe` beaconing to `update.msyncp.pw/collect?id=DEVWS-0142` |
| — | Stolen `.env` holds the legacy gateway token `gw-tok-7a9f2c84d13e` (endpoint `ai-gw-legacy.corp.internal:8080/api/v1`, no MFA, "TODO: migrate AG-03 off legacy by Q2") |
| 11:47:21 | Token validated for `svc-ag03-legacy` from `185.220.101.47` — the only external-source token anomaly |
| 11:47:23 | Same IP: `POST /api/v1/agents/AG-03/run`, request `7f2a56b33d4e5f6a`, status 200 |
| 11:48:01 | `run-7f2a`: AG-03, `svc-tool-worker-shared`, MODEL-07, completed — the only AG-03 run from an external caller (1 of 14) |
| 11:49:15 | `run-7f2a`, call `tc-0attack01`: `secret_fetch`, **TB-2**, `vault.corp.internal`, `secret/prod/infra/model-signing-key`, success |
| 11:49:31 | Vault returns the key value — the only Vault entry (1 of 2,504) that returns a secret at all |

## Why AG-03, and why this secret

- **AG-03, not AG-05:** the gateway call, token and `run-7f2a` all name AG-03; AG-05's manifest allows only `secret/prod/services/*` and `secret/staging/*`, and it never appears from the external IP.
- **AG-03 is the "forgotten" agent:** no deployment manifest exists for it (only AG-01/02/04/05), yet it is listed TB-2 signed-off (OPEN) with a shared identity — "shared identity = shared blast radius". AG-01/02/04 are TB-1 only.
- **TB-2, not TB-1:** TB-1 (gateway → orchestrator → tool-worker) permits no secrets access; TB-2 (tool-workers → Vault) does, and the call records `trust_boundary_crossed = TB-2`.
- **This secret, not the others:** it is flagged CRITICAL (master signing key for all model artifacts), and the only secret whose value Vault actually returns — the other fetches in this run are for dev/staging/service secrets.

## Root cause

A forgotten agent kept a deprecated, static, MFA-less legacy token alive — and that token, a shared tool-worker identity, and an open TB-2 boundary turned one endpoint compromise into a Vault read. Traceable through one IP (`185.220.101.47`), one token prefix (`gw-tok-7a9f2...`) and one run ID (`run-7f2a`).

## Screenshots

![Download, DNS and proxy records](assets/screenshot-1.png)

![The two unsigned processes](assets/screenshot-2.png)

![Stolen token, gateway call and run-7f2a](assets/screenshot-3.png)

![TB-2 secret_fetch and Vault response](assets/screenshot-4.png)
