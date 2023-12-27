## Enable GUI 
1. first run:
```bash
xhost +
```
2. add these configs to compose:
```yaml
    volumes:       
      - /tmp/.X11-unix:/tmp/.X11-unix
      - $HOME/.Xauthority:/root/.Xauthority
    environment:
      - DISPLAY=$DISPLAY
      - QT_X11_NO_MITSHM=1
    tty: true
    network_mode: host
```
## GUI over ssh
if you want to run a docker container containing GUI apps, run ssh with `-X` switch:
```bash
ssh -X <user>@<remote_pc>
```