
STATE:

There's a small mix up between Docker's container status and the apps network behavior. First the 
container launch command the container in detached mode with an unless-stopped restart policy. 
It publishes host port 8080 to port 80. The "docker ps --filter" command confirms the container 
stayed running and that Docker is forwarding 0.0.0.0:8080->80/tcp. The Verification URL fails 
with Connection refusal. The application started cleanly but logged info Server listening on 
127.0.0.1:80.

ROOT CAUSE: 

The problem is that the reportgen app inside the container is only listening on 127.0.0.1:80 \
(localhost) instead of all network interfaces. Inside a container 127.0.0.1 only 
accepts traffic from inside that container. When Docker sends outside traffic from 
host port 8080 into the container on port 80 the app ignores it and refuses the connection. 
The teammates guesses about a firewall and broken Docker networking is wrong because Docker is \
forwarding the traffic just fine. while the app itself is blocking outside connections.

REMEDIATION:

Change the app's settings so it listens on 0.0.0.0:80 instead of 127.0.0.1:80 and to recreate the 
container. You can do this by stopping and removing the current container with docker stop 
reportgen-web && docker rm reportgen-web. Then running it again with Binding to 0.0.0.0 lets the 
app accept traffic coming in through Docker's port mapping.

VERIFICATION:

To verify you can use the curl -I URL verification, or you can check the logs of the container. 
Checking both would ensure the service is reachable from that outside container.
