# wodhome.com

Landing page announcing that **wodhome.com** is for sale. It includes a working WOD timer (AMRAP, EMOM, Tabata) and supports English, Chinese and Japanese.

Single static file, no build step: `index.html`. The contact email and domain are set at the top of the script in `index.html`. The price ($2,999) appears in the HTML and in the `buyMsg` strings.

## Hosting on GitHub Pages

1. Push these files to the repository's `main` branch (`index.html`, `CNAME`, `README.md`).
2. In the repository, open **Settings → Pages**. Under *Build and deployment*, choose **Deploy from a branch**, branch `main`, folder `/ (root)`, and save.
3. Under *Custom domain*, `wodhome.com` should already appear (from the `CNAME` file). Save it if it does not.

## DNS at your domain registrar

Delete any existing A, AAAA or CNAME records for `@` and `www` (including parking or forwarding), then add:

| Type  | Host | Value                 |
|-------|------|-----------------------|
| A     | @    | 185.199.108.153       |
| A     | @    | 185.199.109.153       |
| A     | @    | 185.199.110.153       |
| A     | @    | 185.199.111.153       |
| AAAA  | @    | 2606:50c0:8000::153   |
| AAAA  | @    | 2606:50c0:8001::153   |
| AAAA  | @    | 2606:50c0:8002::153   |
| AAAA  | @    | 2606:50c0:8003::153   |
| CNAME | www  | liyudong2018.github.io |

DNS can take from a few minutes up to 24 hours. Once the domain check passes in **Settings → Pages**, tick **Enforce HTTPS**.

Recommended: verify the domain under your GitHub account (**Settings → Pages → Add a domain**) so nobody else can claim it on GitHub Pages.

Note: GitHub Pages on a free account requires a **public** repository.
