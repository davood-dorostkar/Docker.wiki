## Install
```
apt install docker-compose
```
## Create
brings up the services defined in `yaml`. It starts the containers based on the existing images. If the images don't exist, it will pull them from the specified repositories.
```
docker-compsoe up 
```
also rebuilds the images defined in Dockerfiles:
```
docker-compose up --build
```
detached mode
```
docker-compsoe up -d

docker-compose up -d --build
```
## Remove Container
stops and removes running containers
```
docker-compose down
```
## Start and Stop
Uses existing containers
```
docker-compose start

docker-compose stop

ctrl+z
```
## Check
```
docker-compose top

docker-compose ps

docker-compose ps --services --filter "status=running"

docker-compose logs -f -t
```
## Environment variables
docker-compose automatically recognized env files. make a `.env` file besideds your `compose` file:
```
# .env
ROOT_PASSWORD=XXXXXXXXXX
```
then use the variable in your compose file:
```
version: "3.8"
services:
  myserver:
    environment:
      initial_root_password = '${ROOT_PASSWORD}'
```