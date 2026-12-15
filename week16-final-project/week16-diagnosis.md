STATE

The transcript shows a clear progression of symptoms across the network, container, and service 
layers. curl -I http://localhost:8080 fails with Connection refused, meaning nothing is currently 
listening on port 8080. Both docker ps and docker ps -a print empty table headers because the 
Docker daemon is not running yet, this was verified when systemctl is-active docker returns 
inactive. Once the administrator starts the daemon running docker ps -a reveals the final-web 
container (c9f1a2b3d4e5) with a status of Exited (0) 41 hours ago. An exit code of 0 indicates 
that the container shut down cleanly when the system rebooted 41 hours ago rather than 
crashing due to an error.

ROOT CAUSE

The teammate's theory is wrong because the container did not crash and it instead was shut down
cleanly. and its --restart unless-stopped policy was configured properly.The single root cause 
is that docker.service was started without being enabled to run at system boot. the Docker 
engine never ran to evaluate final-web's restart policy and bring the container back up. 
Re-running the entire playbook from scratch would only start the service temporarily, 
leaving it vulnerable to failing.

REMEDIATION

Enable the Docker service so it starts automatically on future boots while ensuring it is 
active right now, which is done by running sudo systemctl enable --now docker.
Because the container exited cleanly before the reboot or if starting the Docker daemon does 
not immediately start an already exited container on its own you should manually start it 
afterward using sudo docker start final-web.

VERIFICATION

run systemctl is-enabled docker to confirm it outputs enabled, and run 
docker inspect -f '{{.HostConfig.RestartPolicy.Name}}' final-web to confirm the 
restart policy is set to unless-stopped. From the live reboot angle, perform an actual host 
reboot with sudo reboot, log back in without running any manual systemctl or docker start 
commands, and confirm that systemctl is-active docker outputs active 
