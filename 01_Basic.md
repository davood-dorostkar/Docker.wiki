## Get images from DockerHub
```
docker pull ubuntu
```
```
docker pull ubuntu:xenial
```
## setup docker
```
sudo apt-get update
```
```
sudo apt-get install \
    apt-transport-https \
    ca-certificates \
    curl \
    gnupg \
    lsb-release
```
``` 
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /usr/share/keyrings/docker-archive-keyring.gpg
```
```
echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/docker-archive-keyring.gpg] https://download.docker.com/linux/ubuntu \
  $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
```
```
sudo apt-get update
```
```
sudo apt-get install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```
verify installation:
```
sudo docker run hello-world
```

to get an ubuntu container:
```
sudo docker run -it ubuntu:focal
```  
this automatically pulls container. if not use:  
```
sudo docker pull ubuntu:xenial
```  
  
> you need VPN to pull docker containders.  
  
## run docker as admin
```
sudo chmod 777 /var/run/docker.sock
sudo chown davood /var/run/docker.sock
```
this might be redundant:
```
sudo nano /usr/lib/tmpfiles.d/home.conf
```
then comment out the line `q /srv 0755 - - -`
## commit
```
docker commit CONTAINER_ID_OR_NAME NEW_IMAGE

for example

docker commit cuda cuda:new_tag
``` 
> it creates a new image with "new image name". if you enter an existing name, it is overwritten.  
  
## save
> Using image ID removes name and tag, instead use `REPOSITOTY:TAG` instead of ID.
```
docker save -o NEW_IMAGE.tar IMAGE_ID (for platform compatibility)
```  
or for more compression:  
```
docker save IMAGE_ID | gzip > NEW_IMAGE.tar.gz
```
> you should save it somewhere else like: /home/davood/Desktop/
## load
```
docker load < IMAGE_FILE.tar.gz
or
docker load -i IMAGE_FILE.tar
``` 
## lists
show images lists:  
```
docker image ls
```   
show running containers lists:  
```
docker ps
```  
show all existing containers (running and not running):  
```
docker ps -a
``` 
show all existing containers IDs:
```
docker ps -aq
```
## run
```
docker run -it IMAGE_ID
```  
## removes 
remove images (force):  
```
docker rmi -f IMAGE_ID
```  
if could not remove image, use name and tag:
```
docker rmi name:tag
```
remove all images:  
```
docker rmi $(docker images -aq)
```  
remove all stopped containers (force):   
```
docker rm -f $(docker ps -aq --filter status=exited)
```   
remove all containers:  
```
docker rm $(docker ps -aq)
```  
remove container after exit:  
```
docker run --rm IMAGE_ID
```    
clean up docker space off unused items:
```
docker system prune --volumes
```
remove all dangling(without tag) images:
```
docker system prune 
```
## stop containers 
```
docker stop CONTAINER_ID
```  
or `ctrl+D` inside container.  
stop all containers:
```
docker stop $(docker ps -aq)
``` 
## Open multiple command lines of same container
```
docker exec -it CONTAINER_ID bash
```
## Connect display
```
docker run  -it -e DISPLAY=$DISPLAY  -v /tmp/.X11-unix:/tmp/.X11-unix:rw IMAGE_ID
```
## Mount directory:
if host is linux:
```
docker run --mount type=bind,source=$HOME/path_to_dir,target=/destFolder IMAGE_ID
```
if host is windows:
```
docker run --mount type=bind,source=d:/path_to_dir,target=/destFolder IMAGE_ID
```
using volume method:
```
docker run -v d:/data:/data alpine IMAGE_ID
```
## Activate GPU
```
docker run --gpus all -it --rm --ipc=host IMAGE_ID
```
or in compose:
```yaml
    runtime: nvidia
    deploy:
        resources:
            reservations:
                devices:
                    - driver: nvidia
                      count: all
                      capabilities:
                          - gpu
```
## Open in specific directory
```
docker run -w="/dir" IMAGE_ID
```
## Names
random names are assigned to containers on start, to give container a specific name (you can use it later, instead of ID):
```
docker run --name new_name IMAGE_ID
```
## Ports
```
docker run -p 8080:3000/tcp IMAGE_ID ([container port:host port])
```
expose all ports:
```
docker run -P IMAGE_ID
```
## Entrypoints
entrypoints are default app to run on start. to change it:
```
docker run -it --entrypoint /bin/bash IMAGE_ID
```
to reset it:
```
docker run -it --entrypoint="" IMAGE_ID
```
one time overriding image entrypoint and command:
```
docker run -it --rm <IMAGE> /bin/bash
```
## sudo priviledges
1. add a regular user
```
useradd davood
```
2. give him a passwrod
```
passwd davood
```
3. as root
```
apt update && apt install -y sudo
```
4. add user to sudo group
```
usermod -aG sudo davood
```
5. switch to user
```
su davood
```
now you can use sudo 
```
sudo apt update
```
## Status
```
docker network ls

docker volume ls

docker volume inspect <volume>

docker inspect <image>
```
## Re-run container
```
docker start  <container> # restart it in the background
docker attach <container> # reattach the terminal & stdin
```
## rename existing image
```
docker tag <Image-ID> <desired_Name:Tag>
```
## Copy files from a container
```
docker cp <CONTAINER>:<PATH> <HOST_PATH>
```
## Docker network
to add a valid and "UP" network interface to a container while it doesn't connect to the internet add this to compose:
```yaml
services:
  myservice:
    networks:
      - fake_net

networks:
  fake_net:
    driver: bridge
    internal: true  
    ipam:
      config:
        - subnet: 192.168.100.0/24 
```