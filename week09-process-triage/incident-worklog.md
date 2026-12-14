# Incident Worklog: CVNP1601-W9-009

* **Role:** Junior Sysadmin
* **Affected System:** Ubuntu VM (`nginx` service and process table)

## Summary & Root Cause
* **CPU Pressure:** A runaway background `bash` loop (PID `[INSERT_PID]`, owned by `[INSERT_USER]`) was consuming ~100% of a CPU core.
* **Service Failure:** The `nginx` web service failed to start due to a syntax error in `/etc/nginx/nginx.conf` (specifically, `[INSERT_ERROR_DETAIL_FROM_JOURNALCTL]`).

## Evidence Captured Before Recovery
* Captured the `nginx` failure logs prior to modifying configuration files or restarting the service:
  * **Evidence File Path:** `week09-process-triage/diagnosis_[YYYYMMDD_HHMMSS].txt` (originally saved at `~/reports/diagnosis_[YYYYMMDD_HHMMSS].txt`)

## Remediation
1. Terminated the runaway `bash` process safely using `kill [INSERT_PID]` (`SIGTERM`).
2. Edited `/etc/nginx/nginx.conf` to remove the invalid configuration directive.
3. Validated the configuration syntax using `sudo nginx -t` and restarted the service with `sudo systemctl restart nginx`.

## Verification
* **Process Termination:** Confirmed PID `[INSERT_PID]` was no longer running via `ps aux | grep [INSERT_PID]`.
* **Configuration & Service Recovery:** `sudo nginx -t` returned `syntax is ok` and `test is successful`, and `systemctl is-active --quiet nginx && echo "nginx is up"` confirmed `nginx is up`.
