# redis搭建配置
### 1. 安装依赖包
```
yum -y install gcc gcc-c++
```
### 2. 解包编译安装
```
tar xvf redis-4.0.8.tar.gz  
cd redis-4.0.8  
make && make install  
cd utils/   
./install_server.sh
```
配置端口、数据目录等信息
```
Please select the redis port for this instance: `[6379]` 
Please select the redis config file name `[/usr/local/redis/conf/6379.conf]` 
Please select the redis log file name `[/usr/local/redis/log/redis_6379.log]`
Please select the data directory for this instance `[/usr/local/redis/data]` 
Please select the redis executable path `[/usr/local/bin/redis-server]` 
```
### 3. 修改启动程序
```
mv /etc/init.d/redis_6379 /etc/init.d/redis
```
### 4. 修改配置文件
```
vim /usr/local/redis/conf/6379.conf
```
```
bind  0.0.0.0
port 6379
requirepass 123456
```
### 5. 修改启动文件
```
vim /etc/init.d/redis
```
```
AUTH="123456"
$CLIEXEC -p $REDISPORT -a $AUTH shutdown
```

### 6. 启动redis
```
service redis start
```
### 7. 连接redis
```
redis-cli -h localhost -p 6379 -a 123456
```
### 8.若只想单纯的当做缓存来用，就像memcache缓存一样
修改配置文件
将配置文件中关于save配置信息全部注释，如下：
```
#save 900 1
#save 300 10
#save 60 10000
save ""
appendonly no
修改完重启服务器即可
```
或连接进redis命令行修改
```
CONFIG SET save ""
CONFIG SET appendonly no
无需重启直接生效
```
