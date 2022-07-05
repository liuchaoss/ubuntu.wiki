### **1. install driver**
```
# update apt to get the latest driver
sudo apt update
sudo apt upgrade

# search driver
apt search nvidia-driver

# install driver
sudo apt install [driver_model_name]

# reboot
sudo shutdown -r now

# check the driver
nvidia-smi
```

### **2.  install and configure conda**
```
# download conda
wget https://mirrors.tuna.tsinghua.edu.cn/anaconda/archive/Anaconda3-2021.11-Linux-x86_64.sh

# install conda
bash Anaconda3-2021.11-Linux-x86_64.sh

# enable environmental variables
source ~/.bashrc

# update conda
conda update -n base -c defaults conda

# change conda source
conda config --add channels https://mirrors.tuna.tsinghua.edu.cn/anaconda/pkgs/free/
conda config --set show_channel_urls yes
conda config --show channels
```

### **3. create conda environment**
```
# using conda to create a python3.6 environment named tensorflow
conda create -n tensorflow python=3.6

# activate tensorflow environment
conda activate tensorflow

# conda install GPU version of tensorflow
conda install -c anaconda tensorflow-gpu

# check the cudatoolkit and cudnn if the installation is successed
conda list
```

### **4. test tensorflow-gpu**
```
# show conda environment
conda env list

# activate environment
conda activate 

# run python code
python

import tensorflow as tf
print(tf.__version__)
print('GPU', tf.test.is_gpu_available())
a = tf.constant(2.0)
b = tf.constant(4.0)
print(a + b)
```