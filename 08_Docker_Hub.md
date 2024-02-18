1. sing in to docker hub:
```
docker login -u YOUR-USER-NAME
```
2. in order to push your image to docker hub, it must be in the format: `YOUR-USER-NAME/REPOSITORY:TAG`. so if you have the image `REPOSITORY:TAG`, rename it:
```
docker tag REPOSITORY:TAG YOUR-USER-NAME/REPOSITORY:TAG
```
- it will not remove your current image. it copies it with new name.
- if you ommit `tag`, it will be automatically set to `latest`
3. push to docker hub:
```
docker push YOUR-USER-NAME/REPOSITORY:TAG
```