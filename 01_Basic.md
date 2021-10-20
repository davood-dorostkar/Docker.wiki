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
sudo apt-get install docker-ce docker-ce-cli containerd.io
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
sudo nano /usr/lib/tmpfiles.d/home.conf
```
then comment out the line `q /srv 0755 - - -`
## commit
```
docker commit [container id] [new image name]
docker commit cuda cuda:new_tag
``` 
> it creates a new image with "new image name". if you enter an existing name, it is overwritten.  
  
## save
```
docker save [image name] > [new_file.tar]
or
docker save -o [new_file.tar] [image name] (for platform compatibility)
```  
or for more compression:  
```
docker save [image name] | gzip > [new_file.tar.gz]
or
docker save -o [new_file.tar] [image name] | gzip (not sure if it works)
```
> you should save it somewhere else like: /home/davood/Desktop/
## load
```
docker load < [image file.tar.gz]
or
docker load -i [image file] 
``` 
## lists
show images lists:  
```
docker images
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
docker run -it [image name]
```  
## removes 
remove images (force):  
```
docker rmi [image name] -f
```  
remove all images:  
```
docker rmi $(docker images -aq)
```  
remove all stopped containers (force):   
```
docker rm -f $(docker ps -aq status=exited)
```   
remove all containers:  
```
docker rm $(docker ps -aq)
```  
remove container after exit:  
```
docker run --rm [image_name]
```    
## stop containers 
```
docker stop [container ID]
```  
or `ctrl+D` inside container.  
stop all containers:
```
docker stop $(docker ps -aq)
``` 
## Open multiple command lines of same container
```
docker exec -it <container> bash
```
## Connect display
```
docker run  -it -e DISPLAY=$DISPLAY  -v /tmp/.X11-unix:/tmp/.X11-unix:rw [image name]
```
## Mount directory:
if host is linux:
```
docker run --mount type=bind,source=$HOME/path_to_dir,target=/destFolder [image name]
```
if host is windows:
```
docker run --mount type=bind,source=d:/path_to_dir,target=/destFolder [image name]
```
using volume method:
```
docker run -v d:/data:/data alpine
```
## Activate GPU
```
docker run --gpus all -it --rm --ipc=host 
```
## Open in specific directory
```
docker run -w="/dir"
```
## Names
random names are assigned to containers on start, to give container a specific name (you can use it later, instead of ID):
```
docker run --name CONTAINER_NAME
```