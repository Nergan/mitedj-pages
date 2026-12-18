# mitedj pages

Static Cloudflare Pages site. The project name stays `mitedj`, so the hostname stays `mitedj.pages.dev`. `public/index.html` embeds `https://nargan-projects.hf.space/mitedj`. The queue itself runs in the MiteDJ Worker and is served on the main site at `/mitedj`.

Pushing `main` runs `.github/workflows/deploy.yml` (`wrangler pages deploy` with GitHub secret `CLOUDFLARE_EDIT_TOKEN` as `CLOUDFLARE_API_TOKEN`) and the GitLab, Codeberg, and Tangled mirror workflows. Do not commit secrets.
