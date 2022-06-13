### install docker
https://docs.docker.com/engine/install/ubuntu/
```
# install
sudo apt-get install docker-ce docker-ce-cli containerd.io docker-compose-plugin

# uninstall
sudo apt-get purge docker-ce docker-ce-cli containerd.io docker-compose-plugin
sudo rm -rf /var/lib/docker
sudo rm -rf /var/lib/containerd

# check
systemctl status docker.service
```

