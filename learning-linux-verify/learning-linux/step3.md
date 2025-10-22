# Backup Service (systemd)

## Task
Provide a one-shot systemd service named `backup-agent.service` that archives `/etc` to `/tmp/etc_backup.tar.gz` when started and is enabled.

## Check Solution
Press **Check**. The validation will pass if:
- `backup-agent.service` is **enabled**.
