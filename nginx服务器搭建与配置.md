# nginx服务器搭建与配置
### 1. 下载nginx软件包
```
wget http://nginx.org/download/nginx-1.12.2.tar.gz  
tar xvf nginx-1.12.2.tar.gz  
cd nginx-1.12.2  
```
### 2. 安装nginx依赖包
```
yum -y install gcc gcc-c++ pcre-devel openssl-devel
```
### 3. 创建启动服务用户
```
useradd -s /sbin/nologin nginx
```
### 4. 配置编译安装
```
./configure --prefix=/usr/local/nginx/ --user=nginx --group=nginx --with-pcre --with-http_v2_module --with-http_ssl_module --with-http_realip_module --with-http_addition_module --with-http_sub_module --with-http_dav_module --with-http_flv_module --with-http_mp4_module --with-http_gunzip_module --with-http_gzip_static_module --with-http_random_index_module --with-http_secure_link_module --with-http_stub_status_module --with-http_auth_request_module --with-mail --with-mail_ssl_module --with-file-aio --with-http_v2_module --with-threads --with-stream --with-stream_ssl_module  
make && make install  
```
### 5. 修改主配置文件
```
cd /usr/local/nginx/conf
vim nginx.conf
```

```
worker_processes  1;
events {
    worker_connections  1024;
}
http {
    server_tokens off;

    include       mime.types;
    default_type  application/octet-stream;
    sendfile        on;
    keepalive_timeout  65;
    include /usr/local/nginx/conf/vhost/*.conf;
}
```
### 6. 创建vhost目录并修改虚机主机配置
```
mkdir vhost
vim vhost/static.conf
```

```
server {
    listen       80;
    server_name  localhost;
    set $expires_duration "30d";
    if ($uri ~* \.html$) {
        set $expires_duration "10m";
    }
    expires $expires_duration;

    location /public/ {
        root   /usr/share/nginx/html;
    }

    location = /m {
        root   /usr/share/nginx/html;
        error_page 404 404.html;
        index index.html;
    }

    location /m/ {
        root   /usr/share/nginx/html;
        error_page 404 404.html;
        index index.html;
    }

    location / {
        root   /usr/share/nginx/html/portal;
        error_page 404 404.html;
    }

}
```
### 7. 创建网站根目录
```
ln -s /usr/local/nginx/mobile/mobile-0.0.1 /usr/share/nginx/html/m  
ln -s /usr/local/nginx/portal/portal-0.0.1 /usr/share/nginx/html/portal  
ln -s /home/ftpuser/dev/hg-static/ /usr/share/nginx/html/public
```
### 8. 设置命令路径
```
vim /etc/profile
```

```
export PATH=$PATH:/usr/local/nginx/sbin
```
```
source /etc/profile
```
### 9. 启动服务
```
nginx
```