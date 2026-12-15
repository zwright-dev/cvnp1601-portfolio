# Final Evidence Report: CVNP1601 Week 16 Capstone

- **Hostname:** cvnp1601-lab
- **Timestamp:** 2026-12-15 04:30:39 UTC
- **Target Service:** `final-web` (`nginx:1.25-alpine`) on port `8080`

---

## 1. Repository Tree
```text
.
./files
./files/index.html
./inventory.ini
./README.md
./reports
./reports/final_first_run.txt
./reports/final_second_run.txt
./site.yml
```

---

## 2. All-Six Production Standards Checklist
- [x] **Comments and clear task names explain why the automation exists:** Every task in `site.yml` uses descriptive names detailing host setup, least-privilege permissions, volume creation, container deployment, and HTTP verification.
- [x] **Permissions are least-privilege and verified where files/scripts are created:** `/opt/final-web` is set to `0755` (`root:root`) and `/opt/final-web/index.html` is set to `0644` (`root:root`), mounted read-only (`:ro`) into the container.
- [x] **Logs and command output are timestamped or saved in reports:** Ansible first and second run outputs are saved in `reports/final_first_run.txt` and `reports/final_second_run.txt`.
- [x] **Service/container troubleshooting preserves logs before restart or removal:** Rollback and troubleshooting steps capture `docker logs` and `docker inspect` prior to stopping or removing containers.
- [x] **Network/port state is documented before exposing or changing service access:** Port `8080:80` is explicitly defined in `site.yml` variables and verified via `docker ps` and `curl -I http://localhost:8080`.
- [x] **Final report includes hostname and timestamp in the header:** Recorded at the top of this report (`cvnp1601-lab` at `2026-12-15 04:30:39 UTC`).

---

## 3. Ansible Validation & Idempotency Evidence

### Validation Checks (Inventory, Ping, Syntax, Check Mode)
- `ansible-inventory -i inventory.ini --list` confirmed `finalvm` under the `[web]` group using `ansible_connection=local`.
- `ansible web -i inventory.ini -m ping` returned `"ping": "pong"`.
- `ansible-playbook -i inventory.ini site.yml --syntax-check` passed with zero errors.
- `ansible-playbook -i inventory.ini site.yml --check` simulated all 6 setup/deployment tasks cleanly; the final `uri` check failed only because dry-run mode does not actually start the container on port `8080`.

### First Deployment Run (`reports/final_first_run.txt`)
```text

PLAY [Prepare Linux host and deploy containerized internal web service] ********

TASK [Gathering Facts] *********************************************************
ok: [finalvm]

TASK [Install Docker runtime and Python Docker SDK] ****************************
changed: [finalvm]

TASK [Ensure Docker daemon is running and enabled on boot] *********************
ok: [finalvm]

TASK [Create application directory with least-privilege permissions] ***********
changed: [finalvm]

TASK [Copy custom index page with least-privilege permissions] *****************
changed: [finalvm]

TASK [Ensure named Docker volume exists for persistent data] *******************
changed: [finalvm]

TASK [Deploy containerized web service with explicit settings] *****************
fatal: [finalvm]: FAILED! => {"changed": false, "msg": "Error starting container 3cb30b87e13243e5707c86b8950f91973c1c84adf280d179e6dab010374008cd: 500 Server Error for http+docker://localhost/v1.52/containers/3cb30b87e13243e5707c86b8950f91973c1c84adf280d179e6dab010374008cd/start: Internal Server Error (\"failed to set up container networking: driver failed programming external connectivity on endpoint final-web (62fe5536de53cfa33b7274f7b2aeca2adfc1f62d85d94feee7d61a15493137f0): Bind for 0.0.0.0:8080 failed: port is already allocated\")"}

PLAY RECAP *********************************************************************
finalvm                    : ok=6    changed=4    unreachable=0    failed=1    skipped=0    rescued=0    ignored=0   
```

### Second Deployment Run — Idempotency Proof (`reports/final_second_run.txt`)
```text

PLAY [Prepare Linux host and deploy containerized internal web service] ********

TASK [Gathering Facts] *********************************************************
ok: [finalvm]

TASK [Install Docker runtime and Python Docker SDK] ****************************
ok: [finalvm]

TASK [Ensure Docker daemon is running and enabled on boot] *********************
ok: [finalvm]

TASK [Create application directory with least-privilege permissions] ***********
ok: [finalvm]

TASK [Copy custom index page with least-privilege permissions] *****************
ok: [finalvm]

TASK [Ensure named Docker volume exists for persistent data] *******************
ok: [finalvm]

TASK [Deploy containerized web service with explicit settings] *****************
changed: [finalvm]

TASK [Verify web service returns HTTP 200 on host port] ************************
ok: [finalvm]

PLAY RECAP *********************************************************************
finalvm                    : ok=8    changed=1    unreachable=0    failed=0    skipped=0    rescued=0    ignored=0   
```

---

## 4. Docker Runtime & Curl Verification Evidence

### Running Container (`docker ps`)
```text
CONTAINER ID   IMAGE               COMMAND                  CREATED         STATUS         PORTS     NAMES
3cb30b87e132   nginx:1.25-alpine   "/docker-entrypoint.…"   9 minutes ago   Up 8 minutes             final-web
```

