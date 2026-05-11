# Self-Hosting n8n

This guide shows you the easiest ways to run your own n8n instance — required before you can use the AI Morning Briefing workflow.

---

## Pick a Method

| Method | Best For | Setup Time |
|---|---|---|
| **Docker** (recommended) | Most users — runs in background, easy to upgrade, data persists | ~5 min |
| **npm / npx** | Quick local testing on your laptop | ~3 min |
| **Docker Compose + PostgreSQL** | Production / always-on deployments with a real database | ~15 min |
| **n8n Cloud** | Skip self-hosting entirely (paid, managed) | ~2 min |

If unsure, pick **Docker**.

---

## Method 1: Docker (Recommended)

### Prerequisites
- Docker Desktop installed → [Get Docker](https://docs.docker.com/get-docker/)
- Port `5678` free on your machine

### Steps

1. Open a terminal (PowerShell, bash, zsh — any shell works).
2. Create a named volume so your data survives container restarts:
   ```bash
   docker volume create n8n_data
   ```
3. Start the n8n container:
   ```bash
   docker run -d \
     --name n8n \
     -p 5678:5678 \
     -v n8n_data:/home/node/.n8n \
     -e GENERIC_TIMEZONE="America/New_York" \
     -e TZ="America/New_York" \
     --restart unless-stopped \
     docker.n8n.io/n8nio/n8n
   ```
   Replace `America/New_York` with your IANA timezone (e.g. `Asia/Kolkata`, `Europe/London`).
4. Open **http://localhost:5678** in your browser.
5. Create your owner account on the first-run screen (email + password). This stays local — n8n does not phone home.
6. Done. You should now see the empty Workflows page.

### Useful Docker Commands

| Action | Command |
|---|---|
| View logs | `docker logs -f n8n` |
| Stop | `docker stop n8n` |
| Start | `docker start n8n` |
| Restart | `docker restart n8n` |
| Update to latest version | `docker pull docker.n8n.io/n8nio/n8n` then `docker stop n8n && docker rm n8n` and re-run the `docker run` command from step 3 |
| Remove container (data persists) | `docker rm n8n` |
| **Wipe all data** (irreversible) | `docker volume rm n8n_data` |

---

## Method 2: npm (Quick Local Testing)

### Prerequisites
- Node.js 20 or later → [Install Node](https://nodejs.org/)

### Steps

1. Install n8n globally:
   ```bash
   npm install -g n8n
   ```
2. Set your timezone (optional but recommended):
   - **Linux / macOS:** `export GENERIC_TIMEZONE="America/New_York"`
   - **Windows PowerShell:** `$env:GENERIC_TIMEZONE="America/New_York"`
3. Start n8n:
   ```bash
   n8n start
   ```
4. Open **http://localhost:5678**
5. Create your owner account.

### Notes
- Data is stored in `~/.n8n/` (user home directory). Back up this folder to preserve workflows.
- The terminal window must stay open. To run as a background service, use a process manager like [pm2](https://pm2.keymetrics.io/) or set it up as a systemd unit (Linux).
- Updating: `npm update -g n8n` then restart.

---

## Method 3: Docker Compose with PostgreSQL (Production)

Use this if you want a real database, automatic restarts, and easier backups.

### Steps

1. Create a folder for your n8n setup and `cd` into it.
2. Create `docker-compose.yml` with the following content (change the password):
   ```yaml
   version: "3.7"
   services:
     postgres:
       image: postgres:16-alpine
       restart: unless-stopped
       environment:
         POSTGRES_USER: n8n
         POSTGRES_PASSWORD: change_me_to_a_strong_password
         POSTGRES_DB: n8n
       volumes:
         - postgres_data:/var/lib/postgresql/data
       healthcheck:
         test: ["CMD-SHELL", "pg_isready -U n8n"]
         interval: 5s
         timeout: 5s
         retries: 10

     n8n:
       image: docker.n8n.io/n8nio/n8n
       restart: unless-stopped
       ports:
         - "5678:5678"
       environment:
         DB_TYPE: postgresdb
         DB_POSTGRESDB_HOST: postgres
         DB_POSTGRESDB_PORT: 5432
         DB_POSTGRESDB_DATABASE: n8n
         DB_POSTGRESDB_USER: n8n
         DB_POSTGRESDB_PASSWORD: change_me_to_a_strong_password
         GENERIC_TIMEZONE: "America/New_York"
         TZ: "America/New_York"
         N8N_HOST: localhost
         N8N_PORT: 5678
         N8N_PROTOCOL: http
       volumes:
         - n8n_data:/home/node/.n8n
       depends_on:
         postgres:
           condition: service_healthy

   volumes:
     postgres_data:
     n8n_data:
   ```
3. Start the stack:
   ```bash
   docker compose up -d
   ```
4. Open **http://localhost:5678** and create your owner account.

### Public Access (Optional)

To reach n8n from outside your local network (e.g. from your phone), put a reverse proxy in front (Caddy, Nginx, or Traefik) and update these env vars:
- `N8N_HOST=your.domain.com`
- `N8N_PROTOCOL=https`
- `WEBHOOK_URL=https://your.domain.com/`

---

## Method 4: n8n Cloud (Managed)

If you don't want to self-host at all:
1. Sign up at [n8n.cloud](https://n8n.cloud)
2. A free trial is available; paid plans start around $20/month.
3. Skip directly to [importing the workflow](n8n-import-guide.md).

---

## Verifying Your Install

1. Open **http://localhost:5678** (or your hosted URL)
2. You should see the n8n login screen on first run, then the Workflows page
3. Click **+ New Workflow** — if the canvas loads, you're good
4. Continue to [docs/n8n-import-guide.md](n8n-import-guide.md) to import the AI Morning Briefing workflow

---

## Troubleshooting Self-Host Issues

**Port 5678 already in use**
- Either stop whatever is using it, or run n8n on a different port:
  - Docker: change the port mapping to `-p 8080:5678`
  - npm: `N8N_PORT=8080 n8n start`

**Cannot reach localhost:5678**
- Docker: run `docker ps` to verify the container is running. If it's not, check `docker logs n8n` for errors
- npm: check the terminal where you ran `n8n start` for crash messages
- Firewall: allow inbound traffic on port 5678 (or whichever port you're using)

**`EACCES: permission denied` on npm install**
- Avoid `sudo`. Install Node via [nvm](https://github.com/nvm-sh/nvm) instead, then `npm install -g n8n`

**Data lost after Docker container restart**
- You forgot to mount the volume. The `-v n8n_data:/home/node/.n8n` flag is critical.
- Once lost, data is unrecoverable — always use a named volume from the start.

**Workflows not running on schedule**
- Verify the timezone is set correctly: open any workflow → Settings tab → Timezone
- See [docs/troubleshooting.md](troubleshooting.md#workflow-not-running-on-schedule) for full diagnosis steps

---

## Next Steps

Once n8n is running:
1. [Set up your Telegram bot](telegram-bot-setup.md) — get a bot token and chat ID (~5 min)
2. [Import the workflow](n8n-import-guide.md) — load `workflow.json` into n8n (~3 min)
3. Send a test message — you're done!
