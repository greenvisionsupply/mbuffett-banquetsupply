# M Buffet & Banquet Supply website

Static site, no build step: `index.html`, `img/`, `catalogue/`, `brand/` (stacked logo files).

## Deploy
- GitHub: push this folder to a repo.
- Cloudflare Pages: connect the repo, framework preset "None", empty build command, output directory `/`.
- Cloudflare Pages allows files up to 25 MiB. The catalogue PDF in `catalogue/` is a 22.6 MB web version (images reduced from the 52 MB original). To offer the full-quality file instead, host it elsewhere (Cloudflare R2, Google Drive) and change the catalogue links in `index.html` (search for `catalogue/M-Buffet`).

## Contact details used
- Email: info@mbuffett-banquetsupply.com
- Web: mbuffet-banquetsupply.com
These are copied from the catalogue, where the email domain is spelled "mbuffett" (double t) and the web address "mbuffet". Confirm which is right.

## To do before launch
- The enquiry form does not send anything yet: it builds an email to the address above. Connect it to a form service (Formspree, Web3Forms) or a Cloudflare Pages Function.
- Have the Thai and German text checked by native speakers.
