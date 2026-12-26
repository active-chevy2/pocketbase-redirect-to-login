# PocketBase Redirect to Login

<a href="https://www.aihonestybadge.com" target="_blank" rel="noopener"><img src="https://www.aihonestybadge.com/badges/ai-generated-small.svg" alt="AI Generated" height="20"></a>

> This content has been generated with the assistance of AI. We kindly ask that anyone who feels uncomfortable with AI or its users to please refrain from engaging. Thank you for your understanding.

A minimal, single-file static page (`index.html`) for PocketBase's `pb_public` folder. Visiting the root URL (`/` or `/index.html`) redirects straight to `/_/` (the PocketBase login page) in the same tab.

## Files

- `index.html` — self-contained redirect page with inline CSS, inline JavaScript, an inline SVG favicon, a `<noscript>` fallback, and automatic light/dark theme support.
- `LICENSE` — WTFPL Version 2.
- `.gitignore` — ignores common OS, editor, and temporary files.
- `README.md` — this guide.

## How it works

- Runs only when opened over `http:` or `https:` at `/` or `/index.html`.
- Calls `location.replace("/_/")` so the redirect happens in the same tab without adding the redirect page to browser history.
- Includes a `<noscript>` meta-refresh and a manual **Open PocketBase Login** link as fallbacks if JavaScript is disabled.
- Leaves other paths alone to avoid redirect loops.
- Uses `prefers-color-scheme` to follow the browser's light or dark theme.

## Setup in `pb_public`

1. Move into your empty PocketBase `pb_public` directory.
2. Clone this repository directly into the current directory (note the trailing dot `.`):

```bash
git clone [https://github.com/active-chevy2/pocketbase-redirect-to-login.git](https://github.com/active-chevy2/pocketbase-redirect-to-login.git) .
```

3. Pull future updates with:

```bash
git pull
```

*(Do not put a trailing dot after `git pull` — `git pull .` pulls from your local directory instead of GitHub.)*

4. Visit your PocketBase root URL (for example `https://pb.example.com/`). It should redirect immediately to `/_/`.

## Security check: hide `.git`

Cloning directly into `pb_public` places a hidden `.git/` directory inside your web root. After setup, open `https://pb.example.com/.git/HEAD` in a browser to confirm it returns `403` or `404`.

If it is accessible, block `/.git` in your reverse proxy:

**Nginx**

```nginx
location ~ /\.git {
    return 404;
}
```

**Caddy**

```caddyfile
@git path /.git /.git/*
respond @git 404
```

Alternatively, clone the repository into a separate folder and copy only `index.html` into `pb_public`.

## Customise

No build step or Docker container is needed. To adjust the page, edit `index.html`:

- **Target path:** Update `location.replace("/_/")`, `<meta http-equiv="refresh" content="0; url=/_/" />`, and `<a href="/_/">`.
- **Favicon:** Replace the inline `data:image/svg+xml` value in `<link rel="icon">`.

## Licence

Released under the [WTFPL Version 2](LICENSE).
