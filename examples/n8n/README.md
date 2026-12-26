# References

- https://github.com/n8n-io/n8n
- https://github.com/n8n-io/n8n-hosting/tree/main/docker-compose/withPostgres
- https://docs.n8n.io/deploy/host-n8n/configure-n8n/basic-configuration/configuration-examples/set-a-custom-encryption-key
- https://docs.n8n.io/deploy/host-n8n/keep-n8n-running/backup-and-restore

# Notes

You have to pre-supply a database init script and prepare the bind-mounted directories with container-scoped RWX permissions before starting the stack:

- `n8nio/n8n` runs as UID/GID `1000:1000` (`node`), so `storage/` (`/home/node/.n8n`) and `files/` (`/files`) need `1000:1000` ownership and `0750` (or `0700` for `storage/` if only UID `1000` writes to it) permissions.
- `postgres:16-alpine` initializes `database/` (`/var/lib/postgresql/data`) as UID/GID `70:70` (`postgres`) with `0700` permissions on startup, so avoid running a recursive `chown 0:1000` / `chmod 775` over the parent `/mnt/docker-volumes/n8n/` directory.
- `init-database.sh` is mounted `:ro` into the database container and only needs `0755` (readable by UID `70`).

````
# create n8n data and files directories (plus parent for database and init script)
mkdir -p /mnt/docker-volumes/n8n/storage /mnt/docker-volumes/n8n/files

# move the init file from this repo to the new location and set read/execute permissions
mv init-database.sh /mnt/docker-volumes/n8n/init-database.sh
chmod 755 /mnt/docker-volumes/n8n/init-database.sh

# scope ownership and RWX permissions to the n8n container directories (UID/GID 1000:1000)
sudo chown -R 1000:1000 /mnt/docker-volumes/n8n/storage /mnt/docker-volumes/n8n/files
sudo chmod 750 /mnt/docker-volumes/n8n/storage /mnt/docker-volumes/n8n/files

# generate a strong encryption key and set your environment variables in .env
openssl rand -base64 32
nano .env
````

Before starting `docker compose up -d`, set `N8N_ENCRYPTION_KEY` in `.env` (for example using the `openssl rand -base64 32` output above). n8n uses `N8N_ENCRYPTION_KEY` to encrypt stored credentials in PostgreSQL; if you omit it, n8n generates a random key in `/home/node/.n8n/config` on first start. Keep `N8N_ENCRYPTION_KEY` (and back it up alongside your database dump), because restoring PostgreSQL on a new host without the matching key leaves stored credentials unreadable and causes key-mismatch startup errors.

Afterwards, you can proceed spawning up the docker compose stack:

````
docker compose up -d
````
