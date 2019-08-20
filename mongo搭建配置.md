# mongo搭建配置
### 1. 解包，配置mongo目录
```
tar xvf mongodb-linux-x86_64-rhel70-3.6.12.tgz  
mkdir /usr/local/mongodb  
cp -r /root/mongodb-linux-x86_64-rhel70-3.6.12/bin /usr/local/mongodb/  
cd /usr/local/mongodb  
mkdir -p etc log data/db
```
### 2. 修改配置文件
```
vim /usr/local/mongodb/etc/mongodb.conf
```
```
dbpath=/usr/local/mongodb/data/db/
logpath=/usr/local/mongodb/log/mongodb.log
logappend=true
fork=true
bind_ip=0.0.0.0
```
### 3. 修改PATH变量
```
vim /etc/profile
```
```
ecport PAHT=$PATH:/usr/local/mongodb/bin
```
```
source /etc/profile
```
### 4. 启动程序
```
mongod -f /usr/local/mongodb/etc/mongodb.conf
```
### 5. 停止服务
```
mongod -dbpath=/usr/local/mongodb/data/db/ --shutdown
```
### 6. 连接服务
```
mongo
```
<br/><br/>
# mongodb设置登录用户
### 1. 登录mongo
```
mongo
```
### 2. 创建管理用户

```
use admin
db.createUser({user:"root",pwd:"123456",rules:[{rule:"root",db:"admin"}]})
```

### 3. 创建普通用户

```
use admin
db.createUser({user:"mydb",pwd:"123456",roles:[{role:"readWrite",db:"mydb"}]})
```

### 4. 重启服务

```
mongod --dbpath=/usr/local/mongodb/data/db --shutdown
mongod -f /usr/local/mongodb/etc/mongod.conf --auth
```
### 5. 登录验证

```
mongo
```
```
use admin
db.auth("mydb","123456")
```
或者
```
mongo -u mydb -p 123456 --authenticationDatabase admin
```