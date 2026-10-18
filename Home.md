Dossier is a self-hosted job search app: one profile, a tailored resume and cover letter for every job, and every application tracked from draft to offer. This wiki shows how to install it, on your own computer to try it or on a server to use it every day.

What each setting does, and what comes after installing (the AI provider, job sources, backups, upgrades and troubleshooting), is in the [README](https://github.com/AienTech/dossier/blob/main/README.md). These pages link to it instead of repeating it.

## Run it on your own computer

| Way | What it is |
|---|---|
| [Docker](Run-locally-with-Docker) | Two `docker run` commands, one for the database and one for the app. The quickest way to try Dossier. |
| [Docker Compose](Run-locally-with-Docker-Compose) | The Compose file from the README: the app and its database in one file, easy to stop, upgrade and remove. |
| [Node.js](Run-locally-with-Node.js) | Built from source, next to a PostgreSQL you install yourself. No Docker. |

## Self-host on a server

| Way | What it is |
|---|---|
| [Ubuntu server](Self-host-on-an-Ubuntu-server) | A plain server set up by hand: Docker Compose, Caddy for HTTPS and a firewall. Or without Docker, as a systemd service. |
| [CapRover](Self-host-with-CapRover) | An app from the published image, next to CapRover's PostgreSQL one-click app. |
| [Coolify](Self-host-with-Coolify) | A Compose file made for Coolify: the app and its database in one resource, with Coolify's proxy for HTTPS. |
| [Dokploy](Self-host-with-Dokploy) | An application from the published image, next to a Dokploy PostgreSQL database. |

If you don't run CapRover, Coolify or Dokploy yet, the Ubuntu server guide is the shortest way: those platforms take more memory than Dossier does.

## What every install needs

- **PostgreSQL 18.** Each guide sets it up.
- **Three required variables:** `DATABASE_URL` (with the Compose file, `POSTGRES_PASSWORD` instead), `DOSSIER_SECRET` and `DOSSIER_PASSWORD`, a hash made with `hash-password`. See [Environment variables](https://github.com/AienTech/dossier/blob/main/README.md#environment-variables).
- **A place for `/data`,** where nightly backups and zipped PDFs go: a volume, or a folder with `DOSSIER_DATA_DIR`.
- **About 1 GB of memory for Dossier,** since it prints PDFs with a built-in Chromium. See [Performance and sizing](https://github.com/AienTech/dossier/blob/main/README.md#performance-and-sizing).
- **One copy of the app per database.** See [Known limitations](https://github.com/AienTech/dossier/blob/main/README.md#known-limitations).
- **An Intel or AMD processor (x86-64).** The image is built for `linux/amd64` only. Apple Silicon Macs run it under emulation; on an ARM server, only the Node.js way could work, and it isn't tested there.
- **On a server, HTTPS in front.** Dossier relies on the reverse proxy for `X-Forwarded-Proto` and `X-Forwarded-For`, so its port 3000 must never be reachable from the internet. See "Another proxy, or no HTTPS at home" under [Set up the app](https://github.com/AienTech/dossier/blob/main/README.md#4-set-up-the-app).

## After installing

- [Choosing an AI provider](https://github.com/AienTech/dossier/blob/main/README.md#choosing-an-ai-provider), and [Local model with Ollama](https://github.com/AienTech/dossier/blob/main/README.md#local-model-with-ollama)
- [Choosing a job source](https://github.com/AienTech/dossier/blob/main/README.md#choosing-a-job-source)
- [Connecting Gmail and Calendar](https://github.com/AienTech/dossier/blob/main/README.md#connecting-gmail-and-calendar)
- [Backups and restore](https://github.com/AienTech/dossier/blob/main/README.md#backups-and-restore)
- [Upgrading](https://github.com/AienTech/dossier/blob/main/README.md#upgrading)
- [Troubleshooting](https://github.com/AienTech/dossier/blob/main/README.md#troubleshooting)
- [Privacy](https://github.com/AienTech/dossier/blob/main/README.md#privacy): what leaves your server, including the daily usage ping and how to switch it off
