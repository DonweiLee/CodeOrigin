# ElasticSearch7.9
## 一、安装
>环境说明：centOS7，JDK8

**1.下载**
````Shell
1. 切换目录
 cd /opt
2. 下载
 wget https://artifacts.elastic.co/downloads/elasticsearch/elasticsearch-7.9.3-linux-x86_64.tar.gz
3. 解压
 tar -zxvf elasticsearch-7.9.3-linux-x86_64.tar.gz
````

**2.创建用户**
由于ElasticSearch可以接收用户输入的脚本并且执行，为了系统安全考虑，需要创建一个单独的用户用来运行ElasticSearch

````Shell
1. 创建用户组和用户
 groupadd elsearch
 useradd elsearch -g elsearch -p 123456
2. 更改 elasticsearch-7.9.3 文件夹及内部文件的所属用户及组为elsearch
 chown -R elsearch:elsearch elasticsearch-7.9.3
````

**3.启动**
切换用户并启动 elasticsearch

````Shell
 su elsearch
 cd /opt/elasticsearch-7.9.3/bin/
 ./elasticsearch   # 前台启动，按 ctrl + c 停止elasticsearch服务
 ./elasticsearch -d   # 后台启动
````

**4.测试**
本地curl测试

````Shell
[root@VM-4-15-centos ~]# curl 127.0.0.1:9200
{
  "name" : "VM-4-15-centos",
  "cluster_name" : "elasticsearch",
  "cluster_uuid" : "rgREb0XCTguA-Ay7UckqaA",
  "version" : {
    "number" : "7.9.3",
    "build_flavor" : "default",
    "build_type" : "tar",
    "build_hash" : "c4138e51121ef06a6404866cddc601906fe5c868",
    "build_date" : "2020-10-16T10:36:16.141335Z",
    "build_snapshot" : false,
    "lucene_version" : "8.6.2",
    "minimum_wire_compatibility_version" : "6.8.0",
    "minimum_index_compatibility_version" : "6.0.0-beta1"
  },
  "tagline" : "You Know, for Search"
}
````


**5.调整jvm内存大小**

````Shell
 cd /opt/elasticsearch-7.9.3/bin
 vi elasticsearch
````
````
放开注释
#   ES_JAVA_OPTS="-Xms8g -Xmx8g" ./bin/elasticsearch
修改后
ES_JAVA_OPTS="-Xms512m -Xmx512m"
````

**6.开启远程访问**
elasticsearch 本身为安全考虑，默认不允许外部访问
切换到 config 目录下，修改 `elasticsearch.yml` 文件

````Shell
 cd /opt/elasticsearch-7.9.3/config/
 vi elasticsearch.yml
````

修改后：

````yml
-- 激活节点1
node.name: node-1

-- 允许外部IP访问
network.host: 0.0.0.0 # 根据实际情况修改，修改为0.0.0.0可以允许所有IP访问

-- 把这个注释先放开并修改
cluster.initial_master_nodes: ["node-1"]
````

放通防火墙端口

````Shell
 firewall-cmd --zone=public --add-port=9200/tcp --permanent
 firewall-cmd --reload
````

再次启动，报错

````
ERROR：[2] bootstrap checks failed
[1]:max file descriptors [4096] for elasticsearch process is too low,increase to at least[65536]
[2]:max virtual memory areas vm.max_map_count [65530] is too low,increase to at least [262144]
````

解决第一个错误：

````Shell
 vi /etc/security/limits.conf
````
````
	* soft nofile 65536
	* hard nofile 65536
	* soft nproc 65536
	* hard nproc 65536
````

解决第二个错误：

````Shell
vi /etc/sysctl.conf
````
````
# 添加如下配置
vm.max_map_count = 655360
````
````Shell
 sysctl -p
````

注销 elsearch 用户，重新登录并启动 elasticsearch
此时在浏览器访问http://1.15.39.162:9200/
![](image/sp220409_163725.png)


## 二、可视化Kibana
**1.下载**
下载 kibana，注意：kibana版本与elasticsearch版本号要一致

````Shell
 cd /opt
 wget https://artifacts.elastic.co/downloads/kibana/kibana-7.9.3-linux-x86_64.tar.gz
解压到当前目录
 tar -zxvf kibana-7.9.3-linux-x86_64.tar.gz
2. 更改 kibana-7.9.3-linux-x86_64 文件夹及内部文件的所属用户及组为elsearch，后续使用elsearch用户启动服务
 chown -R elsearch:elsearch kibana-7.9.3-linux-x86_64
````

**2.修改配置**

