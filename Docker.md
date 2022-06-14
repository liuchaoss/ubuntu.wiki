### 1. install and uninstall docker
https://docs.docker.com/engine/install/ubuntu/
```
# install docker
sudo apt-get install docker-ce docker-ce-cli containerd.io docker-compose-plugin

# uninstall docker
sudo apt-get purge docker-ce docker-ce-cli containerd.io docker-compose-plugin
sudo rm -rf /var/lib/docker
sudo rm -rf /var/lib/containerd

# check service
systemctl status docker.service
```

***

### 2. change the source
https://www.jianshu.com/p/dfd30e94b517

Docker China: https://registry.docker-cn.com

NTES: http://hub-mirror.c.163.com

USTC: https://docker.mirrors.ustc.edu.cn

```
# modify the config
sudo vi /etc/docker/daemon.json

# enable config
sudo systemctl daemon-reload

# restart docker
sudo service docker restart

# test docker
docker search nginx
```

***

### 3. run first example with alpine linux
https://github.com/docker/labs/blob/master/beginner/chapters/alpine.md#10-running-your-first-container
```
# pull the alpine linux
docker pull alpine

# check the docker images
docker images

# run alpine with a command
docker run alpine ls -l

# run alpine interactively, stop with exit() or Ctrl+D
docker run -it alpine

# remove image
docker image rm alpine
```

***

### 4. run web apps with docker
https://github.com/docker/labs/blob/master/beginner/chapters/webapps.md

```
# pull images
docker pull dockersamples/static-site`

# run the image in detached mode with container name static-site, pass environment AUTHOR with chaos
docker run --name static-site -e AUTHOR=chaos -d dockersamples/static-site

# check the process
docker ps

# check port
docker port static-site

# check the website
http://localhost:port

# stop and remove the container
docker stop static-site
docker rm static-site

# a shortcut to remove the container
docker rm -f static-site

# setting server port 80 to the docker port 8888
docker run --name static-site-2 -e AUTHOR="Your Name" -d -p 8888:80 dockersamples/static-site
```

*** 

### 5. create an image with Python Flask app

```
# get source code and Dockerfile
git clone https://github.com/liuchaoss/ubuntu/tree/main/flask

# run the image
docker run -p 8888:5000 --name myfirstapp liuchaoss/myfirstapp

# check the HTML
http://localhost:8888

# push image on https://hub.docker.dom
docker login
docker push liuchaoss/myfirstapp

# stop image
docker stop myfirstapp
docker rm myfirstapp
```