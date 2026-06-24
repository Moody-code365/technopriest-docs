# technopriest // docs

Knowledge base and infrastructure documentation behind
[technopriest.net](https://technopriest.net). Built with
[MkDocs Material](https://squidfunk.github.io/mkdocs-material/) — docs-as-code:
markdown in git, auto-built into a static site on every push.

## Run locally

```bash
python -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate
pip install -r requirements.txt
mkdocs serve                       # live preview at http://127.0.0.1:8000
```

Edit any `.md` under `docs/` and the preview reloads instantly.

## Add a page

1. Create `docs/<section>/<page>.md`
2. Add it to the `nav:` tree in `mkdocs.yml`
3. `git push` — Cloudflare Pages rebuilds and deploys automatically

## Structure

```
docs/
├── index.md                 # landing
├── infrastructure/          # how things are built (pipelines, networks)
├── services/                # bots and services
├── learning-notes/          # concepts learned along the way
├── runbooks/                # step-by-step "what to do when"
└── stylesheets/extra.css    # cyan/dark theme to match the main site
```

## Deploy (Cloudflare Pages — one-time setup)

1. Push this repo to GitHub (e.g. `Moody-code365/technopriest-docs`).
2. Cloudflare dash → **Workers & Pages → Create → Pages → Connect to Git** → pick the repo.
3. Build settings:
   - **Build command:** `mkdocs build`
   - **Build output directory:** `site`
   - If the build can't find mkdocs, add an environment variable
     `PYTHON_VERSION = 3.12` — Pages installs `requirements.txt` automatically.
4. Deploy. You get a `*.pages.dev` URL.
5. Custom domain → add `docs.technopriest.net` (Pages wires the DNS for you since the
   domain is already on Cloudflare).

After this, every `git push` to `main` rebuilds and publishes the docs.
