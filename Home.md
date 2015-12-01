Welcome to the deltademo wiki!

Demo of delta use:
 - https://github.com/dbourasseau/deltademo
 - https://github.com/dngroup/Media-home/tree/dev_delta
 - https://github.com/dbourasseau/docker-squid

after push modification on git (java modification
- create a new image of docker 
```
mvn clean package
cd docker/composer/delta
docker build -t dngroup/media-home-box:delta .
docker push dngroup/media-home-box:delta 
```
 - [connect to EHG1](#ehg-use-saltstack)
 - get new docker image

##EHG use saltstack 

connect to EHG1
```
ssh ehg@213.140.209.117 -p 221
```
### run a command for each EHG

````
sudo salt '*' cmd.run "docker-compose -f /home/ehg/mediahome/compose/docker-compose.yml ps"
````
### get new docker image and restart docker

nano

````
#stop
sudo salt '*' cmd.run "docker kill $(docker ps -a -q)"
#pull
sudo salt '*' cmd.run "docker-compose -f /home/ehg/mediahome/compose/docker-compose.yml pull"
#restart
sudo salt '*' cmd.run "docker-compose -f /home/ehg/mediahome/compose/docker-compose.yml up -d"
````

## saltstack restoration 
if you edit some thing on https://github.com/dbourasseau/deltademo

```
sudo salt '*' state.highstate
```
