# RabbitMQ
## 一、消息中间件的作用

1. 异步处理,提高响应速度  
2. 应用解耦  
3. 流量削峰

## 二、为什么选择RabbitMQ？

想要知道为什么选择RabbitMQ,就需要先了解一些关于消息队列的专业知识：  
一）消息服务规范  
 1、**JMS(java message service) java消息服务**: 基于jvm消息代理的规范,如ActiveMQ,HornetMQ就是JMS实现。  
 2、**AMQP(Advanced Message Queuing Protocol)高级消息队列协议**: 是一个消息代理的规范,兼容JMS,RabbtisMQ是AMQP的实现。  
二）两者的区别  
 1、AMQP是跨语言，跨平台,JMS不是，只能用于Java平台  
 2、JMS只提供了两种消息模型即: 点对点,发布订阅,AMQP提供了五种消息模型  
 3、JMS支持多种消息类型,AMQP支持字节数组类型

总结: 考虑到现在流行的微服务开发,不同微服务可能使用的是不同的语言开发,综合考虑选择RabbitMQ消息队列,因为它是AMQP规范的一个实现,可以达到跨平台、跨语言。
 
 
## 三、六种消息模型

**① 基本消息模型：**

![](images/610232537261.png)

在上图的模型中，有以下概念：
-   P：生产者，也就是要发送消息的程序
-   C：消费者：消息的接受者，会一直等待消息到来。
-   queue：消息队列，图中红色部分。可以缓存消息；生产者向其中投递消息，消费者从其中取出消息。

**消息确认机制（ACK）**

RabbitMQ怎么知道消息被接收了呢？

如果消费者领取消息后，还没执行操作就挂掉了呢？或者抛出了异常？消息消费失败，但是RabbitMQ无从得知，这样消息就丢失了！

因此，RabbitMQ有一个ACK机制。当消费者获取消息后，会向RabbitMQ发送回执ACK，告知消息已经被接收。不过这种回执ACK分两种情况：
-   自动ACK：消息一旦被接收，消费者自动发送ACK
-   手动ACK：消息接收后，不会发送ACK，需要手动调用

大家觉得哪种更好呢？

这需要看消息的重要性：
-   如果消息不太重要，丢失也没有影响，那么自动ACK会比较方便
-   如果消息非常重要，不容丢失。那么最好在消费完成后手动ACK，否则接收消息后就自动ACK，RabbitMQ就会把消息从队列中删除。如果此时消费者宕机，那么消息就丢失了。

**② work消息模型**

工作队列或者竞争消费者模式（能者多劳）

![](images/611201227139.png)

work queues与入门程序相比，多了一个消费端，两个消费端共同消费同一个队列中的消息，但是一个消息只能被一个消费者获取。

**③ Publish/subscribe（交换机类型：Fanout，也称为广播 ）**

Publish/subscribe模型示意图 ：

![](images/611200955466.png)

**④Routing 路由模型（交换机类型：direct）**

Routing模型示意图：

![](images/611151532501.png)

P：生产者，向Exchange发送消息，发送消息时，会指定一个routing key。  
X：Exchange（交换机），接收生产者的消息，然后把消息递交给 与routing key完全匹配的队列  
C1：消费者，其所在队列指定了需要routing key 为 error 的消息  
C2：消费者，其所在队列指定了需要routing key 为 info、error、warning 的消息

**⑤Topics 通配符模式（交换机类型：topics）**

Topics模型示意图：

![](images/611154905286.png)

每个消费者监听自己的队列，并且设置带统配符的routingkey,生产者将消息发给broker，由交换机根据routingkey来转发消息到指定的队列。

Routingkey一般都是有一个或者多个单词组成，多个单词之间以“.”分割，例如：inform.sms

通配符规则：  
\#：匹配一个或多个词  
*：匹配不多不少恰好1个词

**⑥RPC**

RPC模型示意图：

![](images/611200118579.png)

基本概念：
Callback queue 回调队列，客户端向服务器发送请求，服务器端处理请求后，将其处理结果保存在一个存储体中。而客户端为了获得处理结果，那么客户在向服务器发送请求时，同时发送一个回调队列地址reply_to。

Correlation id 关联标识，客户端可能会发送多个请求给服务器，当服务器处理完后，客户端无法辨别在回调队列中的响应具体和那个请求时对应的。为了处理这种情况，客户端在发送每个请求时，同时会附带一个独有correlation_id属性，这样客户端在回调队列中根据correlation_id字段的值就可以分辨此响应属于哪个请求。

