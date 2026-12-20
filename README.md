# Sentinel Commons website

Static site for sentinelcommons.com. Plain HTML and CSS, no build step. Hosted on GitHub Pages.

## Editing

Each page is its own `.html` file; shared styles are in `styles.css`. The header and footer are repeated in every page, so change them in all six files. Push to `main` and GitHub Pages redeploys in a minute or two.

The `.todo` style in `styles.css` (yellow highlight) can mark placeholder text while drafting; none is left on the live pages.

## Turning on GitHub Pages

1. Repo **Settings > Pages**: Source "Deploy from a branch", branch `main`, folder `/ (root)`.
2. Custom domain: `sentinelcommons.com` (the `CNAME` file already says this).
3. After DNS works, tick **Enforce HTTPS**.
4. Recommended: verify the domain in the **SentinelCommons organization** settings (**Settings > Pages > Add a domain**), so nobody else can claim it.

## DNS at Porkbun (sentinelcommons.com)

In Porkbun, **Domain Management > sentinelcommons.com > DNS**:

1. Delete the default parking records (the `ALIAS` and `CNAME` that point to `pixie.porkbun.com`).
2. Add these records:

| Type | Host | Answer |
| --- | --- | --- |
| A | (blank) | 185.199.108.153 |
| A | (blank) | 185.199.109.153 |
| A | (blank) | 185.199.110.153 |
| A | (blank) | 185.199.111.153 |
| AAAA | (blank) | 2606:50c0:8000::153 |
| AAAA | (blank) | 2606:50c0:8001::153 |
| AAAA | (blank) | 2606:50c0:8002::153 |
| AAAA | (blank) | 2606:50c0:8003::153 |
| CNAME | www | sentinelcommons.github.io |

Leave any `MX` or email-forwarding records alone, so admin@sentinelcommons.com keeps working.

DNS usually takes minutes, sometimes a few hours. The HTTPS certificate can take up to a day after that.

Source for the addresses: [GitHub Docs, managing a custom domain](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/managing-a-custom-domain-for-your-github-pages-site).

## sentinelcommons.org

In Porkbun, use **URL Forwarding** on sentinelcommons.org to send it (permanent 301, include path) to `https://sentinelcommons.com`.

## License

Site text copyright 2026 Darren Doherty. Change to Sentinel Commons LLC once the IP assignment is signed.
