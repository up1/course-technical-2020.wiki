## Docker image
```
docker image pull nginx
docker image ls
```

## Docker container
```
docker container run -d nginx 
docker container run -d -p 8080:80 nginx
docker container run -d --name web01 -p 8080:80 nginx
docker container run -d -p 8080:80 --name web01 nginx
docker container ps
docker container ps -a
docker container stop web01
docker container rm web01
docker container stop $(docker container ps -q)
docker container prune
```