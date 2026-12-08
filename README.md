# bonbinaries.com

Static site for [BonBinaries](https://bonbinaries.com/), hosted on GitHub Pages.

- `/` — studio landing page
- `/aunt-glorias-solitaire/` — app page
- `/aunt-glorias-solitaire/privacy/` — privacy policy for Google Play (HTML generated from `AuntGloriasSolitaire2/store/privacy-policy.md` via `store/publish_privacy.py`)

This replaced a 2010 JSP splash site that belonged to Bon Binaries Inc. That company is not Bon Binaries, LLC. There is no server-side code.

Links are relative so the site works both on the GitHub project URL
(`https://<you>.github.io/bonbinaries.com/`) and on `https://bonbinaries.com/`
once DNS is pointed at Pages.

## Push to GitHub Pages

1. Create a GitHub repository. A repo named `bonbinaries.com` is the usual choice.
2. Push this directory:

   ```
   git remote add origin git@github.com:<you>/bonbinaries.com.git
   git branch -M main
   git push -u origin main
   ```

3. In the repo: **Settings → Pages**
   - Source: **Deploy from a branch**
   - Branch: `main` / `/ (root)`
   - Custom domain: `bonbinaries.com`
   - Wait for the certificate, then enable **Enforce HTTPS**

`CNAME` in this repo already contains `bonbinaries.com`.

## DNS at the registrar

Until these records exist, GitHub will redirect to `bonbinaries.com` and the site will look down. Add them, then give DNS a little time.

**Apex (`bonbinaries.com`)** — A records:

| Type | Name | Value |
|---|---|---|
| A | `@` | `185.199.108.153` |
| A | `@` | `185.199.109.153` |
| A | `@` | `185.199.110.153` |
| A | `@` | `185.199.111.153` |

Optional IPv6, AAAA:

`2606:50c0:8000::153`, `2606:50c0:8001::153`, `2606:50c0:8002::153`, `2606:50c0:8003::153`

**www** — CNAME `www` → `<you>.github.io`

If you want to preview on `https://<you>.github.io/bonbinaries.com/` before DNS, temporarily remove the `CNAME` file, push, test, then restore `CNAME` and add DNS.

## Play Store URL

Use this as the app privacy policy:

`https://bonbinaries.com/aunt-glorias-solitaire/privacy/`

Contact on the site is `info@bonbinaries.com` (carried over from the 2010 site). Change the mailto links if that mailbox is no longer yours.
