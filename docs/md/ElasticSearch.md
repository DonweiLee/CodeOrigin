# ElasticSearch7.9
## 一、安装
1.下载
````Shell
1. 切换目录
> cd /opt
> 
3. 下载
> wget https://artifacts.elastic.co/downloads/elasticsearch/elasticsearch-7.9.3-linux-x86_64.tar.gz
> 
3. 解压
> tar -zxvf elasticsearch-7.9.3-linux-x86_64.tar.gz
````

2.创建用户
由于ElasticSearch可以接收用户输入的脚本并且执行，为了系统安全考虑，需要创建一个单独的用户用来运行ElasticSearch
````Shell
1. 创建用户组和用户
> groupadd elsearch
> useradd elsearch -g elsearch -p 123456
> 
2. 更改 elasticsearch-7.9.3 文件夹及内部文件的所属用户及组为elsearch
> chown -R elsearch:elsearch elasticsearch-7.9.3
````


## 二、可视化Kibana
## 三、分词器
## 四、集成Spring-boot
## 五、集群