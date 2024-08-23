# Docker compose
## Single variable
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
## whole env file
add your env file to compose:
```
    env_file:
      - .env
```
# Dockerfile
## joining compose and Dockerfile
`ARG` is the variable only used in the build process. `ENV` is persistent also in the image.

`ARG` is also the gateway to pass variables to the Dockerfile. for example you can read an `.env` file with compose and then pass it to Dockerfile for build. for this you need to add that arguments in the `build` section:
```yaml
services:
  test:
    build:
      context: .
      dockerfile: Dockerfile
      args:
        var1: ${var1_env}
        var2: ${var2_env}
    env_file:
      - .env
```
where the `.env` file is like this:
```
var1_env=1234
var2_env=davood
```
and the Dockerfile uses that variable only by decaring the same `ARG` in the Dockerfile and it automatically recognizes it. You can either use it only to build the image, or preserve it inside the image using `ENV` like this:
```dockerfile
FROM ubuntu:22.04

ARG var1
ARG var2

ENV var1=${var1}
ENV var2=${var2}

RUN echo "var1 is ${var1}"
RUN echo "var2 is ${var2}"
```
## Use Dockerfile alone
you can also use a standalone Dockerfile, but you need to pass the variables manually:
```bash
export $(grep -v '^#' .env | xargs)
```
```bash
docker build \
    --build-arg var1=$var1 \
    --build-arg var2=$var2 \
    -t my_image .
```