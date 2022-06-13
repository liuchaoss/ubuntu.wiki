### install and uninstall docker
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

### run first example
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


```

