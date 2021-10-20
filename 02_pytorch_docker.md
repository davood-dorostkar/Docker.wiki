# 1. Use PyTorch docker (Most Recommended)
get compatible docker image with your system's CUDA/GPU Driver installation:

[Link](https://hub.docker.com/r/pytorch/pytorch/tags)

# 2. Manual
get cuda docker:
```
docker pull nvidia/cuda:11.1.1-base-ubuntu20.04
```
run it:
```
docker run -it --rm --name pytorch nvidia/cuda
```
## Setup Python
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
commit the docker image:
```
docker commit pytorch pytorch:cuda11.1_python3.8.10
```
## Install PyTorch
download and install:
```
pip install torch==1.8.0+cu111 torchvision==0.9.0+cu111 torchaudio==0.8.0 -f https://download.pytorch.org/whl/torch_stable.html
```
if have problems downloading, you can:
```
wget https://download.pytorch.org/whl/cu111/torch-1.8.0%2Bcu111-cp38-cp38-linux_x86_64.whl
pip install torch-1.8.0+cu111-cp38-cp38-linux_x86_64.whl
```
# 3. With Dockerfile (least Recommended)
open poweshell as admin <br>
go to the `Dockerfile` location

Use this docker file:
[Dockerfile](https://github.com/davood-dorostkar/Docker/blob/main/pytorch/Dockerfile) <br>
then:
```
docker build --tag pytorch1.8:cuda11.1_cudnn8.0.5_py3.8 .
```

