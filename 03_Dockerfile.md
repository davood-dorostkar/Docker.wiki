## Build
in the dockerfile directory run:
```
docker build --tag name:tag .
```
## Environment Variables
the `ARG` are only valid in the build time. `ENV` are persistent also in the resulting image. 