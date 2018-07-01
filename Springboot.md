# springboot是什么
一个spring框架+可以脱离web server搭建快速独立运行

# springboot特色
1. 自动配置
2. 起步依赖？
3. 习惯优于配置，要懂得如何开启习惯才能玩儿转啊

# application.properties
1. application.properties里定义的变量可以在代码中使用。如定义com.helloworld.name=jiaojiao，代码中可@Value或@ConfigurationProperties使用，赋值给变量。
2. 支持多种环境的不同配置：定义不同的文件application-${profile}.properties，在application.properties文件中通过spring.profiles.active=某个profile值，来指定运行时使用哪个properties文件里的内容。当然也可以在启动时候用命令行指定。

# 重要注解
1. Component：通用注释，说明一个类是一个spring容器管理的类。可以细化成以下几种。
> 1. Controller：控制层。RestController=Controller+ResponseBody，ResponseBody会自动利用默认的Jackson将return的对象序列化成json格式。
> 2. Service：服务层
> 3. Repository：持久层，如dao
2. ComponentScan：扫描要加载的component的路径，加载@Component注解的。SpringBootApplication这个注解包含ComponentScan注解，且会扫描Applicatin类所在package下所以component。所以一般把Application类放在root下面，保证所有类都被扫描到。
3. Configuratin和Bean：说明这是个配置类，其中会包含一个或多个@Bean的声明，需要把这些声明的bean纳入spring容器的管理，bean实例的名字就是类中的方法名。
4. EnableAutoConfiguraiton：自动扫描@Configuration类，加载其中声明的@Bean。
5. Autowired：注入一个已有的bean。
6. SpringBootApplication：主要包括Configuration、EnableAutoConfiguration、ComponentScan。

# spring IoC
1. IoC：控制反转。所有实例的创建和销毁都由spring来控制，控制对象生存周期的不再是引用他的对象，而是spring，所有对象都被spring控制。
2. DI：依赖注入。在系统运行中，动态的向某个对象提供他需要的其他对象。-注入是通过反射实现的。
3. 启动过程：初始化容器加载resource，生成BeanDefinition，将BeanDefinition注册到容器 todo补充
