### 下载

1、首先需要去 github 上下载 redis 的安装包，下载地址：[https://redis.io/download/](https://redis.io/download/)

2、创建并进入相关目录

```
mkdir ~/soft/redis
cd ~/soft/redis
```

3、上传下载好的redis安装包

4、解压

```
 tar -zxvf redis-7.0.15.tar.gz 
```

### 安装

1、Redis 是基于 C语言编写的，所有还需要安装 Redis 所需要的 gcc 依赖：

```
sudo apt install gcc tcl
```

2、进入redis安装目录

```
cd redis-7.0.15
```

3、运行编译命令

```
sudo make && make install
```

默认安装路径是在 /usr/local/bin 目录下，该目录以及默认配置到环境变量，因此可以在任意目录下运行这些命令，其中：

- redis-cli：是 redis 提供的命令行客户端
- redis-server：是 redis 的服务端启动脚本
- redis-sentinel：是 redis 的哨兵启动脚本

### 启动

1、备份redis配置文件

```
cp redis.conf redis.conf.bak
```

2、修改配置文件，设置后台启动

```
vim redis.conf
```

找到配置文件中相应地方的配置，修改成如下：

```
# 监听地址，默认是 127.0.0.1，会导致只能在本地访问。修改成 0.0.0.0 则可以在任意 IP 访问，生产环境不要设置 0.0.0.0
bind 127.0.0.1
# 守护进程，修改为 yes 后即可后台运行
daemonize yes
# 密码，设置后访问 redis 必须输入密码,此处默认不设置密码
# requirepass foobared
```

3、启动redis

```
redis-server redis.conf
```

4、查看redis是否后台启动成功

```
ps -ef | grep redis
```

### 开机自启动

1、新建一个系统服务文件

```
sudo vim /etc/systemd/system/redis.service
```

内容如下：

```
[Unit]
Description=redis-server
After=network.target


[Service]

Type=forking

ExecStart=/usr/local/bin/redis-server /home/nrivana/soft/redis/redis-7.0.15/redis.conf

PrivateTmp=true


[Install]

WantedBy=multi-user.target
```

==注意：这里 ExecStart 后面配置文件的路径不要写错==

2、重载系统服务

```
sudo systemctl daemon-reload
```

3、查看redis状态

```
sudo systemctl status redis
```

4、设置 redis 开机自启

```
sudo systemctl enable redis
```
