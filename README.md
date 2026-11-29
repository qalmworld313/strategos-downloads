# STRATEGOS — app downloads

Public mirror for the **STRATEGOS Android app** (APK only). The application source is kept in a
private repository; nothing here is source code.

## Latest: 0.1.2

**[Download strategos-0.1.2.apk](https://github.com/qalmworld313/strategos-downloads/releases/latest/download/strategos-0.1.2.apk)**

- Size: 1,595,660 bytes
- SHA-256: `e4629fd3983c9c2c7207e39e2761cc81b2682034d4ffe35caed12a9763a812c2`
- Signed with `CN=STRATEGOS Private Release` (RSA-4096), certificate SHA-256
  `e75de1f8b9b90a026cb6e059128dbfa79721092ce124f6e0c2e9dc7fac42d57f` — the same key as 0.1.1,
  so it installs as an update.

Verify before installing:

```bash
sha256sum strategos-0.1.2.apk
```

## After installing

The app is a client. It needs a STRATEGOS server on a computer you control:

1. On Windows, in the app folder: `py start_windows.py` — prints the address, `owner`, and a
   generated password.
2. Give the PC a public HTTPS address: `cloudflared.exe tunnel --url http://127.0.0.1:8000`.
3. In the app: **Settings → Server address** → paste the `https://…` address → Save → sign in.

Android blocks plain `http://` to a LAN address, so the tunnel step is not optional.
