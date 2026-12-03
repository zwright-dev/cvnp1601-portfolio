
Techlead Note:

Deployed the internal web tool as a docker container and named it "helpdesk-web" and used a set
image in "nginx:1.25-alpine" rather than using latest image to ensure that I have a working image
set. The container was mapped between Host port 8080 to conatiner port 80 and configured a 
unless-stopped restart policy. It also has a volume named "helpdesk-data" mounted it to it. The 
for verification we used the curl -I URL verification "curl -I http://localhost:8080". 
It stayed up after restart and will be able to rollback and redeploy if any issues are to occur 
in the future. 
