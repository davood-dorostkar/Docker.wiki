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