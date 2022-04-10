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
### 5.1 添加数据
- 这里演示PUT方式为twitter索引添加数据，并且指定id，应当注意此处的默认类型为<font color=red>_doc</font>，还有一种就是采用POST方式添加数据，并且自动生成主键，本文就不再演示，请自行查阅相关材料。 

````Shell
curl -H "Content-Type: application/json" -X PUT "http://localhost:9200/twitter/_doc/1?pretty=true" -d'
{
    "productid" : 1,
    "name" : "测试添加索引产品名称",
    "short_name" : "测试添加索引产品短标题",
    "desc" : "测试添加索引产品描述"
}
'
````

执行返回结果如图，则添加数据成功。

![](image/sp220409_181150.png)

- 指定id为1，还可以加上参数op_type=create，这样在创建重复id时会报错导致创建失败，否则会更新该id的属性值。

````Shell
curl -H "Content-Type: application/json" -X PUT "http://localhost:9200/twitter/_doc/1?op_type=create&pretty=true" -d'
{
    "productid" : 1,
    "name" : "测试添加索引产品名称",
    "short_name" : "测试添加索引产品短标题",
    "desc" : "测试添加索引产品描述"
}
'
````

![](image/sp220409_181349.png)

### 5.2 基础查询
#### 5.2.1 查询所有

````Shell
curl -H "Content-Type: application/json" -X GET "http://localhost:9200/twitter/_search?pretty=true"
````

![](image/sp220409_181540.png)

#### 5.2 条件查询

条件查询会涉及到精确词查询、匹配查询、多条件查询、聚合查询四种，分别为"term"、"match"、"multi_match"、"multi_match"

- 按找数据的名称作为条件查询匹配

````Shell
curl -H "Content-Type: application/json" -X GET "http://localhost:9200/twitter/_search?pretty=true" -d'
{
    "query" : {
        "match" : { 
            "name" : "产品" 
        }
    }
}
'
````

![](image/sp220409_181738.png)

- 按找数据的标识作为条件查询匹配

````Shell
curl -H "Content-Type: application/json" -X GET "http://localhost:9200/twitter/_search?pretty=true" -d'
{
    "query" : {
        "match" : { 
            "productid" : 100
        }
    }
}
'
````

![](image/sp220409_182144.png)

- 多条件匹配

选择匹配desc、short_name列作为多条件

````Shell
curl -H "Content-Type: application/json" -X GET "http://localhost:9200/twitter/_search?pretty=true" -d'
{
    "query" : {
        "multi_match" : { 
            "query":"产品",
            "fields" : ["desc","short_name"]
        }
    }
}
'
````

#### 5.3 高级条件查询

##### 5.3.1 权重boost查询

指定一个boost值来控制每个查询子句的相对权重，该值默认为1。一个大于1的boost会增加该查询子句的相对权重。  

索引映射定义的时候指定boost在elasticsearch5之后已经弃用。建议在查询的时候使用。

````Shell
curl -H "Content-Type: application/json" -X GET "http://localhost:9200/twitter/_search?pretty=true" -d'
{
    "query": {
        "match" : {
            "title": {
                "query": "quick brown fox",
                "boost": 2
            }
        }
    }
}
'
````

##### 5.3.2 过滤coerce查询

数据不总是我们想要的，由于在转换JSON body为真正JSON 的时候,整型数字5有可能会被写成字符串"5"或者浮点数5.0。coerce属性可以用来清除脏数据。  
一般在以下场景中：

- 字符串会被强制转换为整数
- 浮点数被强制转换为整数

**1.创建索引**

````Shell
curl -H "Content-Type: application/json" -X PUT "http://localhost:9200/coerce_demo?pretty=true"  -d'
{
    "settings" : {
        "index" : {
            "number_of_shards" : 3, 
            "number_of_replicas" : 2 
        }
    },  
    "mappings" : {
            "properties" : {
                "col_1":{
                    "type" : "integer"
                },  
                "col_2":{
                    "type":"integer",
                    "coerce": false
                }
            }
    }
}
'
````

**2.创建第一个数据**
````Shell
curl -H "Content-Type: application/json" -X PUT "http://localhost:9200/coerce_demo/_doc/1?pretty=true" -d'
{
    "col_1" : "20"
}
'
````

结果为成功，说明col_1列数据没问题。

**3.创建第二个数据**

````Shell
curl -H "Content-Type: application/json" -X PUT "http://localhost:9200/coerce_demo/_doc/1?pretty=true" -d'
{
    "col_2" : "20"
}
'
````

![](image/sp220409_183101.png)

由于不能被格式化，数据新增失败。

##### 5.3.3 copy_to

copy_to允许你创造自定义超级字段_all. 也就是说，多字段的取值被复制到一个字段并且取值所有字段的取值组合, 并且可以当成一个单独的字段查询.  
如，first_name和last_name可以合并为full_name字段。

**1.定义索引**

