### **1. edit daemon.json**
`sudo vim /etc/docker/daemon.json`

`{"registry-mirrors":["http://hub-mirror.c.163.com/"]}`

### **2. reload deamon**
`sudo systemctl daemon-reload`

### **3. restart docker**
`sudo systemctl restart docker.service`

### **4. check docker info**
`sudo docker info`

### **5. pull docker image** 
https://www.tensorflow.org/install/docker?hl=zh-cn

`docker pull tensorflow/tensorflow:devel-gpu`