流程说明：
-   当客户端启动的时候，它创建一个匿名独享的回调队列。
-   在 RPC 请求中，客户端发送带有两个属性的消息：一个是设置回调队列的 reply_to 属性，另一个是设置唯一值的 correlation_id 属性。
-   将请求发送到一个 rpc_queue 队列中。
-   服务器等待请求发送到这个队列中来。当请求出现的时候，它执行他的工作并且将带有执行结果的消息发送给 reply_to 字段指定的队列。
-   客户端等待回调队列里的数据。当有消息出现的时候，它会检查 correlation_id 属性。如果此属性的值与请求匹配，将它返回给应用

## 四、问题

**如何避免消息堆积？**  
1）采用workqueue，多个消费者监听同一队列。  
2）接收到消息以后，而是通过线程池，异步消费。  
  
**如何避免消息丢失？**  
1）消费者的ACK机制。可以防止消费者丢失消息。但是，如果在消费者消费之前，MQ就宕机了，消息就没了？  
2）可以将消息进行持久化。要将消息持久化，前提是：队列、Exchange都持久化

## 五、Spring整合RibbitMQ

下面还是模拟注册服务当用户注册成功后，向短信和邮件服务推送消息的场景

搭建SpringBoot环境

创建两个工程 mq-rabbitmq-producer和mq-rabbitmq-consumer，分别配置1、2、3（第三步本例消费者用注解形式，可以不用配）

#### 1、添加AMQP的启动器：

```XML
<dependency>
	<groupId>org.springframework.bootgroupId>
	<artifactId>spring-boot-starter-amqpartifactId>
</dependency>
<dependency>
	<groupId>org.springframework.bootgroupId>
	<artifactId>spring‐boot‐starter‐testartifactId>
</dependency>
```

#### 2、在application.yml中添加RabbitMQ的配置：

```YAML
server:
	port: 10086
spring:
	application:
		name: mq-rabbitmq-producer
	rabbitmq:
		host: 192.168.1.103
		port: 5672
		username: kavito
		password: 123456
		virtualHost: /kavito
	template:
		retry:
			enabled: true
			initial-interval: 10000ms
			max-interval: 300000ms
			multiplier: 2
		exchange: topic.exchange
		publisher-confirms: true
```

属性说明： 
-   template：有关AmqpTemplate的配置
	-   retry：失败重试
		-   enabled：开启失败重试
		-   initial-interval：第一次重试的间隔时长
		-   max-interval：最长重试间隔，超过这个间隔将不再重试
		-   multiplier：下次重试间隔的倍数，此处是2即下次重试间隔是上次的2倍
	-   exchange：缺省的交换机名称，此处配置后，发送消息如果不指定交换机就会使用这个
	-   publisher-confirms：生产者确认机制，确保消息会正确发送，如果发送失败会有错误回执，从而触发重试
当然如果consumer只是接收消息而不发送，就不用配置template相关内容。

#### 3、定义RabbitConfig配置类，配置Exchange、Queue、及绑定交换机。

```Java
@Configuration  
public class RabbitmqConfig {  
    public static final String QUEUE_EMAIL = "queue_email";//email队列  
    public static final String QUEUE_SMS = "queue_sms";//sms队列  
    public static final String EXCHANGE_NAME="topic.exchange";//topics类型交换机  
    public static final String ROUTINGKEY_EMAIL="topic.#.email.#";  
    public static final String ROUTINGKEY_SMS="topic.#.sms.#";  
  
    //声明交换机  
    @Bean(EXCHANGE_NAME)  
    public Exchange exchange(){  
        //durable(true) 持久化，mq重启之后交换机还在  
        return ExchangeBuilder.topicExchange(EXCHANGE_NAME).durable(true).build();  
    }  
  
    //声明email队列  
    /*  
     *   new Queue(QUEUE_EMAIL,true,false,false)     *   durable="true" 持久化 rabbitmq重启的时候不需要创建新的队列  
     *   auto-delete 表示消息队列没有在使用时将被自动删除 默认是false  
     *   exclusive  表示该消息队列是否只在当前connection生效,默认是false  
     */    @Bean(QUEUE_EMAIL)  
    public Queue emailQueue(){  
        return new Queue(QUEUE_EMAIL);  
    }  
    //声明sms队列  
    @Bean(QUEUE_SMS)  
    public Queue smsQueue(){  
        return new Queue(QUEUE_SMS);  
    }  
  
    //ROUTINGKEY_EMAIL队列绑定交换机，指定routingKey  
    @Bean  
    public Binding bindingEmail(@Qualifier(QUEUE_EMAIL) Queue queue,  
                                @Qualifier(EXCHANGE_NAME) Exchange exchange){  
        return BindingBuilder.bind(queue).to(exchange).with(ROUTINGKEY_EMAIL).noargs();  
    }  
    //ROUTINGKEY_SMS队列绑定交换机，指定routingKey  
    @Bean  
    public Binding bindingSMS(@Qualifier(QUEUE_SMS) Queue queue,  
                              @Qualifier(EXCHANGE_NAME) Exchange exchange){  
        return BindingBuilder.bind(queue).to(exchange).with(ROUTINGKEY_SMS).noargs();  
    }  
  
}
```