````Shell
修改 kibana 配置文件
vi kibana-7.9.3/config/kibana.yml
````
````
server.host: "1.15.39.162"
elasticsearch.host: ["http://1.15.39.162:9200"] #如果是同一台服务器，请使用内网IP
````

**3.开放防火墙端口**

````Shell
放通防火墙端口
 firewall-cmd --zone=public --add-port=5601/tcp --permanent
重新加载防火墙
 firewall-cmd --reload
````

**4.启动**

````Shell
cd /opt/kibana-7.9.3/bin/
./kibana  # 前台启动，接 ctrl + c 停止
./kibana &  # 后台启动
````

浏览器访问
![](image/sp220409_165755.png)


## 三、分词器
**1.下载**
下载地址：https://github.com/medcl/elasticsearch-analysis-ik/releases
注意：版本与elasticsearch版本号要一致

**2.解压**
解压，将解压后的elasticsearch文件夹拷贝到elasticsearch-7.9.3\\plugins下，并重命名文件夹为analysis-ik （其他名字也可以，目的是不要重名）

**3.重启elasticSearch**

**4.测试**
- 聪明分词法(ik_smart)
	- 最粗粒度的拆分，比如会将“五千年华夏”拆分为“五千年、华夏”
```Shell
[root@VM-4-15-centos ~]# curl -X GET -H "Content-Type: application/json"  "http://localhost:9200/_analyze?pretty=true" -d'{"text":"中华五千年 华夏","analyzer": "ik_smart"}';
{
  "tokens" : [
    {
      "token" : "中华",
      "start_offset" : 0,
      "end_offset" : 2,
      "type" : "CN_WORD",
      "position" : 0
    },
    {
      "token" : "五千年",
      "start_offset" : 2,
      "end_offset" : 5,
      "type" : "TYPE_CQUAN",
      "position" : 1
    },
    {
      "token" : "华夏",
      "start_offset" : 5,
      "end_offset" : 7,
      "type" : "CN_WORD",
      "position" : 2
    }
  ]
}
```

- 最大分词法(ik_max_word)
	- 将文本按最细粒度的组合来拆分，比如会将“中华五千年华夏”拆分为“五千年、五千、五千年华、华夏、千年华夏”，总之是可能的组合；
````Shell
[root@VM-4-15-centos ~]# curl -X GET -H "Content-Type: application/json"  "http://localhost:9200/_analyze?pretty=true" -d'{"text":"中华五千年 华夏","analyzer": "ik_max_word"}';
{
  "tokens" : [
    {
      "token" : "中华",
      "start_offset" : 0,
      "end_offset" : 2,
      "type" : "CN_WORD",
      "position" : 0
    },
    {
      "token" : "五千",
      "start_offset" : 2,
      "end_offset" : 4,
      "type" : "TYPE_CNUM",
      "position" : 1
    },
    {
      "token" : "千年",
      "start_offset" : 3,
      "end_offset" : 5,
      "type" : "CN_WORD",
      "position" : 2
    },
    {
      "token" : "年华",
      "start_offset" : 4,
      "end_offset" : 6,
      "type" : "CN_WORD",
      "position" : 3
    },
    {
      "token" : "年",
      "start_offset" : 4,
      "end_offset" : 5,
      "type" : "COUNT",
      "position" : 4
    },
    {
      "token" : "华夏",
      "start_offset" : 5,
      "end_offset" : 7,
      "type" : "CN_WORD",
      "position" : 5
    }
  ]
}
````

## 四、索引
`ElasticSearch` 是文档型数据库，索引（`Index`）定义了文档的逻辑存储和字段类型，每个索引可以包含多个文档类型，文档类型是文档的集合，文档以索引定义的逻辑存储模型，比如，指定分片和副本的数量，配置刷新频率，分配分析器等，存储在索引中的海量文档分布式存储在ElasticSearch集群中。

ElasticSearch是基于Lucene框架的全文搜索引擎，将所有文档的信息写入到倒排索引（Inverted Index）的数据结构中，倒排索引建立的是索引中词和文档之间的映射关系，在倒排索引中，数据是面向词（Term）而不是面向文档的。

注意：elasticsearch7默认不在支持指定索引类型，默认索引类型是_doc，如果想改变，则配置include_type_name: true 即可(这个没有测试，官方文档说的，无论是否可行，建议不要这么做，因为elasticsearch8后就不在提供该字段)

