TECHLEAD NOTE

the repo will automate the process of deploying internal support web servicein an Ubuntu Linux
host using both ansible as well as docker. site.yml is used to prepare the server all from 
scratc witout any manual setup requred by installing docker.io and python3-docker. it starts 
and enables the docker service right at boot and creates /opt/final-web with least-privilege 
permissions. Ansible configures the container layer by creating a named Docker volume 
"final_web_data" for persistent data and launching nginx:1.25-alpine mapped to host port 
8080:80 with restart_policy: unless-stopped. It also has a ready mount for index.html. This repo
can be cloned by another admin, confirm the inventory and and safely rerun the playbook. 
It is also capable of being rolled back without losing data.


