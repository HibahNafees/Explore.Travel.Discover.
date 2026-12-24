# PLAN — deploy travel site on devbox

## Status (2026-12-24)
- Live: https://travel.66-135-1-187.sslip.io (owner confirmed it opens, T-184 closed). Open tickets: none.
- Contact-form email works (T-181): Gmail SMTP as waypassed.help@gmail.com, app password in vault row `travel-smtp`.
- Next: only if wanted, add the same SMTP settings to the Vercel copy's environment variables (it sends no email now).

## Decisions / notes
- **Host:** `travel.66-135-1-187.sslip.io` — same pattern as halloween / qr-wifi / transcripts
  (own sslip.io subdomain, own nginx site file, own Let's Encrypt cert via `certbot --nginx`).
- **Deploy dir:** `/var/www/travel-site`, a git clone of GitHub `main` (with LFS), because
  `/home/hibahnafees` is `drwxr-x---` (www-data can't traverse it) and CLAUDE.md says the deploy path
  for tracked files is commit → push → pull. Source of truth stays this repo.
- **Web root** = repo root (no `public/`). nginx serves only `/css /js /images` statically,
  sends everything else to `api/index.php`, and 404s `src/ views/ db/ bin/ vendor/` and dotfiles.
- **PHP:** shared `php8.3-fpm` pool (www-data). `pdo_mysql` from apt `php8.3-mysql`.
- **.env:** `www-data:www-data 600` (user asked for 600; php-fpm must read it, so owner is www-data).
  CLI scripts therefore run as `sudo -u www-data php bin/...`.
- **DB:** TiDB Cloud, TLS with the system CA bundle (`DB_SSL_CA` empty).

## Tasks
- [x] Install php8.3-mysql, reload php8.3-fpm (graceful reload; pdo_mysql loaded)
- [x] Clone to /var/www/travel-site (+ LFS, 5 real mp4s), `composer install --no-dev` @ 64b6cc1
- [x] .env from .env.example (+ APP_URL), www-data:www-data 600
- [x] `migrate.php --seed`: schema OK; DB already had 11 destinations (incl. tokyo) + 1 user, 0 admins
- [x] nginx site `/etc/nginx/sites-available/travel-site` + certbot cert (expires 2027-02-23),
      HTTP→HTTPS redirect. Only the new file changed; other site files' mtimes untouched.
      Logs: /var/log/nginx/travel-site.{access,error}.log (PHP stderr lands in the error log)
- [x] Test (all pass): / 200, /destinations 200, /destinations/tokyo 200, unknown slug 404,
      register→logout→login 303, booking on Tokyo → listed on /my-trips, bad CSRF 419,
      /admin anon→login, non-admin 403, admin: all 6 admin pages 200.
      Blocked: .env .git src views db bin vendor → 404; css/js/images + LFS mp4 → 200; all linked assets 200.
      HTTP→HTTPS 301, HSTS + Secure/HttpOnly session cookie.
      Throwaway `deploy-smoketest-*@example.com` user + its booking + session deleted afterwards.
- [x] Error log: only entries 00:31–00:34 (before .env / before password). Zero errors since DB connected.
- [x] Live: https://travel.66-135-1-187.sslip.io
- [x] Re-verified 2026-12-07: deploy @ 64b6cc1, .env values + 600, pdo_mysql, nginx -t OK; all routes/blocks as above; cert to 2027-02-23; error log empty.

## Follow-ups (not done)
- [x] Admin: buildsandbugs@gmail.com promoted 2026-12-07. (To add more admins: register on the site, then
  `cd /var/www/travel-site && sudo -u www-data php bin/make-admin.php you@example.com`)
- [x] SMTP (T-181, 2026-12-23): Gmail `smtp.gmail.com:587` TLS, user/from `waypassed.help@gmail.com`, name "Explore Travel";
  app password in vault row `travel-smtp`, copied into the live `.env` (backup `.env.bak-T181`). The only mail the site
  sends is the contact form, to CONTACT_TO (= the same Gmail), with the visitor as Reply-To. Test send passed.
  The Vercel copy needs the same env vars to send mail (not done; owner's call).
- Vercel deploy https://explore-travel-discover.vercel.app shares the SAME TiDB database (confirmed 2026-12-07, T-182 closed): users, bookings and admin roles are common to both sites.
- [x] T-184 closed 2026-12-23: the owner can open the sslip.io URLs.
- Updating: commit+push here, then `cd /var/www/travel-site && git pull && composer install --no-dev`.
- [x] Registered in pm as `travel-site` (project 4). Tickets: T-181 SMTP, T-182 Vercel DB question, T-183 deploy run, T-184 reachability (all closed).
