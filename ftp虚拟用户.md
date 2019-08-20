# ftp虚拟用户


### 1. 安装软件包
```
yum -y install vsftpd
```
### 2. 修改配置文件
```
vim /etc/vsftpd/vsftpd.conf
```

```
anonymous_enable=NO
local_enable=YES
write_enable=YES
local_umask=022
dirmessage_enable=YES
allow_writeable_chroot=YES
xferlog_enable=YES
connect_from_port_20=YES
xferlog_file=/var/log/xferlog
xferlog_std_format=YES
listen=YES
pam_service_name=vsftpd
tcp_wrappers=YES
guest_enable=YES
guest_username=ftpuser
user_config_dir=/etc/vsftpd/vuser_conf
pasv_enable=YES
pasv_min_port=4000
pasv_max_port=5000
```
### 3. 创建虚拟用户列表
```
vim /etc/vsftpd/vuser
```

```
dev
123
```
### 4. 生成用户列表数据库
```
db_load -T -t hash -f vuser  vuser.db
```

### 5. 修改虚拟用户配置
```
mkdir /etc/vsftpd/vuser_conf  
vim /etc/vsftpd/vuser_conf/dev
```
```
local_root=/home/ftpuser/dev
anon_umask=077 
anon_world_readable_only=NO
anon_upload_enable=YES
anon_mkdir_write_enable=YES
anon_other_write_enable=YES
```
### 6. 创建本地用户
```
useradd -s /sbin/nologin ftpuser
```
### 7. 创建虚拟用户家目录
```
mkdir /home/ftpuser/dev  
chown -R ftpuser:ftpuser /home/ftpuser
```
### 8. 配置pam模块
```
vim /etc/pam.d/vsftpd
```
```
auth sufficient /lib64/security/pam_userdb.so db=/etc/vsftpd/vuser
account sufficient /lib64/security/pam_userdb.so db=/etc/vsftpd/vuser
```
### 9. 重启服务
```
systemctl restart vsftpd
```
