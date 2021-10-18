## With Dockerfile
open poweshell as admin <br>
go to the `Dockerfile` location

Use this docker file:
[Dockerfile](https://github.com/davood-dorostkar/Docker/blob/main/pytorch/Dockerfile) <br>
then:
```
docker build --tag pytorch1.8:cuda11.1_cudnn8.0.5_py3.8 .
```

## Setup manually (recommended)
Setup python and pip:
```
apt update
apt -y upgrade
apt install -y python3-pip
```
it installs python as well, if not:
```
apt install python3.8
```
python is in the apt official repo, but if you have problems use:
```
add-apt-repository ppa:deadsnakes/ppa
```
