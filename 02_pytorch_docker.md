open poweshell as admin <br>
go to the `Dockerfile` location

Use this docker file:
[Dockerfile](https://github.com/davood-dorostkar/Docker/blob/main/pytorch/Dockerfile) <br>
then:
```
docker build --tag pytorch1.8:cuda11.1_cudnn8.0.5_py3.8 .
```