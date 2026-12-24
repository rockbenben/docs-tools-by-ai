> For AI agents: the complete documentation index is available at /en/llms.txt, the full documentation bundle is available at /en/llms-full.txt.

# minday: first capture, backup and restore

## Get started

Run Docker Compose as described in the [project instructions](https://github.com/rockbenben/minday), set APP_PASSWORD and configure a model after signing in. Without AI configuration, captures can be queued safely. Write a simple task and verify the generated card, reminder and time zone. Scheduled reports require the running service.

## Backup rehearsal

1. Confirm whether you use a named volume or a host bind mount. Save an identifiable test note.
2. Stop and verify the container is stopped. For a named volume:

```bash
docker compose stop minday
docker compose cp minday:/app/data ./minday-backup
docker compose start minday
```

Use a new backup path. For a bind mount, copy the whole directory. Keep app.db-wal with its matching app.db if present. Do not directly copy a live database as a consistent backup.

3. Restore a copy into a separate test volume with a separate port and network/notifications isolated. Verify both the test note and existing records.
4. Use the validated procedure for production only afterward; never run two instances writing to the same SQLite database.

Backups may contain keys, tokens and personal records; do not upload them to issues.
