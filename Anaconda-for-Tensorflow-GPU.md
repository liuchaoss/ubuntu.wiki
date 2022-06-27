### **0. install driver**
https://itsubuntu.com/how-to-install-nvidia-drivers-on-ubuntu-22-04-lts/

### **1.  download conda**
`wget https://mirrors.tuna.tsinghua.edu.cn/anaconda/archive/Anaconda3-2021.11-Linux-x86_64.sh`

### **2. install conda**
`bash Anaconda3-2021.11-Linux-x86_64.sh`

### **3. enable environmental variables**
`source ~/.bashrc`

### **4. update conda**
`conda update -n base -c defaults conda`

### **5. change conda source**
`conda config --add channels https://mirrors.tuna.tsinghua.edu.cn/anaconda/pkgs/free/`

`conda config --set show_channel_urls yes`

`conda config --show channels`

### **6. using conda to create a python3.6 environment named tensorflow**
`conda create -n tensorflow python=3.6`

### **7. activate tensorflow environment**
`conda activate tensorflow`

### **8. conda install GPU version of tensorflow**
`conda install -c anaconda tensorflow-gpu`

### **9. check the cudatoolkit and cudnn if the installation is successed**
`conda list`

### **10. test tensorflow-gpu**
```
import tensorflow as tf
#查看tensorflow版本
print(tf.__version__)
print('GPU', tf.test.is_gpu_available())
a = tf.constant(2.0)
b = tf.constant(4.0)
print(a + b)
```