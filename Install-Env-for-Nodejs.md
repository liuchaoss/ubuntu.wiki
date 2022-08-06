### install Node.js Current:
```
curl -fsSL https://deb.nodesource.com/setup_current.x | sudo -E bash -
sudo apt-get install -y nodejs
```

### install vue 2.*
```
npm install vue@2
```

### install dependencies
```
npm install 
```

### run the frontend
```
nohup npm run dev >/dev/null 2>&1 & exit

lsof -i

kill -9 <pid|name>

killall -9 <pid|name>
```

```
npm run dev
```

### start the backend
```
node ./server.js
```

```
sudo npm install webpack

sudo npm install webpack-dev-server

# using forever to start server.js in backend
# https://stackoverflow.com/questions/12701259/how-to-make-a-node-js-application-run-permanently
sudo npm install -g forever

forever server.js

forever start server.js

forever list

forever stop 0

forever restart 0
```

```
systemctl stop firewalld.service
```