# Troubleshooting

## The website won't open

| Check | How |
|---|---|
| Is it running? | `docker ps` should list `covertlens`. If not, start it again (see [[Quick Start]]). |
| Right address? | On your own computer: **http://localhost:8000**. On a server: `http://SERVER-ADDRESS:8000`. |
| Port already in use? | If you see "port is already allocated", use another port, for example `-p 8080:8000`, then open `:8080`. |
| Firewall? | On a server, port 8000 (or your proxy's 80 and 443) must be open. |

## A page says "computing" and never finishes

When it first starts, CovertLens prepares the example and benchmark results, which takes a minute or two.

1. Open `/api/health`. If `cache_ready` is `false`, wait and refresh.
2. If it stays `false` for more than about 5 minutes, check the logs: `docker logs covertlens`
3. A common cause is that **CovertLens can't write to `/data`**. See the next section.

## Errors about saving, or the Live Gate and Review pages fail

CovertLens must be able to write to `/data`.

- With a **named volume** (`-v covertlens-data:/data`), this works automatically.
- With a **folder on the server** (`-v /some/folder:/data`), give it to user 10001:
  ```bash
  sudo chown -R 10001:10001 /some/folder
  ```

> `/api/health` can still say `ok` even when `/data` isn't writable, so check the logs.

## "upload_too_large"

The file is bigger than the limit (8 MB by default). Shrink the picture, or raise `COVERTLENS_MAX_UPLOAD_BYTES` (see [[Deployment#5-settings-you-can-change]]). Behind nginx, raise `client_max_body_size` too.

## "analysis_timeout"

The check took longer than 30 seconds. This happens most with large JPEGs.

- Try a smaller picture, or a PNG.
- Or raise `COVERTLENS_ANALYZE_TIMEOUT_S`.

A timeout is **not** a sign of a hidden message.

## Every upload starts failing until I restart

If an analysis worker crashes, uploads can keep failing until the service restarts. This is a known issue, tracked in CL-78. For now, restart it:

```bash
docker restart covertlens
```

## "Too many requests"

Each visitor can upload 30 pictures a minute by default. Wait a minute, or raise `COVERTLENS_RATE_LIMIT_PER_MIN`. Behind a proxy, all visitors share one limit (see [[Deployment#9-put-it-on-the-internet]]).

## The `/docs` API page is blank

This is a known issue: a security setting blocks the page's scripts. The API itself works fine. Use `curl`, or read the endpoint list in the repository.

## The Live Gate stops updating live

Behind nginx, turn buffering off: `proxy_buffering off;` (see [[Deployment#9-put-it-on-the-internet]]).

## Start completely fresh

This deletes all saved runs and pictures:

```bash
docker rm -f covertlens
docker volume rm covertlens-data
```

Then start it again as normal.

## Still stuck?

Open an issue on GitHub. Include:

- what you did;
- what you expected to happen;
- the output of `/api/health`;
- the last 50 lines of `docker logs covertlens`.
