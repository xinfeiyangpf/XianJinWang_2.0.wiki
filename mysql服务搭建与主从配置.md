# mysql服务搭建与主从配置
### 1. 创建mysql启动用户
```
useradd -s /sbin/nologin mysql
```
### 2. 卸载服务器mariadb相关包（避免冲突）
```
rpm -qa | grep mariadb  
rpm -e --nodeps mariadb-libs-5.5.56-2.el7.x86_64
```
### 3. 下载mysql软件包,解压
```
wget https://dev.mysql.com/get/Downloads/MySQL-5.7/mysql-5.7.27-linux-glibc2.12-x86_64.tar.gz  
tar xvf mysql-5.7.27-linux-glibc2.12-x86_64.tar.gz  
mv mysql-5.7.27-linux-glibc2.12-x86_64 /usr/local/mysql  
cd /usr/local/mysql  
mkdir data binlog log 
chown -R mysql:mysql /usr/local/mysql
```

### 4. 设置命令路径
```
vim /etc/profile
```
```
export PATH=$PATH:/usr/local/mysql/bin
```
```
source /etc/profile
```

### 5. 配置mysql主配置文件
```
vim /etc/my.cnf
```

```
[client]

default-character-set=utf8
socket=/usr/local/mysql/data/mysql.sock


[mysql]

port= 3306
socket = /usr/local/mysql/data/mysql.sock


[mysqld]

max_connections = 300
log_timestamps = SYSTEM

# GENERAL #
user = mysql
port= 3306
character_set_server = utf8
collation-server=utf8_general_ci
default_storage_engine = InnoDB
basedir = /usr/local/mysql/
datadir = /usr/local/mysql/data
pid_file = /usr/local/mysql/data/mysqld.pid
socket = /usr/local/mysql/data/mysql.sock
sql_mode='NO_ENGINE_SUBSTITUTION'


# LOGGING #
log-error = /usr/local/mysql/log/err.log
slow_query_log_file = /usr/local/mysql/log/slow.log

# INNODB #
innodb_flush_method = O_DIRECT
innodb_log_file_size = 48M
innodb_buffer_pool_size = 4096M
innodb_buffer_pool_dump_at_shutdown = 1
innodb_buffer_pool_load_at_startup  = 1

# BINARY LOGGING #
log_bin = /usr/local/mysql/binlog/master
server_id = 144
binlog_format = row
binlog_row_image = MINIMAL
binlog_rows_query_log_events = ON
log_bin_trust_function_creators = TRUE
expire_logs_days = 7
max_binlog_size = 1G

# SLOW LOG #
slow_query_log = 1
long_query_time = 1

# SECURITY #
sync_binlog = 1
innodb_flush_log_at_trx_commit = 1
master_info_repository = TABLE
relay_log_info_repository = TABLE
relay_log_recovery = ON
log_slave_updates = ON


wait_timeout=31536000
interactive_timeout=31536000
```
### 6. 数据库初始化
```
mysqld --initialize-insecure --user=mysql --datadir=/usr/local/mysql/data --basedir=/usr/local/mysql
```
### 7. 创建Mysql启动命令
```
mv /usr/local/mysql/support-files/mysql.server /etc/init.d/mysqld
```
### 8. 启动数据库
```
service mysqld start  
```
### 9. 配置从库拉取主库数据的账户
```
mysql -uroot -p123456
```
```
mysql> grant replication slave on *.* to repluser@"%" identified by "123456";
mysql> flush privileges;
```

---
# 主从配置
### 1. 配置从库
```
vim /etc/my.cnf
```

```
[client]

default-character-set=utf8
socket=/usr/local/mysql/data/mysql.sock


[mysql]

port= 3306
socket = /usr/local/mysql/data/mysql.sock


[mysqld]

max_connections = 300
log_timestamps = SYSTEM

# GENERAL #
user = mysql
port= 3306
character_set_server = utf8
collation-server=utf8_general_ci
default_storage_engine = InnoDB
basedir = /usr/local/mysql/
datadir = /usr/local/mysql/data
pid_file = /usr/local/mysql/data/mysqld.pid
socket = /usr/local/mysql/data/mysql.sock
sql_mode='NO_ENGINE_SUBSTITUTION'


# LOGGING #
log-error = /usr/local/mysql/log/err.log
slow_query_log_file = /usr/local/mysql/log/slow.log

# INNODB #
innodb_flush_method = O_DIRECT
innodb_log_file_size = 48M
innodb_buffer_pool_size = 4096M
innodb_buffer_pool_dump_at_shutdown = 1
innodb_buffer_pool_load_at_startup  = 1

# BINARY LOGGING #
server_id = 143
binlog_format = row
binlog_row_image = MINIMAL
binlog_rows_query_log_events = ON
log_bin_trust_function_creators = TRUE
expire_logs_days = 7
max_binlog_size = 1G

# SLOW LOG #
slow_query_log = 1
long_query_time = 1

# SECURITY #
sync_binlog = 1
innodb_flush_log_at_trx_commit = 1
master_info_repository = TABLE
relay_log_info_repository = TABLE
relay_log_recovery = ON
log_slave_updates = ON


wait_timeout=31536000
interactive_timeout=31536000
```
### 2. 进入数据库配置从库
```
mysql -uroot -p123456  
```
```
mysql> change master to
       master_host="192.168.50.144",
       master_user="repluser",
       master_password="123456",
       master_log_file="master.000001",
       master_log_pos=154;
```
```
start slave;
```
```
show slave status\G;
```

```
Slave_IO_Running: Yes
Slave_SQL_Running: Yes
```
出现上面字样表示主从连接成功
