# Plan: move metaintellect.com from Hetzner/k3s to GitHub Pages

Date: 2026-12-21. Status: steps 1–6 done 2026-12-21 (Pages live on https://metaintellect.com, cert to 2027-03-21,
HTTPS enforced). Open: Proton test mail (user), step 7 cleanup, step 8 old DNS names.
Note: GitHub issued the cert only after the custom domain was removed and re-added once all dyna-ns anycast nodes
served the new zone (its first DNS check hit stale nodes and was not retried).

## Why

The Hetzner VPS (`46.224.236.202`, k3s, managed by the `k8s-lab` repo) is being shut down. The site is
plain Astro static output, so the nginx container + GHCR image + k8s rollout chain is no longer needed.
GitHub Pages is free, gives HTTPS on a custom domain, and was the host before the VPS.

## Facts (checked 2026-12-21)

- Repo: `metaintellect/metaintellect.com` (**public**, default branch `master`). Local checkout: `~/src2/metaintellect-site`.
  Public matters: Pages on a free personal/org account needs a public repo.
- Stack: Astro 7 + Tailwind 4, `npm run build` -> `dist/`. No `site`/`base` set in `astro.config.mjs`.
- Current deploy (to remove): `Dockerfile` (node build -> nginx), `.github/workflows/build.yml` (push image to GHCR,
  then SSH to the VPS as `deploy` and `kubectl rollout restart`).
- Current DNS: apex `metaintellect.com` A and `www` both -> `46.224.236.202`. Nameservers: `ns1/ns2.dyna-ns.net`.
- **Email is on Proton Mail**: apex has MX `mail.protonmail.ch` (prio 10), a `protonmail-verification` TXT, an SPF TXT
  (`include:_spf.protonmail.ch`), and DKIM CNAMEs (`protonmail*._domainkey`). **Do not touch these records.**
  Before editing DNS, export or screenshot the full record list at the DNS provider.
- Already gone from the VPS: n8n, nn, wger, monitoring. `nn.` and `n8n.` DNS records can be deleted after the site works.

## Steps

1. **Workflow.** Replace `build.yml` with a Pages workflow (trigger: push to `master` + `workflow_dispatch`):
   `actions/checkout` -> `withastro/action` (builds and uploads the Pages artifact) -> `actions/deploy-pages`.
   Permissions: `contents: read`, `pages: write`, `id-token: write`; `environment: github-pages`; concurrency group `pages`.
   Use the current major versions of each action (check their READMEs; do not copy old pins).
   Drop the `paths:` filter or add `astro.config.mjs`, `public/**`, `src/**`, `package*.json`.
2. **Astro config.** Set `site: 'https://metaintellect.com'` in `astro.config.mjs`. No `base` (custom domain serves from root).
3. **CNAME file.** Add `public/CNAME` containing `metaintellect.com` (keeps the custom domain across deploys).
4. **Enable Pages.** Repo Settings -> Pages -> Source: **GitHub Actions**. Do not set the custom domain yet; first confirm the
   workflow deploys and `https://metaintellect.github.io/metaintellect.com/` loads (assets may look broken there because of
   the missing base path; that is expected, only check that the build and deploy succeeded).
5. **Custom domain + DNS** (this is the only step with user-visible risk; pick a quiet moment). At the DNS provider:
   - Apex `A` records (replace the single `46.224.236.202`): `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`.
   - Optional apex `AAAA`: `2606:50c0:8000::153`, `2606:50c0:8001::153`, `2606:50c0:8002::153`, `2606:50c0:8003::153`.
   - `www` -> `CNAME metaintellect.github.io.` (replace the A record).
     `www` also had a stray `protonmail-verification` TXT (same value as the apex one); delete it, since a CNAME cannot
     coexist with other records. Proton verifies only the apex. Fallback if Proton lists `www` as a domain: keep the TXT and
     give `www` the four apex A records instead of a CNAME.
   - Verify the current values against the GitHub docs ("Managing a custom domain for your GitHub Pages site") before applying.
     (Checked 2026-12-21: A/AAAA values above match; www CNAME is `metaintellect.github.io` without the repo name; no wildcard records.)
   - **Before** setting the custom domain: verify the domain for the personal account `metaintellect` (github.com/settings/pages -> Add a domain; it is a User, not an org). GitHub shows a
     TXT record `_github-pages-challenge-metaintellect.metaintellect.com` with a one-time value; add it at the DNS provider,
     then click Verify. GitHub recommends this to prevent domain takeover.
   - Then in repo Settings -> Pages set Custom domain `metaintellect.com`, wait for the DNS check, and tick **Enforce HTTPS**
     (certificate issuance can take up to about an hour).
6. **Verify.** `dig` the apex and `www`; `curl -I https://metaintellect.com` and `https://www.metaintellect.com` (www should
   redirect to apex or serve the site, both with a valid cert); open all pages under `src/pages` including `projects/`;
   confirm Proton Mail records are unchanged (`dig MX/TXT metaintellect.com`) and send/receive a test mail.
7. **Clean up the repo.** Delete `Dockerfile`, `.dockerignore`, the old `build.yml`. Update README/AGENTS docs if they
   mention GHCR, k3s or the rollout. Delete the Actions secret `METAINTELLECT_SITE_DEPLOY_SSH_KEY`. Delete the GHCR
   package `metaintellect.com` (and `nn-rag-web` if it is no longer used) in the account's package settings.
8. **Remove the old DNS names** `n8n.` and `nn.` (and any leftover `fit.`/`grafana.`; `fit.`/`grafana.` were already removed).

## Do this only after step 6 passes (separate decision, `k8s-lab` repo)

- Final backup: the n8n DB dump is at `/root/backups/n8n-pre-2.50-2026-12-21.sql.gz` on the VPS; NN crawl data was copied to
  `~/src2/nn-rag/data` (2026-12-21). `/opt/k8s-data/linkotter-postgres` (64 MB) and the `n8n` DB were NOT copied off the
  server: copy them first if they matter. n8n workflows can also be exported from the UI before shutdown.
- Also on the VPS: `nn-rag.service` (systemd, `/opt/nn-rag`, 15 GB incl. 7.8 GB venv) is still running; stop only after
  the NN data is confirmed local.
- `pulumi destroy` in `k8s-lab` (run `px` first), delete the server in the Hetzner console, then remove the
  `xajler/dev` stack and `k8s-lab-dev` ESC env.

## Rollback

Until step 5 the VPS keeps serving. If Pages misbehaves after the DNS change, point the apex A and `www` back to
`46.224.236.202` (the old container is still running until the VPS is destroyed).
