# Clixor Legal Pages (NAS hosting)

Static Privacy Policy + Terms of Use for App Store Connect.

## Files

| File | Purpose |
|------|---------|
| `index.html` | Single self-contained page (CSS inlined). This is the Privacy Policy URL. |

## Before you host

1. Open `index.html` and replace `support@clixor.app` with your real support email (search for `TODO`).
2. Optionally update the “Last updated” date.

## How to host on the NAS (for your friend)

Serve this folder as a normal static site over **HTTPS**.

### Example with nginx / Caddy

Point the site root at this folder so:

```text
https://YOUR-DOMAIN/privacy
```

or

```text
https://YOUR-DOMAIN/
```

resolves to `index.html`.

**Suggested App Store Connect URL (pick one once live):**

- `https://YOUR-DOMAIN/privacy` (if you place the file as `/privacy/index.html` or rewrite)
- `https://YOUR-DOMAIN/` (if this folder is the site root)

### Quick nginx snippet

```nginx
server {
    listen 443 ssl;
    server_name legal.yourdomain.com;   # or clustr-api / your public host

    root /path/to/ClixorLegal;
    index index.html;

    location / {
        try_files $uri $uri/ /index.html;
    }
}
```

### Quick Caddy snippet

```caddy
legal.yourdomain.com {
    root * /path/to/ClixorLegal
    file_server
}
```

### Folder layout options

**Option A — site root**

```text
/var/www/clixor-legal/
  index.html
```

URL: `https://legal.yourdomain.com/`

**Option B — /privacy path**

```text
/var/www/site/
  privacy/
    index.html    ← copy this project's index.html here
```

URL: `https://yourdomain.com/privacy`

## App Store Connect

Paste the **public HTTPS URL** into:

**App Store Connect → Your App → App Information → Privacy Policy URL**

Apple must be able to open it in a browser without login.

## Note

This page matches the in-app Terms & Privacy notice in Clixor. It is a simple static page — no backend or database required.
