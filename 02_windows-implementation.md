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
## Connect Display
1. Install [vcxsrv](https://sourceforge.net/projects/vcxsrv/)

2. Configure and run vcx like this:

![](https://github.com/davood-dorostkar/Docker/blob/main/images/vcx1.png)

![](https://github.com/davood-dorostkar/Docker/blob/main/images/vcx2.png)

![](https://github.com/davood-dorostkar/Docker/blob/main/images/vcx3.png)

3. Save the config in `%userprofile%`:

![](https://github.com/davood-dorostkar/Docker/blob/main/images/vcx4.png)

4. Open cmd and run:
```
ipconfig
```
5. Copy this address:
![](https://github.com/davood-dorostkar/Docker/blob/main/images/displayIP.jpg)

6. Set display IP:
```
set-variable -name DISPLAY -value 10.11.128.118:0.0
```
7. Start container:
```
docker run -it --rm -e DISPLAY=$DISPLAY ubuntu:vscode
```
8. If the application not start, use `--no-sandboxing` flag:
```
code --no-sandboxing
```
