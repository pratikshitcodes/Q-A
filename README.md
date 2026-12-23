# AstralVault — Celestial Question Atlas

Interactive space-themed question vault where each **Star** holds structured questions with compressed answers and elaborated Markdown explanations.

## Run with Docker (Recommended)

Start the container on port `4173`:

```bash
docker compose up -d --build
```

Then open **http://localhost:4173** in your browser.

Any edits to `index.html`, `styles/`, or `js/data.js` are reflected immediately on browser refresh (because `docker-compose.yml` mounts them read-only and `nginx.conf` disables stale caching).

### Stop the container

```bash
docker compose down
```

### Run standalone image (without Compose)

```bash
docker build -t astralvault .
docker run -d --name astralvault-cosmos -p 4173:80 astralvault
```
