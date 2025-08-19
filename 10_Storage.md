# Change the Docker Storage Location

stop docker:
```sh
sudo systemctl stop docker
sudo systemctl stop docker.socket
sudo systemctl stop docker.service
```
verify:
```sh
systemctl status docker.service docker.socket
```

copy existing files, if you need it:
```sh
sudo rsync -aP /var/lib/docker/ /mnt/docker-disk/
```
add to file: `/etc/docker/daemon.json`:
```json
{
  "data-root": "/mnt/docker-disk"
}
```
for example:
```json
{
  "log-driver": "json-file",
  "log-opts": {
    "max-size": "1m",
    "max-file": "2"
  },
  "data-root": "/mnt/docker-disk"
}
```
restart docker:
```sh
sudo systemctl daemon-reexec
sudo systemctl start docker
```
verify:
```sh
docker info | grep "Docker Root Dir"
```
should see:
```
Docker Root Dir: /mnt/docker-disk
```