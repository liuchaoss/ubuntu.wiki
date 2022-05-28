### **Server A with public IP: x.x.x.x**
```
## open GatewayPorts
vi /etc/ssh/sshd_config
GatewayPorts = Yes

## restart sshd service
sudo service sshd restart

## check listening port
lsof -i:8080

## visit Server B after correct configuration of autossh
ssh -p 8080 localhost
```

### **Server B with intranet IP**
```
## generate private and public keys
ssh-keygen

## send public key to server A
ssh-copy-id  username@x.x.x.x

## create ssh tunnel with port 4010 to listen the port 8080 of server A
autossh -M 4010 -NR 8080:localhost:22 username@x.x.x.x

## check listening port
lsof -i:4010

## create autossh service config file
cd /etc/systemd/system && touch autossh.service

##  edit config file
sudo vi autossh.service
[Unit]
Description=AutoSSH service for remote tunnel
After=network-online.target
[Service]
User=username of Server B
Type=simple
ExecStart=/usr/bin/autossh -M 4010 -NR 8080:localhost:22 username@x.x.x.x
Restart=always
[Install]
WantedBy=multi-user.target

# start autossh service
systemctl start autossh.service

# start service after reboot
systemctl enable autossh.service
```