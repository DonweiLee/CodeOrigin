### 一、Nginx负载均衡算法

**1、轮询（Round Robin）**

每个请求按时间顺序逐一分配到不同的后端服务，如果后端某台服务器死机，自动剔除故障系统，使用户访问不受影响。

例如：

```bash
upstream backend_servers { 
	server 192.168.0.1; 
	server 192.168.0.2; 
}

server { 
	listen 80; 
	server_name example.com; 
	location / { 
		proxy_pass http://backend_servers; 
		proxy_set_header Host $host; 
		proxy_set_header X-Real-IP $remote_addr; 
		proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for; 
	} 
}
```

在这个示例中，我们定义了一个名为 backend_servers 的 upstream 块，其中包含三台后端服务器。然后，在 server 块中，我们将 HTTP 请求转发到 backend_servers 这个 upstream 中的多个服务器上，并设置了一些自定义的 HTTP 头部信息，以便后端服务器能够获取客户端的真实 IP 地址和其他相关信息。

以上示例使用的是默认的轮询（round-robin）负载均衡算法，即每个请求将依次分配给不同的后端服务器。如果需要使用其他负载均衡算法，可以在 upstream 块中进行相应的配置。

**2、加权轮询（Weighted Round Robin）**

weight的值越大分配到的访问概率越高，主要用于后端每台服务器性能不均衡的情况下。或者仅仅为在主从的情况下设置不同的权值，达到合理有效的地利用主机资源。

指定轮询几率，weight和访问比率成正比，用于后端服务器性能不均的情况。 例如：

```bash
upstream backend { 
	server backend1.example.com weight=3; 
	server backend2.example.com weight=1; 
	server backend3.example.com weight=1; 
}

server { 
	listen 80; 
	server_name example.com; 
	location / { 
		proxy_pass http://backend; 
	} 
}
```

在上面的配置中，我们给 backend1.example.com 设置了权重值为 3，即每次请求被分配到这台服务器的概率是其他服务器的三倍；backend2.example.com 和backend3.example.com 的权重值为 1。

注：如果没有设置权重值，默认情况下每个服务器的权重值都是 1。如果所有服务器的权重值相等，那么加权轮询就变成了普通轮询。

**3、IP 哈希（IP Hash）**

每个请求按访问IP的哈希结果分配，使来自同一个IP的访客固定访问一台后端服务器，并且可以有效解决动态网页存在的session共享问题。

每个请求按访问ip的hash结果分配，这样每个访客固定访问一个后端服务器，可以解决session的问题。 例如：

```bash
upstream backend { 
	ip_hash; 
	server backend1.example.com; 
	server backend2.example.com; 
	server backend3.example.com; 
}

server { 
	listen 80; 
	server_name example.com; 
	location / { 
		proxy_pass http://backend; 
	} 
}
```

在这个配置中，upstream 块中的 ip_hash 指令启用了 IP 哈希算法。当有请求到达时，Nginx 会根据客户端的 IP 地址计算哈希值，并使用该哈希值来选择后端服务器。IP 哈希算法会根据客户端的 IP 地址将请求定向到后端服务器，这样相同 IP 的请求每次都会被发送到同一台后端服务器上，这对于某些需要保持会话的应用非常有用

**4、最少连接（Least Connections）**

我们只需要在upstream 块中添加 least_conn 指令就可以使用最少连接算法了。例如：

```bash
upstream backend { 
	least_conn; 
	server backend1.example.com; 
	server backend2.example.com; 
	server backend3.example.com; 
}

server { 
	listen 80; 
	server_name example.com; 
	location / { 
		proxy_pass http://backend; 
	} 
}
```

使用了最少连接算法之后，当有请求到达时，Nginx 就会选择当前连接数最少的后端服务器来处理请求。

使用最少连接算法时，Nginx 会动态地根据连接数来决定将请求分发给哪台服务器，从而实现负载均衡。这样可以使得请求更加均衡地分布到后端服务器上，并且可以根据服务器的性能自动调整负载。

需要注意的是，最少连接算法侧重于连接数，而不是服务器的处理能力。如果后端服务器的处理能力相差较大，可能会导致请求分配不均衡。因此，在使用最少连接算法时，要确保后端服务器的性能相对一致。


**5、fair**（第三方）

比 weight、ip_hash更加智能的负载均衡算法，fair算法可以根据页面大小和加载时间长短智能地进行负载均衡，也就是根据后端服务器的响应时间 来分配请求，响应时间短的优先分配。Nginx本身不支持fair，如果需要这种调度算法，则必须安装upstream_fair模块。

按后端服务器的响应时间来分配请求，响应时间短的优先分配。 例如：

```bash
upstream backend { 
	server 192.168.0.1:88; 
	server 192.168.0.2:80; 
	fair; 
}

server { 
	listen 80; 
	server_name example.com; 
	location / { 
		proxy_pass http://backend; 
	} 
}
```

**6、url_hash**（第三方）

按访问的URL的哈希结果来分配请求，使每个URL定向到一台后端服务器，可以进一步提高后端缓存服务器的效率。Nginx本身不支持url_hash，如果需要这种调度算法，则必须安装Nginx的hash软件包。

按访问url的hash结果来分配请求，使每个url定向到同一个后端服务器，后端服务器为缓存时比较有效。

> 注意：在upstream中加入hash语句，server语句中不能写入weight等其他的参数，hash_method是使用的hash算法。

例如：

```bash
upstream backend { 
	server 192.168.0.1:88; 
	server 192.168.0.2:80; 
	hash $request_uri; 
	hash_method crc32; 
}

server { 
	listen 80; 
	server_name example.com; 
	location / { 
		proxy_pass http://backend; 
	} 
}
```

### 二、Nginx负载均衡调度状态

在Nginx upstream模块中，可以设定每台后端服务器在负载均衡调度中的状态，常用的状态有：

1. down，表示当前的server暂时不参与负载均衡
2. weight 默认为1，weight越大，负载的权重就越大。
3. backup，预留的备份机器。当其他所有的非backup机器出现故障或者忙的时候，才会请求backup机器，因此这台机器的访问压力最低
4. max_fails，允许请求失败的次数，默认为1，当超过最大次数时，返回proxy_next_upstream模块定义的错误。
5. fail_timeout，请求失败超时时间，在经历了max_fails次失败后，暂停服务的时间。max_fails和fail_timeout可以一起使用。

例如：

```bash
upstream bakend{ 
	ip_hash; 
	server 192.168.0.1:90 down; 
	server 192.168.0.1:80 weight=2; 
	server 192.168.0.2:90; 
	server 192.168.0.2:80 backup; 
}
```