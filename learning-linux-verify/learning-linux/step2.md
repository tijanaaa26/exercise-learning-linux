# Logs Directory Access

## Task
Ensure an unprivileged user can append to a log file under `/opt/app/logs` without granting ownership of the entire `/opt/app` tree.

## Check Solution
Press **Check**. The validation will pass if:
- Writing as an unprivileged user to `/opt/app/logs` is allowed.
