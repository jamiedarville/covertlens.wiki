# Deployment

How to run CovertLens on a server so other people can use it. If you just want to try it on your own computer, [[Quick Start]] is easier.

## Contents

1. [Choose a way to run it](#1-choose-a-way-to-run-it)
2. [Run with Docker Compose (recommended)](#2-run-with-docker-compose-recommended)
3. [Run with a single Docker command](#3-run-with-a-single-docker-command)
4. [Build the image yourself](#4-build-the-image-yourself)
5. [Settings you can change](#5-settings-you-can-change)
6. [Where your data lives](#6-where-your-data-lives)
7. [Check that it's healthy](#7-check-that-its-healthy)
8. [Update to a new version](#8-update-to-a-new-version)
9. [Put it on the internet](#9-put-it-on-the-internet)
10. [Keeping it safe](#keeping-it-safe)
11. [Run without Docker (for developers)](#11-run-without-docker-for-developers)

---

## 1. Choose a way to run it

| Option | Best for | Effort |
|---|---|---|
| **Docker Compose** | A server you'll keep running | Easy |
| **Single Docker command** | A quick demo | Easiest |
| **Build the image yourself** | Running your own changes | Medium |
| **Without Docker** | Developing CovertLens itself | Harder |

**Server size:** 2 CPU cores and 2 GB of memory is enough for a demo. Each analysis worker can use a full CPU core, so more cores means more people can upload at once.

---

## 2. Run with Docker Compose (recommended)

Docker Compose keeps your settings in a file, so you don't have to remember a long command.

**Step 1.** Make a folder on the server and create a file in it called `docker-compose.yml` containing:

```yaml
services:
  covertlens:
    image: ghcr.io/jamiedarville/covertlens:v0.1.0
    ports:
      - "8000:8000"
    environment:
      COVERTLENS_WORKERS: "4"
    volumes:
      - covertlens-data:/data
    restart: unless-stopped

volumes:
  covertlens-data:
```

**Step 2.** In that folder, start it:

```bash
docker compose up -d
```

`-d` runs it in the background. `restart: unless-stopped` brings it back automatically if the server reboots.

**Step 3.** Open `http://YOUR-SERVER-ADDRESS:8000` in a browser.

**Everyday commands** (run them from the same folder):

| To… | Run |
|---|---|
| See if it's running | `docker compose ps` |
| Watch the logs | `docker compose logs -f` |
| Stop it | `docker compose down` |
| Start it again | `docker compose up -d` |

> The repository also has its own `docker-compose.yml`. That one *builds* the image from the source code instead of downloading it. Use it if you've cloned the repo: `docker compose up -d --build`.

---

## 3. Run with a single Docker command

```bash
docker run -d --name covertlens --restart unless-stopped \
  -p 8000:8000 \
  -v covertlens-data:/data \
  ghcr.io/jamiedarville/covertlens:v0.1.0
```

| To… | Run |
|---|---|
| Watch the logs | `docker logs -f covertlens` |
| Stop it | `docker stop covertlens` |
| Start it again | `docker start covertlens` |
| Remove it (your data is kept) | `docker rm -f covertlens` |

---

## 4. Build the image yourself

Use this if you've changed the code, or if you prefer not to download a ready-made image.

```bash
git clone https://github.com/jamiedarville/covertlens.git
cd covertlens
docker build -t covertlens --build-arg GIT_SHA=$(git rev-parse --short HEAD) .
docker run -d -p 8000:8000 -v covertlens-data:/data covertlens
```

The build makes the website and the Python service in one go. It takes a few minutes the first time.

**Optional:** to run the full test suite inside the image, use:

```bash
docker build --target test -t covertlens-test .
docker run --rm covertlens-test
```

---

## 5. Settings you can change

Settings are passed as environment variables: `-e NAME=value` with `docker run`, or under `environment:` in Docker Compose. You don't have to change any of them.

| Setting | Default | What it does |
|---|---|---|
| `COVERTLENS_WORKERS` | `4` | How many pictures can be analysed at the same time. Set it to roughly the number of CPU cores. |
| `COVERTLENS_MAX_UPLOAD_BYTES` | `8388608` (8 MB) | Largest file someone can upload. |
| `COVERTLENS_MAX_PIXELS` | `20000000` (20 megapixels) | Largest picture size (width × height) it will analyse. |
| `COVERTLENS_ANALYZE_TIMEOUT_S` | `30` | Seconds before an analysis gives up and reports a timeout. |
| `COVERTLENS_RATE_LIMIT_PER_MIN` | `30` | Uploads allowed per minute from one visitor. |
| `COVERTLENS_PRECOMPUTE` | `on` | Set to `off` to skip preparing the example and benchmark pages at start-up. They won't show results until it's turned back on. |
| `COVERTLENS_DATA_DIR` | `/data` | Where it saves its work. Normally leave this alone and use a volume (see below). |

**Optional, only for the live AI-agent experiment:**

| Setting | What it does |
|---|---|
| `MODEL_API_KEY` (or `META_API_KEY`) | Your Meta Model API key, used only by the `spark-demo` command. It is never written into any report. |
| `SPARK_MODEL_ID` | Which model the experiment uses. |

---

## 6. Where your data lives

Everything CovertLens saves goes in **`/data`** inside the container. The `-v covertlens-data:/data` part of the command stores it in a Docker volume called `covertlens-data`, so it survives restarts and upgrades.

| Folder | What's in it |
|---|---|
| `/data/cache` | Pre-calculated results for the example and benchmark pages (safe to delete; they're rebuilt) |
| `/data/gate` | Live Gate runs: the pictures, verdicts and audit records |
| `/data/generated` | Pictures made on the Generate page |
| `/data/red-team` | Red-team submissions |

**Back up your data:**

```bash
docker run --rm -v covertlens-data:/data -v "$PWD":/backup alpine \
  tar czf /backup/covertlens-backup.tgz -C /data .
```

**Restore from a backup:**

```bash
docker run --rm -v covertlens-data:/data -v "$PWD":/backup alpine \
  tar xzf /backup/covertlens-backup.tgz -C /data
```

**Start completely fresh:** this deletes everything.

```bash
docker volume rm covertlens-data
```

> If you use a folder on the server instead of a named volume (for example `-v /srv/covertlens:/data`), the folder must be writable by user ID **10001**, because CovertLens doesn't run as root. Fix it with: `sudo chown -R 10001:10001 /srv/covertlens`

---

## 7. Check that it's healthy

Open **http://YOUR-SERVER-ADDRESS:8000/api/health**. You should see something like:

```json
{"status": "ok", "version": "0.1.0", "git_sha": "…", "precompute_started": true, "cache_ready": true}
```

- `status: ok` means the service is up.
- `cache_ready: true` means the example and benchmark pages are ready. Shortly after start-up this may be `false` for a minute or two.

Docker also checks this automatically every 10 seconds. `docker ps` shows **(healthy)** next to the container once it passes.

---

## 8. Update to a new version

1. Change the version tag in your command or `docker-compose.yml` (for example `v0.1.0` → `v0.2.0`).
2. Run:
   ```bash
   docker compose pull
   docker compose up -d
   ```
3. Your data in the volume is kept.

Releases are listed on the repository's **Releases** page, and images are published to `ghcr.io/jamiedarville/covertlens`.

**To roll back**, put the old tag back and run the same two commands.

---

## 9. Put it on the internet

CovertLens serves plain `http` on port 8000. To give it a proper web address with `https`, put a reverse proxy in front of it. [Caddy](https://caddyserver.com/) is the simplest, because it gets the certificate for you.

**Caddy example** (a `Caddyfile`):

```
covertlens.example.com {
    reverse_proxy localhost:8000
}
```

**nginx example:**

```nginx
server {
    listen 443 ssl;
    server_name covertlens.example.com;
    # ssl_certificate ... (for example from certbot)

    client_max_body_size 8m;          # match COVERTLENS_MAX_UPLOAD_BYTES

    location / {
        proxy_pass http://127.0.0.1:8000;
        proxy_set_header Host $host;
        proxy_buffering off;          # needed for the Live Gate's live updates
    }
}
```

When using a proxy, change the port line to `"127.0.0.1:8000:8000"` so the service can only be reached through the proxy.

**Run only one copy.** The upload rate limit is kept in memory, so it isn't shared between copies. And behind a proxy, every visitor looks like the same address, so they all share one limit. For a public demo, also set a rate limit in the proxy itself.

---

## Keeping it safe

CovertLens is currently a **demo**, not a hardened product. Before you put it on the internet:

- **There are no logins.** The roles on the Review page (viewer, researcher, reviewer) are picked by the visitor. Anyone can choose "reviewer".
- **Assume everything is public.** Anyone who can open the site may be able to see uploaded and quarantined pictures. Only use test images.
- **Limit who can reach it** if you can: a firewall rule, a VPN, or a password on the reverse proxy (for example Caddy's `basic_auth`).
- **Keep it updated.** Known issues are tracked in Jira (CL-78) and in the latest review in `docs/reviews/`.

Already in place:

- runs as a normal user (ID 10001), not root;
- base images pinned to exact versions;
- upload size, picture size and time limits;
- a basic per-visitor rate limit.

---

## 11. Run without Docker (for developers)

You need **Python 3.11 or newer**, plus **Node.js 22** if you want the website.

```bash
git clone https://github.com/jamiedarville/covertlens.git
cd covertlens
python -m venv .venv
source .venv/bin/activate            # Windows: .venv\Scripts\activate
pip install -e ".[web,dev]"

# Build the website once
cd app/frontend && npm ci && npm run build && cd ../..

# Start the service, saving data to ./data
COVERTLENS_DATA_DIR=./data uvicorn app.main:app --port 8000
```

Then open http://localhost:8000.

**Run the tests:**

```bash
python -m pytest -q
```

**Optional speed-up:** `pip install -e ".[fast]"` and set `COVERTLENS_FAST_PATH=numpy` to use NumPy for JPEG decoding. The default install needs nothing beyond Python itself.
