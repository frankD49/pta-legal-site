# PTA public legal site

Static pages served by GitHub Pages. These satisfy the Google Play / App Store
requirements for the account-deletion URL and privacy policy URL, and back the
in-app legal links loaded from `legal_documents.public_path`.

The site is currently published at `https://frankd49.github.io/<repo>/`
(no custom domain — `precioustotsacademy.com` has lapsed; a `CNAME` file must
only be re-added after the domain is restored and its DNS points at GitHub,
otherwise the github.io URL redirects to the dead domain).

## Contents

| File | Public URL | Declared in |
|---|---|---|
| `delete-account.html` | `https://frankd49.github.io/<repo>/delete-account.html` | Play Console → Data safety → account deletion URL; App Store Connect |
| `privacy.html` | `https://frankd49.github.io/<repo>/privacy.html` | Play Console store listing privacy policy URL; in-app legal menu |
| `terms.html` | `https://frankd49.github.io/<repo>/terms.html` | in-app legal menu |
| `community-guidelines.html` | `https://frankd49.github.io/<repo>/community-guidelines.html` | in-app legal menu |
| `reset-password.html` | `https://frankd49.github.io/<repo>/reset-password.html` | Supabase auth redirect target |

## Deploy

1. Create a public GitHub repo (e.g. `pta-legal-site`), then from this folder:
   `git remote add origin https://github.com/frankD49/<repo>.git && git push -u origin main`
2. Repo → Settings → Pages → Source: **Deploy from a branch** → `main` / root.
3. Wait ~1 minute, then verify each page returns 200:
   `curl -I https://frankd49.github.io/<repo>/delete-account.html`
4. Update Play Console (Data safety deletion URL + store listing privacy policy
   URL) and App Store Connect with the URLs above, then resubmit.
5. Point `legal_documents.public_path` at the new URLs via the pending migration
   `202612110001_legal_documents_github_pages_urls.sql` (update its URLs to the
   real repo path first), and update Supabase → Authentication → URL
   Configuration if password-reset emails reference the old domain.

## Optional: custom domain later

Only after `precioustotsacademy.com` is restored at Name.com:

- Add a `CNAME` file containing `precioustotsacademy.com` (or set the domain in
  Pages settings), and create `A` records for `@` → `185.199.108.153`,
  `185.199.109.153`, `185.199.110.153`, `185.199.111.153`.
- Subdomain forwarding (Name.com URL forwarding) can redirect the old declared
  subdomains (`delete-account.`, `privacy.`, `terms.`, `guidelines.`) to the
  matching paths.