````Shell
curl -H "Content-Type: application/json" -X PUT "http://localhost:9200/idx_copy_to?pretty=true"  -d'
{
    "settings" : {
        "index" : {
            "number_of_shards" : 3, 
            "number_of_replicas" : 2 
        }
    },  
    "mappings" : {
            "properties" : {
                "first_name":{
                    "type" : "text",
                    "copy_to": "full_name"
                },  
                "last_name":{
                    "type":"text",
                    "copy_to": "full_name"
                },
                "full_name":{
                    "type": "text"
                }
            }
    }
}
'
````

**2.新增数据**

````Shell
curl -H "Content-Type: application/json" -X PUT "http://localhost:9200/idx_copy_to/_doc/1?pretty=true" -d'
{
    "first_name" : "jack",
    "last_name" : "Rose"
}
'
````

**3.查询数据**

````Shell
curl -H "Content-Type: application/json" -X GET "http://localhost:9200/idx_copy_to/_search?pretty=true" -d'
{
    "query" : {
        "match": {
            "full_name": { 
                "query": "jack Rose",
                "operator": "and"
            }
        }
    }
}
'
````

从下图中得知first_name和 last_name字段取值都被复制到 full_name 字段。

![](image/sp220409_184912.png)

##### 5.3.4 doc_values

是为了加快排序、聚合操作，在建立倒排索引的时候，额外增加一个列式存储映射，是一个空间换时间的做法。默认是开启的，对于确定不需要聚合或者排序的字段可以关闭。

````Shell
curl -H "Content-Type: application/json" -X PUT "http://localhost:9200/idx_doc_val?pretty=true"  -d'
{
    "settings" : {
        "index" : {
            "number_of_shards" : 3, 
            "number_of_replicas" : 2 
        }
    },  
    "mappings" : {
            "properties" : {
                "first_name":{
                    "type" : "text"
                },  
                "last_name":{
                    "type":"text",
                    "doc_values": false
                }
            }
    }
}
'
````

##### 5.3.5 dynamic

默认情况下，字段可以自动添加到文档或者文档的内部对象，elasticsearch也会自动索引映射字段。

````Shell
curl -H "Content-Type: application/json" -X PUT "http://localhost:9200/idx_dynamic?pretty=true"  -d'
{
    "settings" : {
        "index" : {
            "number_of_shards" : 3, 
            "number_of_replicas" : 2 
        }
    },  
    "mappings" : {
            "properties" : {
                "first_name":{
                    "type" : "text"
                },  
                "last_name":{
                    "type":"text",
                    "doc_values": false
                }
            }
    }
}
'
````

## 六、集成Spring-boot

### 6.1 SpringBoot集成

#### 6.1.1 POM配置

我这边选择 **elasticsearch-rest-high-level-client** 方式来集成

```xml
<!-- elasticsearch start -->  
<dependency>  
 <groupId>org.elasticsearch.client</groupId>  
 <artifactId>elasticsearch-rest-client</artifactId>  
</dependency>  
<dependency>  
 <groupId>org.elasticsearch.client</groupId>  
 <artifactId>elasticsearch-rest-high-level-client</artifactId>  
</dependency>  
<!-- elasticsearch end -->
```

#### 6.1.2 yml配置
```yml
# ElasticSearch配置  
es:  
  host: 1.15.39.162  
  port: 9200
```

这里定义 `es` 节点下即 `elasticsearch` 的地址端口信息，修改为自己的即可。

#### 6.1.3 核心操作类

为了规范索引管理，这里将所有的操作都封装成一个基类，实现对索引的增删改查。同时还集成了对数据的单个以及批量的插入以及删除。避免针对每个索引都自己写一套实现，杜绝代码的冗余，同时这样的集成对代码的结构本身也是低侵入性。

