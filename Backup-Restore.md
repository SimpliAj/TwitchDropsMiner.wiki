# Backup & Restore

**Settings → System → Backup / Restore**

- **Export data** downloads a zip with all your accounts, login cookies, settings and Discord pairings.
- **Import data** restores such a zip and restarts the miner. Your current files are first kept in an `import-backup-<time>` folder.

Use it to move between the source, Docker and Windows/macOS versions, or to back up before an update.

## Keep in mind

- The export contains your Twitch login session. Keep it private.
- Importing replaces your current accounts and settings.
- On a dashboard without a password, export and import only work from the same machine. Set a dashboard password to use them over the network.
- For Docker you can also simply copy the `data` folder.
