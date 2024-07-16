### 下载

1、安装包下载：[https://nginx.org/download/](https://nginx.org/download/)

2、创建并进入安装目录

```
mkdir -p ~/soft/nginx
cd ~/soft/nginx
```

3、上传下载好的安装包到当前目录

4、解压

```
tar -zxvf nginx-1.20.0.tar.gz
```

### 安装

1、安装依赖配置

```
sudo apt install gcc make libpcre3-dev zlib1g-dev openssl libssl-dev
```

2、生成编译脚本

```
cd nginx-1.20.0
./configure --prefix=/home/nirvana/soft/nginx
```

3、编译安装

```
make && make install
```

4、查看是否安装成功

```
ls /home/lidongwei/soft/nginx
```

### 设置开机自启动

1、新建一个系统服务文件

```
sudo vim /etc/systemd/system/nginx.service
```

内容如下：

```
Description=nginx - high performance web server
After=network.target remote-fs.target nss-lookup.target
[Service]
Type=forking
ExecStart=/home/nirvana/soft/nginx/sbin/nginx -c /home/nirvana/soft/nginx/conf/nginx.conf
ExecReload=/home/nirvana/soft/nginx/sbin/nginx -s reload
ExecStop=/home/nirvana/soft/nginx/sbin/nginx -s stop
[Install]
WantedBy=multi-user.target
```

==注意：这里 ExecStart、ExecReload、ExecStop 后面配置文件的路径不要写错==

2、重载系统服务

```
sudo systemctl daemon-reload
```

3、开启Nginx随机自启服务

```
sudo systemctl enable nginx.service
```

4、启动Nginx

```
sudo systemctl start nginx.service
```

5、查看Nginx状态

```
sudo systemctl status nginx.service
```

### 注意事项

- 1024以下端口需root权限启动，如果nginx是通过root权限启动，需要静态文件所在目录加入root用户组