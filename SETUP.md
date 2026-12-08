# Setting up aeni.dev (one time, by the owner)

Plain static files served by GitHub Pages from the `main` branch root. No build step. The domain is registered at
Cloudflare. Replace `<user>` with the GitHub account name throughout.

## 1. GitHub repository and Pages

1. Commit, then create the public repository and push (free Pages needs a public repo):

       git -C ~/dev/aeni.dev add -A && git -C ~/dev/aeni.dev commit -m "aeni.dev: front page, Aenihub page and privacy policy"
       gh repo create aeni.dev --public --source ~/dev/aeni.dev --push

2. Repository, Settings, Pages: Source "Deploy from a branch", branch `main`, folder `/ (root)`.
3. Custom domain: `aeni.dev` (the `CNAME` file in the repo already says so). Leave Enforce HTTPS for step 4.

## 2. Cloudflare DNS (dash.cloudflare.com, aeni.dev, DNS, Records)

Every record below with Proxy status **DNS only** (grey cloud), so GitHub can see the domain and issue its certificate.

| Type  | Name  | Content              |
|-------|-------|----------------------|
| A     | `@`   | `185.199.108.153`    |
| A     | `@`   | `185.199.109.153`    |
| A     | `@`   | `185.199.110.153`    |
| A     | `@`   | `185.199.111.153`    |
| CNAME | `www` | `<user>.github.io`   |

Remove any parking or placeholder records Cloudflare added for the apex or `www`.

## 3. Verify the domain with GitHub (stops anyone else claiming it for Pages)

GitHub, your account Settings (not the repo's), Pages, Add a domain: `aeni.dev`. GitHub shows a TXT record
(name like `_github-pages-challenge-<user>`, a random value). Add it in Cloudflare as a TXT record, DNS only, then
press Verify in GitHub.

## 4. HTTPS

`.dev` is on the HSTS preload list, so browsers only open it over HTTPS. Once the DNS check in the repo's Pages
settings turns green and the certificate is issued (minutes to an hour), tick **Enforce HTTPS**. Then check that
https://aeni.dev/, https://aeni.dev/aenihub/ and https://aeni.dev/aenihub/privacy/ load.

## 5. Google Search Console (proves to Google you own the domain)

1. search.google.com/search-console, Add property, **Domain** property: `aeni.dev`. Sign in with the same Google
   account that owns the Aenihub Google Cloud project.
2. Google shows a TXT record (`google-site-verification=...`). Add it in Cloudflare: Type TXT, Name `@`, the value as
   given. Press Verify in Search Console (it can take a few minutes).

## 6. Then, in Google Cloud Console (the owner, separately)

Branding: homepage `https://aeni.dev/aenihub/`, privacy policy `https://aeni.dev/aenihub/privacy/`, authorized
domain `aeni.dev`. Scope justifications, demo video, and submitting in Verification Center follow from there.

## Rules for this site

No tracking, no cookies, no third-party scripts or fonts, no emojis, no personal data beyond the public contact address.