```java
import com.alibaba.fastjson.JSON;
import lombok.extern.slf4j.Slf4j;
import org.elasticsearch.action.admin.indices.delete.DeleteIndexRequest;
import org.elasticsearch.action.bulk.BulkRequest;
import org.elasticsearch.action.delete.DeleteRequest;
import org.elasticsearch.action.index.IndexRequest;
import org.elasticsearch.action.search.SearchRequest;
import org.elasticsearch.action.search.SearchResponse;
import org.elasticsearch.action.support.IndicesOptions;
import org.elasticsearch.client.RequestOptions;
import org.elasticsearch.client.RestHighLevelClient;
import org.elasticsearch.client.indices.CreateIndexRequest;
import org.elasticsearch.client.indices.CreateIndexResponse;
import org.elasticsearch.client.indices.GetIndexRequest;
import org.elasticsearch.common.settings.Settings;
import org.elasticsearch.common.xcontent.XContentType;
import org.elasticsearch.index.query.QueryBuilder;
import org.elasticsearch.index.reindex.DeleteByQueryRequest;
import org.elasticsearch.search.SearchHit;
import org.elasticsearch.search.builder.SearchSourceBuilder;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.stereotype.Component;
import sun.rmi.runtime.Log;
import xyz.wongs.weathertop.base.entiy.ElasticEntity;
import java.util.ArrayList;
import java.util.Collection;
import java.util.List;
@Slf4j
@Component
public class BaseElasticDao {

    @Autowired
    RestHighLevelClient restHighLevelClient;
    
    /**
	 * 创建索引
	 *
     * @param idxName   索引名称
     * @param idxSQL    索引描述
     * @return void
     * @throws
     * @since
     */
    public void createIndex(String idxName,String idxSQL){
        try {
        
            if (!this.indexExist(idxName)) {
                log.error(" idxName={} 已经存在,idxSql={}",idxName,idxSQL);
                return;
            }
            CreateIndexRequest request = new CreateIndexRequest(idxName);
            buildSetting(request);
            request.mapping(idxSQL, XContentType.JSON);
            //request.settings() 手工指定Setting
            CreateIndexResponse res = restHighLevelClient.indices().create(request, RequestOptions.DEFAULT);
            if (!res.isAcknowledged()) {
                throw new RuntimeException("初始化失败");
            }
        } catch (Exception e) {
            e.printStackTrace();
            System.exit(0);
        }
    }
    
    /** 
     * 断某个index是否存在
     * 
     * @param idxName index名
     * @return boolean
     * @throws
     */
    public boolean indexExist(String idxName) throws Exception {
        GetIndexRequest request = new GetIndexRequest(idxName);
        request.local(false);
        request.humanReadable(true);
        request.includeDefaults(false);
        request.indicesOptions(IndicesOptions.lenientExpandOpen());
        return restHighLevelClient.indices().exists(request, RequestOptions.DEFAULT);
    }
    
    /** 
     * 设置分片
     * 
     * @param request
     * @return void
     * @throws
     */
    public void buildSetting(CreateIndexRequest request){
        request.settings(Settings.builder().put("index.number_of_shards",3)
                .put("index.number_of_replicas",2));
    }
    
    /**
     * 
     * @param idxName index
     * @param entity    对象
     * @return void
     * @throws
     */
    public void insertOrUpdateOne(String idxName, ElasticEntity entity) {
        IndexRequest request = new IndexRequest(idxName);
        request.id(entity.getId());
        request.source(JSON.toJSONString(entity.getData()), XContentType.JSON);
        try {
            restHighLevelClient.index(request, RequestOptions.DEFAULT);
        } catch (Exception e) {
            throw new RuntimeException(e);
        }
    }
    
    /** 
     * 批量插入数据
     * @param idxName index
     * @param list 带插入列表
     * @return void
     * @throws
     */
    public void insertBatch(String idxName, List<ElasticEntity> list) {
        BulkRequest request = new BulkRequest();
        list.forEach(item -> request.add(new IndexRequest(idxName).id(item.getId())
                .source(JSON.toJSONString(item.getData()), XContentType.JSON)));
        try {
            restHighLevelClient.bulk(request, RequestOptions.DEFAULT);
        } catch (Exception e) {
            throw new RuntimeException(e);
        }
    }
    
    /** 
     * 批量删除
     * 
     * @param idxName index
     * @param idList    待删除列表
     * @return void
     * @throws
     */
    public <T> void deleteBatch(String idxName, Collection<T> idList) {
        BulkRequest request = new BulkRequest();
        idList.forEach(item -> request.add(new DeleteRequest(idxName, item.toString())));
        try {
            restHighLevelClient.bulk(request, RequestOptions.DEFAULT);
        } catch (Exception e) {
            throw new RuntimeException(e);
        }
    }
    
    /**
     * 查询
     * 
     * @param idxName index
     * @param builder   查询参数
     * @param c 结果类对象
     * @return java.util.List<T>
     * @throws
     */
    public <T> List<T> search(String idxName, SearchSourceBuilder builder, Class<T> c) {
        SearchRequest request = new SearchRequest(idxName);
        request.source(builder);
        try {
            SearchResponse response = restHighLevelClient.search(request, RequestOptions.DEFAULT);
            SearchHit[] hits = response.getHits().getHits();
            List<T> res = new ArrayList<>(hits.length);
            for (SearchHit hit : hits) {
                res.add(JSON.parseObject(hit.getSourceAsString(), c));
            }
            return res;
        } catch (Exception e) {
            throw new RuntimeException(e);
        }
    }
    
    /** 
     * 删除index
     * @param idxName
     * @return void
     * @throws
     */
    public void deleteIndex(String idxName) {
        try {
            if (!this.indexExist(idxName)) {
                log.error(" idxName={} 已经存在",idxName);
                return;
            }
            restHighLevelClient.indices().delete(new DeleteIndexRequest(idxName), RequestOptions.DEFAULT);
        } catch (Exception e) {
            throw new RuntimeException(e);
        }
    }
    
    /**
     * 
     * @param idxName
     * @param builder
     * @return void
     * @throws
     */
    public void deleteByQuery(String idxName, QueryBuilder builder) {
        DeleteByQueryRequest request = new DeleteByQueryRequest(idxName);
        request.setQuery(builder);
        //设置批量操作数量,最大为10000
        request.setBatchSize(10000);
        request.setConflicts("proceed");
        try {
            restHighLevelClient.deleteByQuery(request, RequestOptions.DEFAULT);
        } catch (Exception e) {
            throw new RuntimeException(e);
        }
    }
}
```

### 6.2 实战
[相关代码](https://gitee.com/donwei/spring-boot-plus)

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
