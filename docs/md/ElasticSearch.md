# ElasticSearch7.9
## 一、安装
1.下载
````Shell
1. 切换目录
 cd /opt
2. 下载
 wget https://artifacts.elastic.co/downloads/elasticsearch/elasticsearch-7.9.3-linux-x86_64.tar.gz
3. 解压
 tar -zxvf elasticsearch-7.9.3-linux-x86_64.tar.gz
````

2.创建用户
- 由于ElasticSearch可以接收用户输入的脚本并且执行，为了系统安全考虑，需要创建一个单独的用户用来运行ElasticSearch

````Shell
1. 创建用户组和用户
 groupadd elsearch
 useradd elsearch -g elsearch -p 123456
2. 更改 elasticsearch-7.9.3 文件夹及内部文件的所属用户及组为elsearch
 chown -R elsearch:elsearch elasticsearch-7.9.3
````

3.启动
- 切换用户并启动 elasticsearch

````Shell
 su elsearch
 cd /opt/elasticsearch-6.2.4/bin/
 ./elasticsearch   # 前台启动，接 ctrl + c 停止elasticsearch服务
 ./elasticsearch -d   # 后台启动
````

4.测试
- 本地curl测试

````Shell
 curl 127.0.0.1:9200
````

5.调整jvm内存大小
````Shell
 cd /opt/elasticsearch-7.9.3/bin
 vi elasticsearch
````
````
 ES_JAVA_OPTS="-Xms512m -Xmx512m"
````

6.开启远程访问
- 切换到 config 目录下，修改 elasticsearch.yml 文件
````Shell
 cd /opt/elasticsearch-7.9.3/config/
````
````
network.host: 192.168.1.80  # 根据实际情况修改
````
- 放通防火墙端口
````Shell
 firewall-cmd --zone=public --add-port=9200/tcp --permanent
 firewall-cmd --reload
 ````
- 再次启动，报错
````
ERROR：[2] bootstrap checks failed
[1]:max file descriptors [4096] for elasticsearch process is too low,increase to at least[65536]
[2]:max virtual memory areas vm.max_map_count [65530] is too low,increase to at least [262144]
````
- 解决第一个错误：
````Shell
 vi /etc/security/limits.conf
````
````
	* soft nofile 65536
	* hard nofile 65536
	* soft nproc 65536
	* hard nproc 65536
````
- 解决第二个错误：
````Shell
vi /etc/sysctl.conf
````
````
vm.max_map_count = 655360
````
````Shell
 sysctl -p
````
- 注销 elsearch 用户，重新登录并启动 elasticsearch

## 二、可视化Kibana
## 三、分词器
## 四、集成Spring-boot
## 五、集群