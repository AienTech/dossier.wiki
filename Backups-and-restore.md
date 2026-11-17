The commands on this page are for Docker Compose: run them from your Dossier folder (`~/dossier`). For the other ways of running Dossier, the **Back up** step under Day to day in its [installation guide](Home) has them.

- **Export:** **Settings → Data and backups → Export** downloads everything (profile, themes, settings, applications with their documents, chat, notes and history) as one JSON file. Your API key is left out unless you tick the box.
- **Import:** importing such a file replaces all data in one step, after saving a backup of what was there to the data directory's `backups` folder.
- **Nightly backups** (on by default) write the same export to `/data/backups` in the app's volume at 03:00 server time, keeping `DOSSIER_BACKUP_RETENTION_DAYS` days of them. Copy them off the server now and then: `docker compose cp app:/data/backups ./backups`.
- **Database dumps:** back up PostgreSQL itself too:

  ```bash
  docker compose exec -T db pg_dump -U dossier -Fc dossier > dossier.dump
  ```

  To restore a dump, stop Dossier, load the dump, and start Dossier again:

  ```bash
  docker compose stop app
  docker compose exec -T db pg_restore --clean --if-exists -U dossier -d dossier < dossier.dump
  docker compose start app
  ```

With SQLite (`DATABASE_URL=file:/data/dossier.db`, one container), the database is that one file. Stop the container, copy it out, and start it again:

```bash
docker stop dossier
docker cp dossier:/data/dossier.db ./dossier.db
docker start dossier
```

To restore it, stop the container, copy the file back in with `docker cp ./dossier.db dossier:/data/dossier.db`, and start it. The nightly backups are in `/data/backups` there too: `docker cp dossier:/data/backups ./backups`. In the desktop app, see [Desktop app](Desktop-app#backups).

Keep a copy of `.env` with your backups: saved API keys can't be read without its `DOSSIER_SECRET` (an export with the key included carries it in plain text instead).
