# Quick Start

Get CovertLens running on your own computer in about two minutes.

## What you need

- **Docker**. Install [Docker Desktop](https://www.docker.com/products/docker-desktop/) on Windows or Mac, or Docker Engine on Linux.
- About **500 MB** of free disk space.

That's all you need: no Python and no other setup.

## Step 1: Start CovertLens

Open a terminal (on Windows, use PowerShell) and paste this in:

```bash
docker run -p 8000:8000 -v covertlens-data:/data ghcr.io/jamiedarville/covertlens:v0.1.0
```

What this does:

- **downloads** CovertLens the first time (this can take a minute);
- **`-p 8000:8000`** makes the website available on port 8000;
- **`-v covertlens-data:/data`** gives CovertLens a place to save its work, so nothing is lost when you stop it.

Leave the terminal window open. CovertLens runs for as long as that window does.

## Step 2: Open the website

In your web browser, go to **http://localhost:8000**.

You'll see two skyline pictures. One is innocent, and the other has a hidden pattern in its building heights. Click **Open overlay** on each one to see what CovertLens found.

> The first time it starts, CovertLens spends a minute or two preparing its example results. If a page says "computing", wait a moment and refresh.

## Step 3: Try your own picture

1. Click **Try your own**, or go to **Analyze** in the menu.
2. Upload a PNG or JPEG (up to 8 MB).
3. Read the result. See [[Reading the Results]] for help.

No picture to hand? Go to **Generate**, make a picture with a hidden message in it, then analyse it.

## Step 4: Stop it

Go back to the terminal and press **Ctrl + C**.

To start it again later, run the same command from Step 1. Your saved work will still be there.

## Next steps

- Show it to others on a server: [[Deployment]]
- A tour of every page: [[Using the Web App]]
