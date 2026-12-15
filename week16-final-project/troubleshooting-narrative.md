1.) when running dry-run validation, the final uri HTTP check failed because check mode 
simulates changes without actually starting the Docker container on port 8080 

2.) Describe checking the Ansible task output and play recap line by line to see which exact 
task failed during --check mode, as well as checking the host service and port listener state 
using systemctl is-active docker, systemctl is-enabled docker

3.) verified host connectivity and playbook structure first using ansible web -i inventory.ini -m ping 
(pong) and ansible-playbook -i inventory.ini site.yml --syntax-check

4.) running the live playbook created /opt/final-web, placed index.html, started final-web on port
8080, and allowed the uri health check to succeed. Add that to prevent false failures during 
dry runs

5.) verified idempotency by confirming reports/final_second_run.txt reported changed=0, verified 
the live service outside of Ansible using docker ps, docker logs --tail 50 final-web, docker \
inspect final-web

6.) enforcing least-privilege file permissions,enabling the Docker daemon at boot, 
and preserving container logs before any rollback ensures the service recovers reliably 
across maintenance reboots without exposing broad permissions or losing diagnostic evidence.

