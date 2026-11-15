Dossier is a self-hosted job search app: one profile, a tailored resume and cover letter for every job, and every application tracked from draft to offer. This wiki shows how to install it, on your own computer to try it or on a server to use it every day, and how to set it up and look after it once it runs.

## Run it on your own computer

| Way | What it is |
|---|---|
| [Desktop app](Desktop-app) | An app for Windows or Linux that runs Dossier inside it, with nothing else to install. Or it opens a Dossier you host. |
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

The desktop app needs none of this. Every other way does:

- **PostgreSQL 18.** Each guide sets it up.
- **Three required variables:** `DATABASE_URL` (with the Compose file, `POSTGRES_PASSWORD` instead), `DOSSIER_SECRET` and `DOSSIER_PASSWORD`, a hash made with `hash-password`. See [Environment variables](Environment-variables).
- **A place for `/data`,** where nightly backups and zipped PDFs go: a volume, or a folder with `DOSSIER_DATA_DIR`.
- **About 1 GB of memory for Dossier,** since it prints PDFs with a built-in Chromium. See [Performance and sizing](https://github.com/AienTech/dossier/blob/main/README.md#performance-and-sizing).
- **One copy of the app per database.** See [Known limitations](https://github.com/AienTech/dossier/blob/main/README.md#known-limitations).
- **A 64-bit Intel, AMD or ARM processor.** The image is built for `linux/amd64` and `linux/arm64`, so it runs on ARM servers and Apple Silicon Macs without emulation. Since 1.12; before that, it was amd64 only.
- **On a server, HTTPS in front.** Dossier relies on the reverse proxy for `X-Forwarded-Proto` and `X-Forwarded-For`, so its port 3000 must never be reachable from the internet. See [Another proxy, or no HTTPS at home](Self-host-on-an-Ubuntu-server#another-proxy-or-no-https-at-home).

## After installing

- [Choosing an AI provider](Choosing-an-AI-provider): hosted ones, or a local model with [Ollama](Choosing-an-AI-provider#local-model-with-ollama) or [LM Studio](Choosing-an-AI-provider#lm-studio)
- [Job search portals, Positions and the Archive](Choosing-a-job-source), and the [job agent](Choosing-a-job-source#job-agent)
- [Connecting Gmail and Calendar](Connecting-Gmail-and-Calendar)
- [Connecting Claude](Connecting-Claude): use Dossier from Claude's apps, on the command line, or from another MCP app such as n8n
- [Backups and restore](Backups-and-restore)
- [Upgrading](Upgrading)
- [Troubleshooting](Troubleshooting)
- [Privacy](Privacy): what leaves your server, including the usage ping, which is only sent if you agree
- [Environment variables](Environment-variables): every setting the server reads
