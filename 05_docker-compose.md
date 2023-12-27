## Install
```bash
apt install docker-compose
```
## Create
brings up the services defined in `yaml`. It starts the containers based on the existing images. If the images don't exist, it will pull them from the specified repositories.
```bash
docker-compsoe up 
```
also rebuilds the images defined in Dockerfiles:
```bash
docker-compose up --build
```
detached mode
```bash
docker-compsoe up -d

docker-compose up -d --build
```
## Remove Container
stops and removes running containers
```bash
docker-compose down
```
## Start and Stop
Uses existing containers
```bash
docker-compose start

docker-compose stop

ctrl+z
```
## Check
```bash
docker-compose top

docker-compose ps

docker-compose ps --services --filter "status=running"

docker-compose logs -f -t
```
## Environment variables
docker-compose automatically recognized env files. make a `.env` file besides your `compose` file and define variables like:
```yaml
ROOT_PASSWORD=XXXXXXXXXX
```
then use the variable in your compose file:
```yaml
version: "3.8"
services:
  myserver:
    environment:
      initial_root_password = '${ROOT_PASSWORD}'
```