### 4.1 官方例子说明
```Shell
curl -X PUT "localhost:9200/twitter" -H 'Content-Type: application/json' -d'
{
    "settings" : {
        "index" : {
            "number_of_shards" : 3, 
            "number_of_replicas" : 2 
        }
    }
}
'
```
-  -d指定了你的参数，这里将这些参数放到了 `JSON` 文件中
- settings设置内容含义
![](image/sp220409_173801.png)

### 4.2 自定义索引
- 使用 `JSON` 文件创建索引  
	使用 -d‘@your jsonFile’指定你的 `JSON` 文件。下边我创建了一个索引名称为 `product`（可自己定义）的索引。
````Shell
curl -H "Content-Type: application/json" -X PUT "http://localhost:9200/twitter?pretty=true"  -d'@prod.json'
````

- 参数形式创建索引
````Shell
curl -H "Content-Type: application/json" -X PUT "http://localhost:9200/twitter?pretty=true"  -d'
{
    "settings" : {
        "index" : {
            "number_of_shards" : 3, 
            "number_of_replicas" : 2 
        }
    },  
    "mappings" : {
            "dynamic": false,
            "properties" : {
                "productid":{
                    "type" : "long"
                },  
                "name":{
                    "type":"text",
                    "index":true,
                    "analyzer":"ik_max_word"
                },  
                "short_name":{
                    "type":"text",
                    "index":true,
                    "analyzer":"ik_max_word"
                },  
                "desc":{
                    "type":"text",
                    "index":true,
                    "analyzer":"ik_max_word"
                }
            }
    }
}
'
````


### 4.3 查看索引
- 查看全部索引
````Shell
curl -H "Content-Type: application/json" -X GET "http://localhost:9200/_cat/indices?v"
````
![](image/sp220409_174443.png)

- 条件查询
````Shell
curl -H "Content-Type: application/json" -X GET "http://localhost:9200/twitter?pretty=true"
````
![](image/sp220409_174616.png)

### 4.4 修改索引
````Shell
curl -H "Content-Type: application/json" -X PUT "http://localhost:9200/twitter/_settings?pretty=true" -d'
{
     "number_of_replicas" : 3
} 
'
````
![](image/sp220409_175857.png)

### 4.5 删除索引
````Shell
curl -H "Content-Type: application/json" -X DELETE "http://localhost:9200/twitter?pretty=true"
````
![](image/sp220409_174927.png)

## 五、如何管理数据
## 六、集成Spring-boot
## 七、集群
**1.准备三台ElasticSearch**

**2.修改每台服务器的配置**
Node节点1配置：

````Shell
#Node节点1：
 
http.cors.enabled: true
http.cors.allow-origin: "*"
#节点1的配置信息：
#集群名称，保证唯一
cluster.name: my-elasticsearch
#节点名称，必须不一样
node.name: node-1
#必须为本机的ip地址
network.host: 127.0.0.1
#服务端口号，在同一机器下必须不一样
http.port: 9201
#集群间通信端口号，在同一机器下必须不一样
transport.tcp.port: 9301
#设置集群自动发现机器ip集合
discovery.zen.ping.unicast.hosts: ["127.0.0.1:9301","127.0.0.1:9302","127.0.0.1:9303"]
````

Node节点2配置：

````Shell
#Node节点2：
 
http.cors.enabled: true
http.cors.allow-origin: "*"
#节点1的配置信息：
#集群名称，保证唯一
cluster.name: my-elasticsearch
#节点名称，必须不一样
node.name: node-2
#必须为本机的ip地址
network.host: 127.0.0.1
#服务端口号，在同一机器下必须不一样
http.port: 9202
#集群间通信端口号，在同一机器下必须不一样
transport.tcp.port: 9302
#设置集群自动发现机器ip集合
discovery.zen.ping.unicast.hosts: ["127.0.0.1:9301","127.0.0.1:9302","127.0.0.1:9303"]
````

Node节点3配置：

````Shell
#Node节点3：
 
http.cors.enabled: true
http.cors.allow-origin: "*"
#节点1的配置信息：
#集群名称，保证唯一
cluster.name: my-elasticsearch
#节点名称，必须不一样
node.name: node-3
#必须为本机的ip地址
network.host: 127.0.0.1
#服务端口号，在同一机器下必须不一样
http.port: 9203
#集群间通信端口号，在同一机器下必须不一样
transport.tcp.port: 9303
#设置集群自动发现机器ip集合
discovery.zen.ping.unicast.hosts: ["127.0.0.1:9301","127.0.0.1:9302","127.0.0.1:9303"]
````

**3.启动各个节点服务器**

**4.集群测试**
只要连接集群中的任意节点，其操作方式与单机版本基本相同，改变的仅仅是存储的结构。
