## Install
you can use the native and newer version of docker compose (docker compose) or use the standalone and older version (docker-compose). I recommend the newer version for some reasons. it works better and is more compatible in some scenarios. the native version is automatically installed using the main docker installer (either by docker engine or by docker.io).

to install the native one:
```sh
apt install docker.io
# or use official docker instructions
```
to install the standalone version:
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
## Run specific compose file
you can use this flag with other compose commands as well.
```
docker-compose -f <PATH>.yaml up
```
## Compose file attributes
```yaml
version: "3.7"

services:
  gunicorn:
    user: "root"

    build:
      context: .
    build:
      context: contextPath
      dockerfile: Dockerfile
    image: mjxu96/carlaviz:0.9.13
    container_name: django

    volumes:
      - ./static:/app/static:rw

    env_file:
      - .env
    environment:
      - HOST_IP=localhost
      - SERVER_IP=localhost
      - SERVER_PORT=2000

    network_mode: host
    ports:
      - "8000:8000"

    tty: true
    stdin_open: true
    entrypoint: /app/entrypoint.sh
```
## Define Reusable Secions
1. **Purpose:**
   - Custom sections allow for better organization and reuse of configurations in a Docker Compose file, making it easier to maintain and read.

2. **YAML Anchors and References:**
   - **Anchors (`&`)**: Used to define a reusable configuration block.
     - **Syntax:** `key: &anchor-name` (e.g., `x-environment: &common-env`).
   - **References (`*`)**: Used to reference the defined anchor elsewhere in the file.
     - **Syntax:** `<<: [*anchor-name]` (e.g., `<<: [*common-env]`).
   - **Custom Secions (`x-`)**: docker compose ignores the sections starting with `x-` as part of the services; ideal for defining a reusable secion.

3. **Custom Definitions:**
   - You can define multiple reusable configurations under a single custom section prefixed with `x-`.
   - Each section can contain different configurations (e.g., environment variables, volumes) and assign them unique anchor names.

4. **Example Structure:**
   ```yaml
   x-environment:
     &common-env
     environment:
       - POSTGRES_USER=admin
       - POSTGRES_PASSWORD=secret
       - POSTGRES_DB=my_database

   x-volumes:
     &db-volumes
     volumes:
       - db_data:/var/lib/postgresql/data

     &log-volumes
     volumes:
       - logs_data:/var/logs

     &backup-volumes
     volumes:
       - backup_data:/backups

   services:
     postgres:
       image: postgres:13
       container_name: postgres_db
       <<: [*common-env, *db-volumes, *log-volumes]
       ports:
         - "5432:5432"
   ```
## Define network with custom IP range
you can define a network range and attach your containers to that custom network. 

>the first IP (`192.168.32.1`) is normally acquired by the host machine.

```yaml
services:
  service1:
    image: ubuntu
    networks:
      custom_network:
        ipv4_address: 192.168.32.2


  service2:
    image: ubuntu
    networks:
      custom_network:
        ipv4_address: 192.168.32.3
    

networks:
  custom_network:
    name: custom_network
    driver: bridge
    ipam:
      config:
        - subnet: 192.168.32.0/24
```