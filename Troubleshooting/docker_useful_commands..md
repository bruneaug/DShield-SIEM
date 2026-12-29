# Useful Docker Commands
$ sudo docker compose rm -f -v (clear setup but need to run up -d again)<br>
$ sudo docker compose up -d (reload container with changes)<br>
$ sudo docker compose up --build -d<br>
$ sudo docker compose up --build --force-recreate -d (force a rebuild if the container hasn't changed)<br>
$ sudo docker compose start/stop<br>
$ sudo docker compose ps (list running containers)<br>
$ sudo docker container ls/ps<br>
$ sudo docker network ls (network listing)<br>
$ sudo docker stats (shows status of container, container ID, Name, Mem/Usage)<br>
$ sudo docker system prune -a (Remove everything)<br>
$ sudo docker logs kibana (troubleshooting docker)<br>
$ sudo docker compose logs --follow (debugging)<br>
$ sudo docker compose up --build 2>&1 | tee output.log (debugging and sending everything to a file) <br>
$ sudo docker compose down --remove-orphans && sudo docker compose up --build -d (Removed or renamed orphan container)<br>
$ sudo docker rm -f cowrie (remove a container)<br>
$ sudo docker system df (Check docker usage)<br>
$ sudo du --human-readable --max-depth 1 --no-dereference --one-file-system /var/lib/docker (Shows a breakdown of docker filesystem)<br>
$ sudo docker builder prune (Clear the build cache if > 0)<br>
$ sudo docker container ls --format "table {{.ID}}\t{{.Names}}\t{{.Ports}}" -a (Lists listening docker services (ports)<br>

# Specific Docker Commands
$ sudo docker stop fleet-server<br>
$ sudo docker stop and start logstash  (to restart logstash service)<br>
$ sudo docker stop kibana<br>
$ sudo docker start kibana<br>
$ sudo docker restart kibana (restart kibana service)<br>
$ sudo docker logs logstash (looking at debugging information)<br>
$ sudo docker inspect logstash<br>

# Dependency Failed to Start
This example is based on Kibana: container kibana is unhealthy<br>
![image](https://github.com/user-attachments/assets/b06ba371-4fde-4e66-83aa-19fa2600d949)

Remove the unhealthy container<br>
$ sudo docker rm -f kibana <br>
````
sudo docker compose rm -f -v
sudo docker compose up --build -d
````

# Removing a Docker Container
The first command to run is to list the container volumes<br>
```sudo docker volume ls```

The next command is to remove the target container<br>
```sudo docker volume rm  dshield-elk_fleetserverdata```

The output looks like this:<br>
![image](https://github.com/user-attachments/assets/2339589a-df15-4b0a-b4a1-80060d06fa15)

# Docker Container Error

Check Docker Stats first like it is shown below (Docker Stats)<br>

These command should kill the container that won't stop.<br>
Try to start the containers in debug mode:<br>
![image](https://github.com/user-attachments/assets/e1b5bdf6-3964-419c-9525-424f5ff4eff3)

````
sudo docker compose up
````
If you see an error, you need to kill all of the running dockers<br>
````
sudo docker compose stop
sudo docker compose kill
sudo docker compose start
````

# Docker Stats
Showing status of all containers<br>
````
sudo docker stats
````
<img width="906" height="177" alt="image" src="https://github.com/user-attachments/assets/ab7ce4e4-6662-4051-8ec4-a34fba266c2d" />

# Update DShield ELK to the Latest Version
Using **git stash** and **git stash pop** will backup your local changes (i.e. .env and any other files) and restore them after the update.<br>
Rerun change_perms.sh to make sure we have preserved all the files permissions from the initial installation<br>
If you get an error, it is likely because the git stash pop added a comment in the .env file that will need to be removed.<br>
Use this if you get an error: git reset --hard HEAD<br>
````
cd DShield-SIEM
sudo docker compose stop
git pull --autostash
~/scripts/change_perms.sh
~/scripts/get_researchers.sh
sudo docker compose rm -f -v
sudo docker compose up --build -d
sudo docker exec -ti filebeat bash
./filebeat setup -e 
````
## Troubleshooting git pull --autostash Fails

<pre>
guy@ubuntu:~/DShield-SIEM$ git status
On branch main
Your branch is up to date with 'origin/main'.

Changes to be committed:
  (use "git restore --staged <file>..." to unstage)
        deleted:    AddOnScripts/change_perms.sh
        deleted:    AddOnScripts/get_iscipintel.sh
        deleted:    AddOnScripts/parsing_tty.sh
        deleted:    AddOnScripts/rename_arkime_pcap.sh
        deleted:    AddOnScripts/swapmem.sh
        modified:   scripts/cowrie-setup.sh

Unmerged paths:
  (use "git restore --staged <file>..." to unstage)
  (use "git add <file>..." to mark resolution)
        added by us:     scripts/dshield_sensor_8.19.7.ndjson

guy@ubuntu:~/DShield-SIEM$ git add scripts/dshield_sensor_8.19.7.ndjson
guy@ubuntu:~/DShield-SIEM$ git rm  AddOnScripts/get_researchers.sh
</pre>

If you get any errors after restarting the docker, rerun the following commands after stopping the docker<br>
````
sudo docker compose stop
sudo docker compose rm -f -v
sudo docker compose up --build -d
````
**Important**<br>
If this is a **new ELK version** (i.e 8.17.3 -> 8.19.7), you will need to run this update to activate the new Filebeat<br>
dashboards, pipelines & index-management for Kibana. First login Filebeat<br>
````
sudo docker exec -ti filebeat bash
````
Next, run this Filebeat command to load the templates into Kibana:<br>
````
./filebeat setup -e 
````

### Removing a Container that Fail to Start
$ sudo docker inspect logstash

# Update DShield ELK Fails to Download
The following commands should download the latest update:</br>
<pre>
$ guy@ubuntu:~/DShield-SIEM$ git pull
Updating 44f37f4..4f83ad1
error: Your local changes to the following files would be overwritten by merge:
        scripts/cowrie-setup.sh
Please commit your changes or stash them before you merge.
Aborting

guy@ubuntu:~/DShield-SIEM$
$ guy@ubuntu:~/DShield-SIEM$ git fetch --all
Fetching origin
$ guy@ubuntu:~/DShield-SIEM$ git reset --hard origin/main
HEAD is now at 4f83ad1 Update ISC_threatintel.md
$ guy@ubuntu:~/DShield-SIEM$ git pull
Already up to date.
$ guy@ubuntu:~/DShield-SIEM$ chmod 755 scripts/cowrie-setup.sh
</pre>

## Removing all Docker Images
Using this script will remove everything installed in docker<br>
[https://github.com/jwasham/docker-nuke/blob/master/docker-nuke.sh](https://github.com/jwasham/docker-nuke/tree/master)

# Login each Container<br>
$ sudo docker exec -ti es01 bash<br>
$ sudo docker exec -ti logstash bash<br>
$ sudo docker exec -ti kibana bash<br>
$ sudo docker exec -ti fleet-server bash<br>
$ sudo docker exec -ti filebeat bash<br>
$ sudo docker exec -ti filebeat01 bash<br>
$ sudo docker exec -ti metricbeat bash<br>
$ sudo docker exec -ti heartbeat bash<br>
$ sudo docker exec -ti cowrie bash<br>
$ sudo docker exec -ti attack-navigator bash<br>

# Debugging and Wathing Logs
$ sudo docker logs -f logstash

# Copying Files Between Docker & Local User
$ sudo docker cp  server:/usr/share/elastic-agent/elastic-agent.yml .<br>
$ sudo docker cp elastic-agent.yml  fleet-server:/usr/share/elastic-agent/<br>
$ sudo docker cp logstash:/usr/share/logstash/config .

# List Fiels in a docker
$ sudo docker exec -it logstash ls -l /usr/share/logstash/config
