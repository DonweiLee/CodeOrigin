# SpringBoot自动装配原理

> 早期的`Spring`项目需要添加需要配置繁琐的`xml`,比如`MVC`、事务、数据库连接等繁琐的配置。`Spring Boot`的出现就无需这些繁琐的配置，因为`Spring Boot`基于**约定大于配置**的理念，在项目启动时候，将约定的配置类自动配置到`IOC`容器里。这些都因为`Spring Boot`有自动配置的特性。

## Sping Boot 如何实现自动配置

`Spring Boot`都需要创建一个`mian`启动类，而启动类都含有`@SpringBootApplication`注解，从启动类，一步步探索源码。

### @SpringBootApplication注解

`Spring Boot` 启动类上都有一个 `@SpringBootApplication`注解：

![](image/sp250402_222950.png)

### @EnableAutoConfiguration注解

`@SpringBootApplication` 里面有 `@EnableAutoConfiguration` 的注解：

![](image/sp250402_223038.png)

### AutoConfigurationImportSelector类

`@EnableAutoConfiguration`注解导入`AutoConfigurationImportSelector`类：

![](image/sp250402_223157.png)

### selectImports()方法

`AutoConfigurationImportSelector`类找到 `selectImports` 方法，里面有`getAutoConfigurationEntry`方法：

![](image/sp250402_223334.png)

### SpringFactoriesLoader.loadFactoryNames() 方法

`getAutoConfigurationEntry`方法通过`SpringFactoriesLoader.loadFactoryNames()` 扫描所有含有`META-INF/spring.factories`的`jar`包：

![](image/sp250402_223413.png)

![](image/sp250402_223457.png)

![](image/sp250402_223811.png)

`spring-boot-autoconfigure-xxx.jar`项目包含`META-INF/spring.factories`文件，`spring.factories`是一个键值对的形式，扫描该文件下`@EnableAutoConfiguration`对应类：

![](image/sp250402_224003.png)

> 自动配置主要由`@EnableAutoConfiguration`实现，添加了`@EnableAutoConfiguration`注解，会导入`AutoConfigurationImportSelector`类，里面的`selectImports`方法通过`SpringFactoriesLoader.loadFactoryNames()`扫描所有含有`META-INF/spring.factories`的`jar`包,将对应`key`为`@EnableAutoConfiguration`注解全名对应的`value`类全部装配到`IOC`容器中。


## 自动配置原理

### 原理流程汇总

从上面查看的源码，可以知道`Spring Boot`自动配置主要是`@EnableAutoConfiguration`实现的，`@EnableAutoConfiguration`注解导入`AutoConfigurationImportSelector`类,通过`selectImports`方法调用`SpringFactoriesLoader.loadFactoryNames()`扫描所有含有`META-INF/spring.factories`文件的`jar`包，将`spring.factories`文件中`@EnableAutoConfiguration`对应的类注入到`IOC`容器中。

这些属性自动配置到`IOC`之后就无需自己手动配置`bean`了，`Spring Boot`中的`约定大于配置`理念，约定是将需要的配置以约定的方式添加到`IOC`容器中。

### 自动配置生效条件

那是不是`spring.factories`文件对应的配置都会加载到`IOC`容器中？比如下面的`Kafka`自动配置类：

```java
@Configuration
@ConditionalOnClass(KafkaTemplate.class)
@EnableConfigurationProperties(KafkaProperties.class)
@Import({ KafkaAnnotationDrivenConfiguration.class, KafkaStreamsAnnotationDrivenConfiguration.class })
public class KafkaAutoConfiguration {

	private final KafkaProperties properties;

	private final RecordMessageConverter messageConverter;

	public KafkaAutoConfiguration(KafkaProperties properties, ObjectProvider<RecordMessageConverter> messageConverter) {
		this.properties = properties;
		this.messageConverter = messageConverter.getIfUnique();
	}

	@Bean
	@ConditionalOnMissingBean(KafkaTemplate.class)
  public KafkaTemplate<?, ?> kafkaTemplate(ProducerFactory<Object, Object> kafkaProducerFactory,
			ProducerListener<Object, Object> kafkaProducerListener) {
      ....
      }

```

其中有几个注解：

```java
@ConditionalOnClass
@ConditionalOnMissingBean
```

有兴趣的童鞋可以详细了解下 Spring Boot 提供的条件注解

- `@ConditionalOnBean`：当容器里有指定 Bean 的条件下
- `@ConditionalOnMissingBean`：当容器里没有指定 Bean 的情况下
- `@ConditionalOnSingleCandidate`：当指定 Bean 在容器中只有一个，或者虽然有多个但是指定首选 Bean
- `@ConditionalOnClass`：当类路径下有指定类的条件下
- `@ConditionalOnMissingClass`：当类路径下没有指定类的条件下
- `@ConditionalOnProperty`：指定的属性是否有指定的值
- `@ConditionalOnResource`：类路径是否有指定的值
- `@ConditionalOnExpression`：基于 SpEL 表达式作为判断条件
- `@ConditionalOnJava`：基于 Java 版本作为判断条件
- `@ConditionalOnJndi`：在 JNDI 存在的条件下差在指定的位置
- `@ConditionalOnNotWebApplication`：当前项目不是 Web 项目的条件下
- `@ConditionalOnWebApplication`：当前项目是 Web 项 目的条件下

所以`spring.factories`里面并不是所有的`bean`都会装配到`IOC`容器中，只会按需配置对应的`bean`。

# 总结

- `Spring Boot`自动配置原理
    - 1、`@EnableAutoConfiguration`注解导入`AutoConfigurationImportSelector`类。
    - 2、执行`selectImports`方法调用`SpringFactoriesLoader.loadFactoryNames()`扫描所有`jar`下面的对应的`META-INF/spring.factories`文件.
    - 3、限定为`@EnableAutoConfiguration`对应的`value`，将这些装配条件的装配到`IOC`容器中。
- 自动装配简单来说就是自动将第三方的组件的`bean`装载到`IOC`容器内，不需要再去写`bean`相关的配置，符合**约定大于配置**理念。
- `Spring Boot`基于**约定大于配置**的理念，配置如果没有额外的配置的话，就给按照默认的配置使用约定的默认值，按照约定配置到`IOC`容器中，无需开发人员手动添加配置，加快开发效率。