```
apt install docker-compose
```
```
docker-compsoe up --build

docker-compsoe up 

docker-compsoe up -d
```
```
ctrl+z

docker-compose down
```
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