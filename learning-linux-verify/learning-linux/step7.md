# Cron – 2-minute Backup

## Task
Install a periodic job that archives `/etc` to `/tmp/etc_backup.tar.gz` **every 2 minutes** for the current user.

## Check Solution
Press **Check**. The validation will pass if:
- A crontab entry exists for `/opt/backup.sh` (every 2 minutes).