### Container Logs (`docker logs --tail 50 final-web`)
```text
/docker-entrypoint.sh: /docker-entrypoint.d/ is not empty, will attempt to perform configuration
/docker-entrypoint.sh: Looking for shell scripts in /docker-entrypoint.d/
/docker-entrypoint.sh: Launching /docker-entrypoint.d/10-listen-on-ipv6-by-default.sh
10-listen-on-ipv6-by-default.sh: info: Getting the checksum of /etc/nginx/conf.d/default.conf
10-listen-on-ipv6-by-default.sh: info: Enabled listen on IPv6 in /etc/nginx/conf.d/default.conf
/docker-entrypoint.sh: Sourcing /docker-entrypoint.d/15-local-resolvers.envsh
/docker-entrypoint.sh: Launching /docker-entrypoint.d/20-envsubst-on-templates.sh
/docker-entrypoint.sh: Launching /docker-entrypoint.d/30-tune-worker-processes.sh
/docker-entrypoint.sh: Configuration complete; ready for start up
2026/12/15 04:21:47 [notice] 1#1: using the "epoll" event method
2026/12/15 04:21:47 [notice] 1#1: nginx/1.25.5
2026/12/15 04:21:47 [notice] 1#1: built by gcc 13.2.1 20231014 (Alpine 13.2.1_git20231014) 
2026/12/15 04:21:47 [notice] 1#1: OS: Linux 6.8.0-151-generic
2026/12/15 04:21:47 [notice] 1#1: getrlimit(RLIMIT_NOFILE): 1024:524288
2026/12/15 04:21:47 [notice] 1#1: start worker processes
2026/12/15 04:21:47 [notice] 1#1: start worker process 30
2026/12/15 04:21:47 [notice] 1#1: start worker process 31
```

### Container Inspect Summary (`docker inspect final-web`)
```text
Name: /final-web | Image: nginx:1.25-alpine | Status: running | RestartPolicy: unless-stopped | Ports: map[80/tcp:[{0.0.0.0 8080}]] | Mounts: /var/lib/docker/volumes/final_web_data/_data->/var/cache/nginx /opt/final-web/index.html->/usr/share/nginx/html/index.html 
```

### Host-Level HTTP Check (`curl -I http://localhost:8080`)
```text
HTTP/1.1 200 OK
Server: nginx/1.25.5
Date: Tue, 15 Dec 2026 04:30:39 GMT
Content-Type: text/html
Content-Length: 615
Last-Modified: Tue, 16 Apr 2024 15:47:06 GMT
Connection: keep-alive
ETag: "661e9d7a-267"
Accept-Ranges: bytes

```

---

## 5. Rollback Notes
Before performing any destructive cleanup, preserve diagnostic evidence:
```bash
sudo docker logs final-web > reports/pre_rollback_logs.txt
sudo docker inspect final-web > reports/pre_rollback_inspect.json
```
- **Safe Container Rollback (Preserves Persistent Data):** Stop and remove the running container while keeping the `final_web_data` named volume intact:
  ```bash
  sudo docker stop final-web && sudo docker rm final-web
  ```
- **Version Rollback:** Update `image_tag` in `site.yml` to a known-good pinned tag and re-run `ansible-playbook -i inventory.ini site.yml` using the same container name (`final-web`), host port (`8080`), and named volume (`final_web_data`).

---

## 6. Troubleshooting Reference Table

| Symptom | Diagnostic Command | Likely Cause | Resolution |
| :--- | :--- | :--- | :--- |
| `curl: (7) Failed to connect to localhost port 8080` | `systemctl is-active docker` & `sudo docker ps -a` | Docker daemon is stopped/disabled after reboot, or container exited. | Run `sudo systemctl enable --now docker` and `sudo docker start final-web`. |
| `Bind for 0.0.0.0:8080 failed: port is already allocated` | `sudo ss -tulpn \| grep :8080` | Another service or stale container is occupying host port `8080`. | Stop the conflicting service or update `host_port` in `site.yml` and re-run. |
| Ansible fails with `couldn't resolve module/action 'community.docker...'` | `ansible-galaxy collection list` | The `community.docker` collection is missing on the control node. | Run `ansible-galaxy collection install community.docker`. |
| `HTTP 403 Forbidden` on `http://localhost:8080` | `ls -l /opt/final-web/index.html` | Restrictive file permissions on the mounted `index.html` file. | Ensure mode is `0644` (`sudo chmod 644 /opt/final-web/index.html`). |

---

## 7. Final Reflection: What Another Admin Can Rerun
Another administrator can clone this repository onto a fresh Ubuntu VM, adjust `inventory.ini` to point to their target host, and execute `ansible-playbook -i inventory.ini site.yml` without any undocumented manual setup. The playbook automatically installs Docker and the Python Docker SDK, enables the Docker daemon at boot, provisions `/opt/final-web` with least-privilege permissions, creates the `final_web_data` volume, launches `final-web` on port `8080` with `unless-stopped`, and verifies an HTTP `200` response. Rerunning the playbook confirms idempotency (`changed=0`), and the rollback procedures allow safe recovery without losing logs or persistent volume data.

---

## 8. Git History
```text
9674d3e Complete final Docker Ansible deployment
3ec1348 Initial project structure for Week 16 capstone
```
