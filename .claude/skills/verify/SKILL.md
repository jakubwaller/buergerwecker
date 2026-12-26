---
name: verify
description: Check a Bürgerwecker change by running the web app locally with mail cut off and signing up like a visitor. Use before merging any change to the pages, the sign-up or the links in mails, not for docs or tests alone.
---

`pytest -m "not live"` and `ruff check .` say the code is consistent. This says the change works.

1. Start the web app from the repo root on a throwaway database. The web process sends mail itself (after a confirmation,
   and from the contact form), so two things cut it off: the dead proxy stops the provider APIs (set both spellings, lower
   case wins), and `unset` stops the SMTP fallback, which ignores proxies.

   ```bash
   (
     D=$(mktemp -d); PORT=8424; echo "$D"                   # pick a port nobody uses
     set -a; . ./.env.example
     DB_PATH=$D/app.db PUBLIC_BASE_URL=http://127.0.0.1:$PORT CATALOG_SYNC_ENABLED=0
     TOKEN_SECRET_PRIMARY=local ADMIN_TOKEN=local MAILJET_API_KEY=x MAILJET_API_SECRET=x DEVELOPER_EMAIL=dev@example.com
     https_proxy=http://127.0.0.1:9 http_proxy=http://127.0.0.1:9 no_proxy=127.0.0.1
     HTTPS_PROXY=$https_proxy HTTP_PROXY=$http_proxy NO_PROXY=$no_proxy
     set +a
     unset OPS_SMTP_HOST OPS_SMTP_PASSWORD
     python -c "import os; from app.db import connect, init_schema; init_schema(connect(os.environ['DB_PATH']))"
     exec gunicorn -w 1 -b 127.0.0.1:$PORT 'app.web:create_app()'
   )
   ```

   Run it in the background and wait for `Listening at:` in its log. If the port was taken, you would test someone else's
   server.

2. For a bug fix, reproduce the bug on `origin/main` first. A check that never failed proves nothing.
3. Walk the whole sign-up in a headless browser at 390 px and 1280 px: `/leipzig`, pick an Anliegen, sign up as
   `verify@example.com`, land on `?confirmed=pending`. No mail arrives, so make its links yourself (1 is the first
   subscription; `confirm`, `manage`, `renew` or `unsubscribe`):

   ```bash
   python -c "from app.tokens import sign; print(sign(1, 'confirm', primary='local', previous=''))"
   ```

   Open `/confirm/<token>`, then `/manage/<token>`, then `/unsubscribe/<token>`.
4. After confirming, the server log must show a `ProxyError` for the provider. An HTTP status such as 401 there means the
   request got out: stop the server and fix the proxy variables first.
5. Then try to break it: the same link twice, a changed token, no Anliegen chosen, `?lang=en`, an unknown city (404 with
   the picker), a sensitive service without its consent box.
6. Measure on every page you touched: `document.documentElement.scrollWidth <= innerWidth`, no console errors. Look at
   the phone screenshot once.
7. Stop the server by its pid and delete the directory it printed.

Never start `app.poller` for this: it queries the cities' real booking sites. Check scraper changes with the fixtures.

Report what you ran, what it showed, and what you could not check (real mail, push, the store app). Never write "tested"
for a step you skipped. If the app did not start, give the error instead.
