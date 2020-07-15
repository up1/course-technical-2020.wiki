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

## Create and ship docker image

```
// Create docker image from Dockerfile
docker image build -t app:0.0.0 .
docker image build -t somkiat/app:0.0.0 .

// Login to Docker hub
docker login
docker image push app:0.0.0  // denied: requested access to the resource is denied

// Copy to new image
docker image tag app:0.0.0 somkiat/app:0.0.0
docker image ls
docker image push somkiat/app:0.0.0
```

### Docker image format
```
// Oficial/verified image (hub.docker.com)
app:0.0.0     
node:12.18.2  
nginx:latest

// User/third-party (hub.docker.com)
<username>/<image name>:tag
somkiat/app:0.0.0

// Private/own registry server (192.168.1.123)
192.168.1.123/app:0.0.0
```

### Create container
```
docker container stop backend
docker container rm backend
docker container run -d --name backend -p 4001:4000 thanawadeetithada/app:0.0.0
docker container ps
docker container logs backend   
```

### Access to container
```
docker container exec -it backend bash
```