**生产者(mq-rabbitmq-producer)**
为了方便测试，我直接把生产者代码放工程测试类：发送routing key是"topic.sms.email"的消息，那么mq-rabbitmq-consumer下那些监听的（与交换机(topic.exchange)绑定，并且订阅的routingkey中匹配了"topic.sms.email"规则的） 队列就会收到消息。

```Java
@SpringBootTest  
@RunWith(SpringRunner.class)  
public class Send {  
  
    @Autowired  
    RabbitTemplate rabbitTemplate;  
  
    @Test  
    public void sendMsgByTopics(){  
  
        /**  
         * 参数：  
         * 1、交换机名称  
         * 2、routingKey  
         * 3、消息内容  
         */  
        for (int i=0;i<5;i++){  
            String message = "恭喜您，注册成功！userid="+i;  
			rabbitTemplate.convertAndSend(RabbitmqConfig.EXCHANGE_NAME,"topic.sms.email",message);  
            System.out.println(" [x] Sent '" + message + "'");  
        }  
  
    }  
}
```

运行测试类发送5条消息：

![](images/612112420397.png)

web管理界面： 可以看到已经创建了交换机以及queue_email、queue_sms 2个队列，并且向这两个队列分别发送了5条消息

![](images/612125827992.png)

![](images/612115104481.png)

 **消费者(mq-rabbitmq-consumer)**
 编写一个监听器组件，通过注解配置消费者队列，以及队列与交换机之间绑定关系。（也可以像生产者那样通过配置类配置）

在SpringAmqp中，对消息的消费者进行了封装和抽象。一个JavaBean的方法，只要添加`@RabbitListener`注解，就可以成为了一个消费者。

```Java
public class ReceiveHandler {  
  
    //监听邮件队列  
    @RabbitListener(bindings = @QueueBinding(  
            value = @Queue(value = "queue_email", durable = "true"),  
            exchange = @Exchange(  
                    value = "topic.exchange",  
                    ignoreDeclarationExceptions = "true",  
                    type = ExchangeTypes.TOPIC  
            ),  
            key = {"topic.#.email.#","email.*"}))  
    public void rece_email(String msg){  
        System.out.println(" [邮件服务] received : " + msg + "!");  
    }  
  
    //监听短信队列  
    @RabbitListener(bindings = @QueueBinding(  
            value = @Queue(value = "queue_sms", durable = "true"),  
            exchange = @Exchange(  
                    value = "topic.exchange",  
                    ignoreDeclarationExceptions = "true",  
                    type = ExchangeTypes.TOPIC  
            ),  
            key = {"topic.#.sms.#"}))  
    public void rece_sms(String msg){  
        System.out.println(" [短信服务] received : " + msg + "!");  
    }  
}
```

属性说明： 
-   @Componet：类上的注解，注册到Spring容器
-   @RabbitListener：方法上的注解，声明这个方法是一个消费者方法，需要指定下面的属性：
	-   bindings：指定绑定关系，可以有多个。值是@QueueBinding的数组。
		- @QueueBinding包含下面属性：
			-   value：这个消费者关联的队列。值是@Queue，代表一个队列
			-   exchange：队列所绑定的交换机，值是@Exchange类型
			-   key：队列和交换机绑定的RoutingKey，可指定多个

**启动mq-rabbitmq-comsumer项目**
![](images/612113450136.png)

ok,邮件服务和短息服务接收到消息后，就可以各自开展自己的业务了。