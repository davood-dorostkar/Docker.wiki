## Docker master communication
if this windows gives this error: <br>
`Error response from daemon: open \\.\pipe\docker_engine_linux: The system cannot find the file specified.` <br>
do one of these:
1. turn on your VPN
2. reset internet socket:
```
Net stop com.docker.service
Net start com.docker.service
```
3. restart your computer
## Docker save/load
windows and linux have different stdout, so do not use `<` and `>`, instead use:
```
docker save -o [image id] [image].tar
docker load -i [image].tar
```