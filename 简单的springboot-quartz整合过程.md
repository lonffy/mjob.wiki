> github地址：
>
> https://github.com/lonffy/mjob

#### 开发Quartz的步骤

1. 增加依赖

   ```xml
   <dependencies>
   
       <!-- https://mvnrepository.com/artifact/org.quartz-scheduler/quartz -->
       <dependency>
           <groupId>org.quartz-scheduler</groupId>
           <artifactId>quartz</artifactId>
           <version>2.3.2</version>
       </dependency>
   
   </dependencies>
   ```

2. resources目录下增加配置文件quartz.properties

   ```visual basic
   org.quartz.scheduler.instanceName = MyScheduler
   org.quartz.threadPool.threadCount = 3
   org.quartz.jobStore.class = org.quartz.simpl.RAMJobStore
   ```

3. 实现org.quartz.Job接口，创建job类

   ```java
   import org.quartz.Job;
   import org.quartz.JobExecutionContext;
   public class HelloJob implements Job {
   
       public void execute(JobExecutionContext jobExecutionContext) {
           System.out.println("job run...");
       }
   }
   ```

4. 获取调度器，创建触发器和作业具体类，将trigger和jobdetail交给scheduler

   ```java
   public static void main(String[] args) throws Exception {
       //获取任务调度器（根据quartz.properties文件初始化）
       Scheduler defaultScheduler = StdSchedulerFactory.getDefaultScheduler();
   
       // HelloJob 是一个作业（所有作业都实现org.quartz.Job接口）
       // JobDetail 含job的各种属性设置，以及用于存储job实例状态信息的JobDataMap
       JobDetail jobDetail = JobBuilder.newJob(HelloJob.class).
               withIdentity("name1","group1").
               build();
   
       //Trigger用于触发Job的执行
       Trigger trigger = TriggerBuilder.newTrigger().
               withIdentity("trigger1","group1").
               startNow().
               withSchedule(SimpleScheduleBuilder.repeatSecondlyForever()).
               build();
   
       //将调度和要调度的任务分离是合理的,同一个Job可以有多个Trigger
       defaultScheduler.scheduleJob(jobDetail,trigger);
   
       defaultScheduler.start();
   
   }
   ```



#### Quartz API的关键接口

- Scheduler - 与调度程序交互的主要API。
- Job - 由希望由调度程序执行的组件实现的接口。
- JobDetail - 用于定义作业的实例。
- Trigger（即触发器） - 定义执行给定作业的计划的组件。
- JobBuilder - 用于定义/构建JobDetail实例，用于定义作业的实例。
- TriggerBuilder - 用于定义/构建触发器实例。

![image-20200805111547889](Quartz.assets/image-20200805111547889.png)



#### Job和JobDetail

- 每次Scheduler执行job时，在调用其execute(…)方法之前会创建该类的一个新的实例，在HelloJob中打印对象内存地址看看结果：

  ```java
  public void execute(JobExecutionContext jobExecutionContext) {
      System.out.println(this);
      System.out.println("job run...");
  }
  ```

  输出结果：

  HelloJob@21062352
  job run...at:Wed Aug 05 11:29:47 CST 2020
  HelloJob@5061718
  job run...at:Wed Aug 05 11:29:48 CST 2020
  HelloJob@613933d6
  job run...at:Wed Aug 05 11:29:49 CST 2020
  HelloJob@7e706107
  job run...at:Wed Aug 05 11:29:50 CST 2020



- 可以通过JobDataMap将数据传给job作业类

  ```java
  JobDetail jobDetail = JobBuilder.newJob(HelloJob.class).
                  withIdentity("name1","group1").
                  usingJobData("jobVal","123"). // 可以通过JobDataMap将数据传给job作业类
                  usingJobData("jobName","batchUpdate").
                  build();
  ```

  在job类中就可以通过context获取JobDataMap

  ```java
  public class HelloJob implements Job {
  
      public void execute(JobExecutionContext context) {
          JobDataMap dataMap = context.getJobDetail().getJobDataMap();
          String jobVal = dataMap.getString("jobVal");
          String jobName = dataMap.getString("jobName");
          System.out.println(jobVal);
          System.out.println(jobName);
  
          System.out.println(this);
          System.out.println("job run...at:" + new Date());
      }
  }
  ```



#### Trigger  触发器

##### Simple Trigger

> SimpleTrigger可以满足的调度需求是：在具体的时间点执行一次，或者在具体的时间点执行，并且以指定的间隔重复执行若干次。比如，你有一个trigger，你可以设置它在2015年1月13日的上午11:23:54准时触发，或者在这个时间点触发，并且每隔2秒触发一次，一共重复5次。
>
> 根据描述，你可能已经发现了，SimpleTrigger的属性包括：开始时间、结束时间、重复次数以及重复的间隔。

比较完整的例子：

```java
SimpleTrigger triggerBuilder = TriggerBuilder.newTrigger()
         .withIdentity("trigger1","triggergroup1")
         .forJob("name1","group1") // 也可以用.forJob(jobDetail)
         .startNow() // 也可以通过DateBuilder指定一个开始时间点.startAt(DateBuilder.dateOf(10,2,2))
         // .endAt(DateBuilder.dateOf(22,10,2))  通过endAt设置定时器的结束时间
        //.withPriority(1) 可以设置定时任务的优先级,即当多个任务同时执行时优先执行哪一个
        //.withSchedule(SimpleScheduleBuilder.repeatMinutelyForTotalCount(100,1)).build()
         .withSchedule(SimpleScheduleBuilder.repeatSecondlyForever(1)).build();
```

##### CronTrigger

> CronTrigger通常比Simple Trigger更有用，如果您需要基于日历的概念而不是按照SimpleTrigger的精确指定间隔进行重新启动的作业启动计划。
>
> 使用CronTrigger，您可以指定号时间表，例如“每周五中午”或“每个工作日和上午9:30”，甚至“每周一至周五上午9:00至10点之间每5分钟”和1月份的星期五“。
>
> 即使如此，和SimpleTrigger一样，CronTrigger有一个startTime，它指定何时生效，以及一个（可选的）endTime，用于指定何时停止计划。

```java
CronTrigger cronTrigger = TriggerBuilder.newTrigger()
        .forJob(jobDetail)
        .startNow()
        .withSchedule(CronScheduleBuilder.cronSchedule("0 0/1 * * * ?")).build();
```



#### Listener 监听器

##### TriggerListeners 触发器监听器

> 实现接口org.quartz.TriggerListener

例子：

```java
import org.quartz.JobExecutionContext;
import org.quartz.Trigger;
import org.quartz.TriggerListener;

public class MyTriggerListener implements TriggerListener {
    public String getName() {
        return "MyTriggerListener";
    }

    /**
     * (1)
     * Trigger被激发 它关联的job即将被运行
     */
    public void triggerFired(Trigger trigger, JobExecutionContext jobExecutionContext) {
        System.out.println(trigger.getKey() + " fired");
    }

    /**
     * (2)
     * Trigger被激发 它关联的job即将被运行,先执行(1)，在执行(2) 如果返回TRUE 那么任务job会被终止
     */
    public boolean vetoJobExecution(Trigger trigger, JobExecutionContext jobExecutionContext) {
        System.out.println(trigger.getKey() + " veto");
        return false;
    }

    /**
     *(3)
     * 当Trigger错过被激发时执行,比如当前时间有很多触发器都需要执行，但是线程池中的有效线程都在工作，
     * 那么有的触发器就有可能超时，错过这一轮的触发。
     */
    public void triggerMisfired(Trigger trigger) {
        System.out.println(trigger.getKey() + " misfired");
    }

    /**
     * (4) 任务完成时触发
     */
    public void triggerComplete(Trigger trigger, JobExecutionContext jobExecutionContext, Trigger.CompletedExecutionInstruction completedExecutionInstruction) {
        System.out.println(trigger.getKey() + " complete");
    }
}
```

增加监听器

```java
Scheduler defaultScheduler = StdSchedulerFactory.getDefaultScheduler();
...省略
defaultScheduler.getListenerManager().addTriggerListener(new MyTriggerListener());
```



##### JobListeners  作业监听器

> 实现接口org.quartz.JobListener

1) getName方法：用于获取该JobListener的名称。

2) jobToBeExecuted方法：Scheduler在JobDetail将要被执行时调用这个方法。

3) jobExecutionVetoed方法：Scheduler在JobDetail即将被执行，但又被TriggerListerner否决时会调用该方法

4) jobWasExecuted方法：Scheduler在JobDetail被执行之后调用这个方法

例子：

```java
public class MyJobListener implements JobListener {
    public String getName() {
        return "MyJobListener";
    }

    public void jobToBeExecuted(JobExecutionContext jobExecutionContext) {
        System.out.println(jobExecutionContext.getJobDetail().getKey() + " jobToBeExecuted");
    }

    public void jobExecutionVetoed(JobExecutionContext jobExecutionContext) {
        System.out.println(jobExecutionContext.getJobDetail().getKey() + " jobExecutionVetoed");
    }

    public void jobWasExecuted(JobExecutionContext jobExecutionContext, JobExecutionException e) {
        System.out.println(jobExecutionContext.getJobDetail().getKey() + " jobWasExecuted");
    }
}
```

添加JobListener

```java
Scheduler defaultScheduler = StdSchedulerFactory.getDefaultScheduler();
...省略
defaultScheduler.getListenerManager().addJobListener(new MyJobListener());
```

##### 

#### ScheduleListeners 调度器监听器

> 实现接口 org.quartz.SchedulerListener

- jobScheduled() 和 jobUnscheduled()：Scheduler 在有新的 JobDetail 部署或卸载时调用这两个中的相应方法。

- triggerFinalized() ：当一个 Trigger 来到了再也不会触发的状态时调用这个方法。除非这个 Job 已设置成了持久性，否则它就会从 Scheduler 中移除。

- triggersPaused()：Scheduler 调用这个方法是发生在一个 Trigger 或 Trigger 组被暂停时。假如是 Trigger 组的话，triggerName 参数将为 null。

- triggersResumed()：Scheduler 调用这个方法是发生成一个 Trigger 或 Trigger 组从暂停中恢复时。假如是 Trigger 组的话，triggerName 参数将为 null。

- jobsPaused()：当一个或一组 JobDetail 暂停时调用这个方法。

- jobsResumed()：当一个或一组 Job 从暂停上恢复时调用这个方法。假如是一个 Job 组，jobName 参数将为 null。

- schedulerError()：在 Scheduler 的正常运行期间产生一个严重错误时调用这个方法。错误的类型会各式的，但是下面列举了一些错误例子

  



#### Job Stores

##### RAMJobStore

> 1. 作业信息存在内存中
> 2. 运行效率最高
> 3. 缺点：当应用结束或者崩溃时，无法保存作业运行状态

配置 使用RAM模式：

```properties
org.quartz.jobStore.class = org.quartz.simpl.RAMJobStore
```



##### JDBC JobStore

> 通过JDBC将其所有数据保存在数据库中。因此，配置比RAMJobStore要复杂一点，而且也不是那么快。
>
> 优点：将作业和运行状态都存到数据库中，支持分布式作业存储

使用MySQL

> 脚本：quartz-2.4.0-SNAPSHOT-distribution\quartz-2.4.0-SNAPSHOT\src\org\quartz\impl\jdbcjobstore

![image-20200812102634593](Quartz.assets/image-20200812102634593.png)

将tables_mysql.sql执行后，可以看到MySQL中增加以下数据库表：

![image-20200817104359550](Quartz.assets/image-20200817104359550.png)

项目的pom文件增加mysql驱动包的依赖：

```xml
<!-- https://mvnrepository.com/artifact/mysql/mysql-connector-java -->
<dependency>
    <groupId>mysql</groupId>
    <artifactId>mysql-connector-java</artifactId>
    <version>8.0.21</version>
</dependency>
```

配置mysql的连接信息以及quartz相关表的前缀

```properties
org.quartz.jobStore.class = org.quartz.impl.jdbcjobstore.JobStoreTX
org.quartz.jobStore.driverDelegateClass = org.quartz.impl.jdbcjobstore.StdJDBCDelegate
org.quartz.jobStore.tablePrefix = QRTZ_
org.quartz.jobStore.dataSource = myquartz
org.quartz.dataSource.myquartz.driver = com.mysql.cj.jdbc.Driver
org.quartz.dataSource.myquartz.URL = jdbc:mysql://localhost:3306/myquartz?useUnicode=true&characterEncoding=utf-8&useSSL=FALSE&serverTimezone = UTC

org.quartz.dataSource.myquartz.user = root
org.quartz.dataSource.myquartz.password = 123456
org.quartz.dataSource.myquartz.maxConnections = 5
```

运行一下代码，就会把作业、触发器的一些信息存入mysql表了

```java
public static void main(String[] args) throws Exception {
    //获取任务调度器（根据quartz.properties文件初始化）
    Scheduler defaultScheduler = StdSchedulerFactory.getDefaultScheduler();
    JobDetail jobDetail = JobBuilder.newJob(HelloJob.class).
            withIdentity("name1","group1").
            build();

   SimpleTrigger triggerBuilder = TriggerBuilder.newTrigger()
            .withIdentity("trigger1","triggergroup1")
            .forJob("name1","group1") // 也可以用.forJob(jobDetail)
            .startNow() // 也可以通过DateBuilder指定一个开始时
            .withSchedule(SimpleScheduleBuilder.repeatSecondlyForever(1)).build();

    defaultScheduler.scheduleJob(jobDetail,triggerBuilder);
    defaultScheduler.start();
}
```

以后如果想再次运行上面例子中的作业只要运行之下代码即可：

```java
//获取任务调度器（根据quartz.properties文件初始化）
Scheduler defaultScheduler = StdSchedulerFactory.getDefaultScheduler();
defaultScheduler.getListenerManager().addSchedulerListener(new MyScheduleListener());
defaultScheduler.start();
```



#### 配置文件



> StdSchedulerFactory从“当前工作目录”加载名为“quartz.properties”的属性文件。如果失败，则加载org / quartz包中（作为资源）的“quartz.properties”文件; 
>
> 各个配置项可以到这个类中查看org.quartz.impl.StdSchedulerFactory

##### 线程池

- 大多数Quartz用户发现，5个左右的线程是充足的 - 因为在任何给定时间，它们的jobs数量少于100个，通常不会同时运行这些jobs，而且这些jobs是短暂的（快速完成）。

- 其他用户发现他们需要10个，15个，50个甚至100个线程，因为它们具有数万个具有各种计划的triggers，最终平均在任何给定时刻执行10到100个jobs。

```properties
# 默认值是20
org.quartz.threadPool.threadCount=5
```



#### Springboot集成quartz

##### Springboot连接mysql

1. 增加SpringBoot、mysql jdbc、druid的依赖

   ```xml
   <?xml version="1.0" encoding="UTF-8"?>
   <project xmlns="http://maven.apache.org/POM/4.0.0" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
      xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 https://maven.apache.org/xsd/maven-4.0.0.xsd">
      <modelVersion>4.0.0</modelVersion>
      <parent>
         <groupId>org.springframework.boot</groupId>
         <artifactId>spring-boot-starter-parent</artifactId>
         <version>2.3.0.RELEASE</version>
         <relativePath/> <!-- lookup parent from repository -->
      </parent>
      <groupId>com.lonffy.mjob</groupId>
      <artifactId>mjob</artifactId>
      <version>0.0.1-SNAPSHOT</version>
      <name>mjob</name>
      <description>mjob</description>
   
      <properties>
         <java.version>1.8</java.version>
         <druid-spring-boot.version>1.1.23</druid-spring-boot.version>
      </properties>
   
      <dependencies>
         <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter</artifactId>
         </dependency>
   
         <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-test</artifactId>
            <scope>test</scope>
         </dependency>
   
         <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-jdbc</artifactId>
         </dependency>
   
   
         <dependency>
            <groupId>mysql</groupId>
            <artifactId>mysql-connector-java</artifactId>
         </dependency>
   
         <dependency>
            <groupId>com.alibaba</groupId>
            <artifactId>druid-spring-boot-starter</artifactId>
            <version>${druid-spring-boot.version}</version>
         </dependency>
      </dependencies>
   
      <build>
         <plugins>
            <plugin>
               <groupId>org.springframework.boot</groupId>
               <artifactId>spring-boot-maven-plugin</artifactId>
            </plugin>
         </plugins>
      </build>
   
   </project>
   ```

   

2. 增加mysql连接和druid的配置

   

   ```yaml
   server:
     tomcat:
       uri-encoding: UTF-8
   
   spring:
     datasource:
       driver-class-name: com.mysql.cj.jdbc.Driver
       url: jdbc:mysql://localhost:3306/mjob?useUnicode=true&characterEncoding=UTF-8&allowMultiQueries=true&useSSL=false&serverTimezone=GMT%2B8
       username: root
       password: B6K2d+KAFHlOQZ+8ypJe+byfDYSfkKtpxU6elr+LzjQaP2uEZ/C0gz9TZwDQ3IiWY9XxI83xxqwuIWMDDLRsGw==
       type: com.alibaba.druid.pool.DruidDataSource
       druid:
         initial-size: 5
         max-active: 20
         min-idle: 5
         max-wait: 60000
         # 配置隔多久进行一次检测(检测可以关闭的空闲连接)
         time-between-eviction-runs-millis: 6000
         # 配置连接在池中的最小生存时间
         min-evictable-idle-time-millis: 300000
         validation-query: select 1 from dual
         testWhileIdle: true
         testOnBorrow: false
         testOnReturn: false
         # 打开PSCache，并且指定每个连接上PSCache的大小
         poolPreparedStatements: true
         maxPoolPreparedStatementPerConnectionSize: 20
         ## 配置监控统计拦截的filters，去掉后监控界面sql无法统计
         # config:指定了之后就会读取并解密数据库密码
         # stat:统计相关
         # wall:sql防火墙相关，防止SQL注入
         # slf4j:日志相关
         filters: config,stat,wall,slf4j
         ## 监控过滤
         web-stat-filter:
           enabled: true
           url-pattern: /*
           exclusions: '*.js,*.gif,*.jpg,*.bmp,*.png,*.css,*.ico,/druid/*'
         ## 监控页面配置
         stat-view-servlet:
           # 是否允许重置数据 禁用HTML页面上的“Reset All”功能
           reset-enable: true
           # 帐号
           login-password: 123456
           # 密码
           login-username: admin
           # 页面地址
           url-pattern: /druid/*
           # 白名单 多个ip逗号隔开
           allow: 127.0.0.1
           # IP黑名单 (存在共同时，deny优先于allow) : 如果满足deny的话提示:Sorry, you are not permitted to view this page.
           deny: 192.168.1.3
         # druid数据库密码加密看这里:https://blog.csdn.net/k21325/article/details/78627824
         # 加密命令:
         # .m2\repository\com\alibaba\druid\1.1.23
         # java -cp ./druid-1.1.23.jar com.alibaba.druid.filter.config.ConfigTools your password
         # 直接在IDEA工具打开CMD窗口
         # 通过connectProperties属性来打开mergeSql功能；慢SQL记录, config.decrypt=true;config.decrypt.key={公钥}
         connectionProperties: druid.stat.mergeSql=true;druid.stat.slowSqlMillis=5000;config.decrypt=true;config.decrypt.key=MFwwDQYJKoZIhvcNAQEBBQADSwAwSAJBAOtSCD1YJ3t14Q75XSK0hB6o2kF4gr375MVnFBbzVYJzSOKdXMd2xuo/iQ+V7lTKIxAGg3rE1fwkxnPBrfiI/N8CAwEAAQ==
   ```




3. 增加spring-boot-starter-web

   ```xml
   <!-- 别漏了这个，这个才有内置的tomcat -->
   <dependency>
      <groupId>org.springframework.boot</groupId>
      <artifactId>spring-boot-starter-web</artifactId>
   </dependency>
   ```



4. 启动日志

   ```verilog
   2020-08-20 16:57:46.004  INFO 4128 --- [           main] o.s.b.w.embedded.tomcat.TomcatWebServer  : Tomcat initialized with port(s): 8080 (http)
   2020-08-20 16:57:46.013  INFO 4128 --- [           main] o.apache.catalina.core.StandardService   : Starting service [Tomcat]
   2020-08-20 16:57:46.013  INFO 4128 --- [           main] org.apache.catalina.core.StandardEngine  : Starting Servlet engine: [Apache Tomcat/9.0.35]
   2020-08-20 16:57:46.093  INFO 4128 --- [           main] o.a.c.c.C.[Tomcat].[localhost].[/]       : Initializing Spring embedded WebApplicationContext
   2020-08-20 16:57:46.093  INFO 4128 --- [           main] o.s.web.context.ContextLoader            : Root WebApplicationContext: initialization completed in 1023 ms
   2020-08-20 16:57:46.252  INFO 4128 --- [           main] o.s.s.concurrent.ThreadPoolTaskExecutor  : Initializing ExecutorService 'applicationTaskExecutor'
   2020-08-20 16:57:46.360  INFO 4128 --- [           main] c.a.d.s.b.a.DruidDataSourceAutoConfigure : Init DruidDataSource
   2020-08-20 16:57:47.095  INFO 4128 --- [           main] com.alibaba.druid.pool.DruidDataSource   : {dataSource-1} inited
   2020-08-20 16:57:47.179  INFO 4128 --- [           main] o.s.b.w.embedded.tomcat.TomcatWebServer  : Tomcat started on port(s): 8080 (http) with context path ''
   2020-08-20 16:57:47.188  INFO 4128 --- [           main] com.lonffy.mjob.MjobApplication          : Started MjobApplication in 2.587 seconds (JVM running for 3.704)
   2020-08-20 16:57:47.365  INFO 4128 --- [nio-8080-exec-2] o.a.c.c.C.[Tomcat].[localhost].[/]       : Initializing Spring DispatcherServlet 'dispatcherServlet'
   2020-08-20 16:57:47.365  INFO 4128 --- [nio-8080-exec-2] o.s.web.servlet.DispatcherServlet        : Initializing Servlet 'dispatcherServlet'
   2020-08-20 16:57:47.370  INFO 4128 --- [nio-8080-exec-2] o.s.web.servlet.DispatcherServlet        : Completed initialization in 5 ms
   ```

   



##### Springboot集成vue、element-ui

1. elementUI、vue、vue-resource 下载地址

   - https://github.com/ElemeFE/element 

     可以不用下载elmentUI、用CDN引用

     ```html
     <!-- 引入样式 -->
     <link rel="stylesheet" href="https://unpkg.com/element-ui/lib/theme-chalk/index.css">
     <!-- 引入组件库 -->
     <script src="https://unpkg.com/element-ui/lib/index.js"></script>
     ```

   - https://github.com/vuejs/vue

     下载vue.js

   - https://github.com/pagekit/vue-resource

     下载vue-resource.js，用于实现vue的ajax请求

2. 创建pages目录，用于存放html页面

   D:\code\workspaces\newwp\mjob\src\main\resources\pages

3. 增加mvc的配置类，设置资源访问规则

   com.lonffy.mjob.config.MvcConfig

   ```java
   package com.lonffy.mjob.config;
   
   import org.springframework.context.annotation.Configuration;
   import org.springframework.web.servlet.config.annotation.InterceptorRegistry;
   import org.springframework.web.servlet.config.annotation.ResourceHandlerRegistry;
   import org.springframework.web.servlet.config.annotation.WebMvcConfigurer;
   
   
   @Configuration
   public class MvcConfig implements WebMvcConfigurer {
   
       @Override
       public void addInterceptors(InterceptorRegistry registry) {
   
       }
   
       /**
        * 添加资源处理
        */
       @Override
       public void addResourceHandlers(ResourceHandlerRegistry registry) {
           //Springboot默认静态资源路径为：classpath:/META-INF/resources/,classpath:/resources/,classpath:/static/,classpath:/public/
           //通过addResourceHandlers 可以自定义静态资源路径
           registry.addResourceHandler("/**/*.html")
                   .addResourceLocations("classpath:/pages/");
           // 这是请求url的匹配模式，匹配url根路径下的所有路径（包括子路径，如果只有一个*，那就不包括子路径）
           registry.addResourceHandler("/static/**")
                   // 这是文件路径的匹配模式，值上面匹配的路径在这个文件夹下面找文件
                   .addResourceLocations("classpath:/static/");
       }
   }
   ```

4. 创建task-manager.html文件，引入vue、vue-resource、element-ui

   D:\code\workspaces\newwp\mjob\src\main\resources\pages\task-manager.html

   ```html
   <script src="/static/js/vue.js"></script>
   <script src="/static/js/vue-resource.js"></script>
   
   <!-- 引入样式 -->
   <link rel="stylesheet" href="https://unpkg.com/element-ui/lib/theme-chalk/index.css">
   <!-- 引入组件库 -->
   <script src="https://unpkg.com/element-ui/lib/index.js"></script>
   ```

   页面全部内容：

   ```html
   <!DOCTYPE html>
   <html>
   <head>
       <meta charset="UTF-8">
       <title>mjob任务管理</title>
   
   
       <script src="/static/js/vue.js"></script>
       <script src="/static/js/vue-resource.js"></script>
   
       <!-- 引入样式 -->
       <link rel="stylesheet" href="https://unpkg.com/element-ui/lib/theme-chalk/index.css">
       <!-- 引入组件库 -->
       <script src="https://unpkg.com/element-ui/lib/index.js"></script>
   
       <style>
           #top {
               background: #20A0FF;
               padding: 5px;
               overflow: hidden
           }
       </style>
   
   </head>
   <body>
   <div id="task">
       <template>
           <div id="top">
               <el-button @click="showAddTaskForm">添加</el-button>
           </div>
       </template>
       <br/>
   
       <template>
       <div style="margin-top:15px">
           <el-table :data="sysTaskList" border ref="testTable" stripe>
               <el-table-column
                       width="50"
                       prop="taskId"
                       sortable
                       show-overflow-tooltip>
               </el-table-column>
   
               <el-table-column
                       width="120"
                       prop="taskName"
                       label="任务名"
                       sortable
                       show-overflow-tooltip>
               </el-table-column>
   
               <el-table-column
                       width="70"
                       prop="taskGroup"
                       label="任务组"
                       sortable>
               </el-table-column>
   
               <el-table-column
                       prop="note"
                       label="任务说明"
                       sortable>
               </el-table-column>
   
               <el-table-column
                       prop="taskClass"
                       label="执行类"
                       sortable>
               </el-table-column>
   
               <el-table-column
                       prop="execParams"
                       label="执行参数"
                       sortable>
               </el-table-column>
   
               <el-table-column
                       prop="cron"
                       label="定时规则"
                       sortable>
               </el-table-column>
   
               <el-table-column
                       width="160"
                       prop="prevFireTime"
                       label="上次执行时间"
                       sortable>
               </el-table-column>
   
               <el-table-column
                       width="160"
                       prop="nextFireTime"
                       label="下次执行时间"
                       sortable>
               </el-table-column>
   
               <el-table-column width="150" sortable prop="execResult" label="最近一次执行结果" align="center">
                   <template slot-scope="scope">
                       <div>{{scope.row.execResult === 1 ? '成功' : '失败'}}</div>
                   </template>
               </el-table-column>
   
               <el-table-column
                       prop="timeZoneId"
                       label="时区"
                       sortable>
               </el-table-column>
   
               <el-table-column
                       width="60"
                       prop="triggerState"
                       label="状态"
                       sortable>
                   <template slot-scope="scope">
                       <p style="color: #ff8203" v-if="scope.row.triggerState=='WAITING'">
                           等待
                       </p>
                       <p style="color: red" v-else-if="scope.row.triggerState=='PAUSED'">
                           暂停
                       </p>
                       <p style="color: green" v-else-if="scope.row.triggerState=='ACQUIRED'">
                           正常执行
                       </p>
                       <p style="color: red" v-else-if="scope.row.triggerState=='BLOCKED'">
                           阻塞
                       </p>
                       <p style="color: red" v-else-if="scope.row.triggerState=='ERROR'">
                           错误
                       </p>
                   </template>
               </el-table-column>
   
               <el-table-column label="操作" width="460" fixed="right">
                   <template scope="scope">
                       <el-button
                               size="small"
                               type="success"
                               >立即执行
                       </el-button>
   
                       <el-button
                               size="small"
                               type="warning"
                               >暂停
                       </el-button>
   
                       <el-button
                               size="small"
                               type="info"
                               >恢复
                       </el-button>
   
                       <el-button
                               size="small"
                               type="danger"
                               >删除
                       </el-button>
   
                       <el-button
                               size="small"
                               type="success"
                               >修改
                       </el-button>
                   </template>
               </el-table-column>
           </el-table>
   
           <div align="center">
               <el-pagination
                       @size-change="handleSizeChange"
                       @current-change="handleCurrentChange"
                       :current-page="currentPage"
                       :page-sizes="[10, 20, 30, 40]"
                       :page-size="pageSize"
                       layout="total, sizes, prev, pager, next, jumper"
                       :total="totalCount">
               </el-pagination>
           </div>
       </div>
       </template>
   
       <template>
           <!--添加弹框-->
           <el-dialog title="添加任务" :visible.sync="addTaskFormVisible">
               <el-form :model="addTaskFormData" style="width:80%">
                   <el-form-item label="任务名" label-width="120px" >
                       <el-input clearable v-model="addTaskFormData.taskName" auto-complete="off" placeholder="最好用英文"></el-input>
                   </el-form-item>
   
                   <el-form-item label="任务组" label-width="120px">
                       <el-input v-model="addTaskFormData.taskGroup" auto-complete="off" placeholder="可用中文，推荐按业务类型分组"></el-input>
                   </el-form-item>
   
                   <el-form-item label="任务说明" label-width="120px">
                       <el-input v-model="addTaskFormData.note" auto-complete="off" type="textarea" autosize placeholder="50字以内" maxlength="50" show-word-limit></el-input>
                   </el-form-item>
   
                   <el-form-item label="执行类" label-width="120px" >
                       <el-input v-model="addTaskFormData.taskClass" auto-complete="off" placeholder="执行任务全类名"></el-input>
                   </el-form-item>
   
                   <el-form-item label="执行参数" label-width="120px">
                       <el-input type="textarea" v-model="addTaskFormData.execParams" auto-complete="off" autosize placeholder="格式：aaa=hello;bbb=world,多个参数用;隔开"></el-input>
                   </el-form-item>
   
                   <el-form-item label="定时规则" label-width="120px">
                       <el-input v-model="addTaskFormData.cron" auto-complete="off"></el-input>
                   </el-form-item>
   
                   <el-form-item label="允许并发？" label-width="120px">
                       <el-radio-group v-model="addTaskFormData.concurrent">
                           <el-radio :label="1">允许</el-radio>
                           <el-radio :label="0">不允许</el-radio>
                       </el-radio-group>
                   </el-form-item>
               </el-form>
               <div slot="footer" class="dialog-footer">
                   <el-button>取 消</el-button>
                   <el-button type="primary">确 定</el-button>
               </div>
           </el-dialog>
       </template>
   
       <template>
           <!--修改弹框-->
           <el-dialog title="修改任务" :visible.sync="updateTaskFormVisible">
   
               <el-form :model="updateTaskFormData" style="width:80%">
                   <el-form-item label="任务名" label-width="120px" >
                       <el-input v-model="updateTaskFormData.taskName" disabled auto-complete="off"></el-input>
                   </el-form-item>
   
                   <el-form-item label="任务组" label-width="120px" >
                       <el-input v-model="updateTaskFormData.taskGroup" disabled auto-complete="off"></el-input>
                   </el-form-item>
   
                   <el-form-item label="任务说明" label-width="120px" >
                       <el-input v-model="updateTaskFormData.note" auto-complete="off" type="textarea" autosize placeholder="50字以内" maxlength="50" show-word-limit></el-input>
                   </el-form-item>
   
                   <el-form-item label="执行类" label-width="120px" >
                       <el-input v-model="updateTaskFormData.taskClass" auto-complete="off" placeholder="执行任务全类名"></el-input>
                   </el-form-item>
   
                   <el-form-item label="执行参数" label-width="120px" >
                       <el-input v-model="updateTaskFormData.execParams" auto-complete="off" type="textarea" autosize placeholder="格式：aaa=hello;bbb=world,多个参数用;隔开"></el-input>
                   </el-form-item>
   
                   <el-form-item label="定时规则" label-width="120px" >
                       <el-input v-model="updateTaskFormData.cron" auto-complete="off"></el-input>
                   </el-form-item>
   
                   <el-form-item label="允许并发？" label-width="120px" >
                       <el-radio-group v-model="updateTaskFormData.concurrent">
                           <el-radio :label="true">允许</el-radio>
                           <el-radio :label="false">不允许</el-radio>
                       </el-radio-group>
                   </el-form-item>
               </el-form>
   
               <div slot="footer" class="dialog-footer">
                   <el-button>取 消</el-button>
                   <el-button type="primary">确 定</el-button>
               </div>
           </el-dialog>
       </template>
   
       <template>
           <!--暂停 恢复 删除 立即执行 提示弹框-->
           <el-dialog title="操作确认" :visible.sync="pauseOrResumeOrDeleteOrExecuteFormVisible">
               <span>您确定要进行此操作吗？</span>
               <span slot="footer" class="dialog-footer">
                   <el-button>取 消</el-button>
                   <el-button type="primary">确 定</el-button>
               </span>
           </el-dialog>
       </template>
   
   </div>
   
   <footer align="center">
       <p>&copy; mjob 任务管理</p>
   </footer>
   
   
   </body>
   </html>
   ```



##### 使用Mybatis操作task任务表

1. mybatis代码生成器

   ```java
   package com.lonffy.mjob;
   
   import com.baomidou.mybatisplus.core.toolkit.StringPool;
   import com.baomidou.mybatisplus.generator.AutoGenerator;
   import com.baomidou.mybatisplus.generator.InjectionConfig;
   import com.baomidou.mybatisplus.generator.config.*;
   import com.baomidou.mybatisplus.generator.config.po.TableInfo;
   import com.baomidou.mybatisplus.generator.config.rules.NamingStrategy;
   import com.baomidou.mybatisplus.generator.engine.FreemarkerTemplateEngine;
   import java.util.ArrayList;
   import java.util.List;
   
   public class CodeGenerator {
       public static void main(String[] args) {
           // 代码生成器
           AutoGenerator mpg = new AutoGenerator();
           // 全局配置
           GlobalConfig gc = new GlobalConfig();
           String projectPath = System.getProperty("user.dir");
           //输出文件路径
           gc.setOutputDir("D:/code/workspaces/newwp/mjob/src/main/java/");
           //gc.setOutputDir(projectPath + "/src/main/java");
           gc.setAuthor("lonffy");
           gc.setOpen(false);
           gc.setFileOverride(true);
           gc.setActiveRecord(true);
           // XML 二级缓存
           gc.setEnableCache(false);
           // XML ResultMap
           gc.setBaseResultMap(true);
           // XML columList
           gc.setBaseColumnList(true);
           //生成的service接口名字首字母是否为I，这样设置就没有I
           gc.setServiceName("%sService");
           //实体属性 Swagger2 注解
           //gc.setSwagger2(true);
           mpg.setGlobalConfig(gc);
   
           // 数据源配置
           DataSourceConfig dsc = new DataSourceConfig();
           dsc.setUrl("jdbc:mysql://localhost:3306/mjob?useUnicode=true&characterEncoding=UTF-8&allowMultiQueries=true&useSSL=false&serverTimezone=GMT%2B8");
           // dsc.setSchemaName("public");
           dsc.setDriverName("com.mysql.cj.jdbc.Driver");
           dsc.setUsername("root");
           dsc.setPassword("123456");
           mpg.setDataSource(dsc);
   
           // 包配置
           PackageConfig pc = new PackageConfig();
           pc.setModuleName("");
           pc.setParent("com.lonffy.mjob");
           pc.setController("controller");
           pc.setService("service");
           pc.setServiceImpl("service.impl");
           pc.setMapper("mapper");
           pc.setEntity("entity");
           mpg.setPackageInfo(pc);
   // 自定义配置
           InjectionConfig cfg = new InjectionConfig() {
               @Override
               public void initMap() {
                   // to do nothing
               }
           };
   
           // 如果模板引擎是 freemarker
           String templatePath = "/templates/mapper.xml.ftl";
           // 如果模板引擎是 velocity
           // String templatePath = "/templates/mapper.xml.vm";
   
           // 自定义输出配置
           List<FileOutConfig> focList = new ArrayList<>();
           // 自定义配置会被优先输出
           focList.add(new FileOutConfig(templatePath) {
               @Override
               public String outputFile(TableInfo tableInfo) {
                   // 自定义输出文件名 ， 如果你 Entity 设置了前后缀、此处注意 xml 的名称会跟着发生变化！！
                   return projectPath + "/src/main/resources/mapper/" + pc.getModuleName()
                           + "/" + tableInfo.getEntityName() + "Mapper" + StringPool.DOT_XML;
               }
           });
          /* cfg.setFileCreate(new IFileCreate() {
               @Override
               public boolean isCreate(ConfigBuilder configBuilder, FileType fileType, String filePath) {
                   // 判断自定义文件夹是否需要创建
                   checkDir("调用默认方法创建的目录");
                   return false;
               }
           });*/
           cfg.setFileOutConfigList(focList);
           mpg.setCfg(cfg);
   
           // 配置模板
           TemplateConfig templateConfig = new TemplateConfig();
   
           // 配置自定义输出模板
           //指定自定义模板路径，注意不要带上.ftl/.vm, 会根据使用的模板引擎自动识别
           // templateConfig.setEntity("templates/entity2.java");
           // templateConfig.setService();
           // templateConfig.setController();
   
           templateConfig.setXml(null);
           mpg.setTemplate(templateConfig);
   
           // 策略配置
           StrategyConfig strategy = new StrategyConfig();
           //下划线到驼峰的命名方式
           strategy.setNaming(NamingStrategy.underline_to_camel);
           //下划线到驼峰的命名方式
           strategy.setColumnNaming(NamingStrategy.underline_to_camel);
           //是否使用lombok
           strategy.setEntityLombokModel(true);
           strategy.setRestControllerStyle(true);
           // 自定义实体父类
           // strategy.setSuperEntityClass("com.baomidou.demo.TestEntity");
           // 自定义实体，公共字段
           // strategy.setSuperEntityColumns(new String[] { "test_id", "age" });
           // 自定义 mapper 父类
           // strategy.setSuperMapperClass("com.baomidou.demo.TestMapper");
           // 自定义 service 父类
           // strategy.setSuperServiceClass("com.baomidou.demo.TestService");
           // 自定义 service 实现类父类
           // strategy.setSuperServiceImplClass("com.baomidou.demo.TestServiceImpl");
           // 自定义 controller 父类
           // strategy.setSuperControllerClass("com.baomidou.demo.TestController");
           // 【实体】是否生成字段常量（默认 false）
           // public static final String ID = "test_id";
           // strategy.setEntityColumnConstant(true);
           // 【实体】是否为构建者模型（默认 false）
           // public User setName(String name) {this.name = name; return this;}
           // strategy.setEntityBuilderModel(true);
   
           //生成哪些表
           strategy.setInclude(new String[] { "sys_task" });
           strategy.setControllerMappingHyphenStyle(true);
           strategy.setTablePrefix(pc.getModuleName() + "_");
           mpg.setStrategy(strategy);
           mpg.setTemplateEngine(new FreemarkerTemplateEngine());
           mpg.execute();
       }
   
   }
   ```

   生成的代码如下：

   ![image-20200826102715963](Quartz.assets/image-20200826102715963.png)

- com.lonffy.mjob.entity.SysTask

  ```java
  package com.lonffy.mjob.entity;
  
  import com.baomidou.mybatisplus.annotation.IdType;
  import com.baomidou.mybatisplus.extension.activerecord.Model;
  import com.baomidou.mybatisplus.annotation.TableId;
  import java.time.LocalDateTime;
  import java.io.Serializable;
  import java.util.Date;
  
  import lombok.Data;
  import lombok.EqualsAndHashCode;
  
  /**
   * <p>
   * 类中的@Data代替了get set方法
   * </p>
   *
   * @author lonffy
   * @since 2020-08-20
   *
   */
  @Data
  @EqualsAndHashCode(callSuper = false)
  public class SysTask extends Model<SysTask> {
  
      private static final long serialVersionUID = 1L;
  
      /**
       * 自增主键
       */
      @TableId(value = "id", type = IdType.AUTO)
      private Long id;
  
      /**
       * 任务名
       */
      private String taskName;
  
      /**
       * 任务组
       */
      private String taskGroup;
  
      /**
       * 执行类
       */
      private String taskClass;
  
      /**
       * 任务说明
       */
      private String note;
  
      /**
       * 定时规则
       */
      private String cron;
  
      /**
       * 执行参数
       */
      private String execParams;
  
      /**
       * 执行时间
       */
      private Date execDate;
  
      /**
       * 执行结果（成功:1、失败:0)
       */
      private Boolean execResult;
  
      /**
       * 是否允许并发，0(false)：不允许 1（true）：允许
       */
      private Boolean concurrent;
  
      /**
       * 创建时间
       */
      private Date createTime;
  
      /**
       * 创建人
       */
      private Long creator;
  
      /**
       * 修改时间
       */
      private Date updateTime;
  
      /**
       * 修改人
       */
      private Long modifier;
  
  
      @Override
      protected Serializable pkVal() {
          return this.id;
      }
  
  }
  
  ```

- com.lonffy.mjob.mapper.SysTaskMapper

  ```java
  package com.lonffy.mjob.mapper;
  
  import com.lonffy.mjob.entity.SysTask;
  import com.baomidou.mybatisplus.core.mapper.BaseMapper;
  import org.apache.ibatis.annotations.Mapper;
  
  /**
   * <p>
   *  Mapper 接口
   * </p>
   *
   * @author lonffy
   * @since 2020-08-20
   */
  @Mapper
  public interface SysTaskMapper extends BaseMapper<SysTask> {
  
  }
  ```

  

- com.lonffy.mjob.service.SysTaskService

  ```java
  package com.lonffy.mjob.service;
  
  import com.lonffy.mjob.entity.SysTask;
  import com.baomidou.mybatisplus.extension.service.IService;
  
  /**
   * <p>
   *  服务类
   * </p>
   *
   * @author lonffy
   * @since 2020-08-20
   */
  public interface SysTaskService extends IService<SysTask> {
       
  }
  
  ```

- com.lonffy.mjob.service.impl.SysTaskServiceImpl

  ```java
  package com.lonffy.mjob.service.impl;
  
  import com.lonffy.mjob.entity.SysTask;
  import com.lonffy.mjob.mapper.SysTaskMapper;
  import com.lonffy.mjob.service.SysTaskService;
  import com.baomidou.mybatisplus.extension.service.impl.ServiceImpl;
  import org.springframework.stereotype.Service;
  
  /**
   * <p>
   *  服务实现类
   * </p>
   *
   * @author lonffy
   * @since 2020-08-20
   */
  @Service
  public class SysTaskServiceImpl extends ServiceImpl<SysTaskMapper, SysTask> implements SysTaskService {
  
  }
  ```



2. 增加quartzJob的操作service

   com.lonffy.mjob.service.QuartzJobService

   ```java
   package com.lonffy.mjob.service;
   
   import com.lonffy.mjob.dto.QuartzJob;
   import org.quartz.SchedulerException;
   
   public interface QuartzJobService {
       void addQuartzJob(QuartzJob quartzJob) throws SchedulerException, ClassNotFoundException;
       void excuteJob(String taskName, String taskGroup) throws SchedulerException;
       void pauseJob(String taskName, String taskGroup) throws SchedulerException;
       void deleteJob(String taskName, String taskGroup) throws SchedulerException;
   
   }
   
   ```

   com.lonffy.mjob.service.impl.QuartzJobServiceImpl

   ```java
   package com.lonffy.mjob.service.impl;
   
   import com.lonffy.mjob.dto.QuartzJob;
   import com.lonffy.mjob.service.QuartzJobService;
   import org.quartz.*;
   import org.springframework.beans.factory.annotation.Autowired;
   import org.springframework.stereotype.Service;
   
   @Service
   public class QuartzJobServiceImpl implements QuartzJobService {
       @Autowired
       private Scheduler scheduler;
   
       @Override
       public void addQuartzJob(QuartzJob quartzJob) throws SchedulerException, ClassNotFoundException {
           final String taskName = quartzJob.getTaskName();
           final String taskGroup = quartzJob.getTaskGroup();
           JobKey jobKey = JobKey.jobKey(taskName,taskGroup);
   
           Class classz = Class.forName(quartzJob.getTaskClass());
   
           final JobDetail jobDetail = JobBuilder.newJob(classz).withIdentity(jobKey).withDescription(quartzJob.getNote()).build();
           CronScheduleBuilder cronScheduleBuilder = CronScheduleBuilder.cronSchedule(quartzJob.getCron());
           TriggerKey triggerKey = TriggerKey.triggerKey(taskName,taskGroup);
           CronTrigger cronTrigger = TriggerBuilder.newTrigger().withIdentity(triggerKey).withSchedule(cronScheduleBuilder).build();
   
           scheduler.scheduleJob(jobDetail,cronTrigger);
           scheduler.start();
   
       }
   
       @Override
       public void excuteJob(String taskName, String taskGroup) throws SchedulerException {
           scheduler.triggerJob(JobKey.jobKey(taskName,taskGroup));
       }
   
       @Override
       public void pauseJob(String taskName, String taskGroup) throws SchedulerException {
           scheduler.pauseJob(JobKey.jobKey(taskName,taskGroup));
       }
   
       @Override
       public void deleteJob(String taskName, String taskGroup) throws SchedulerException {
           scheduler.pauseTrigger(TriggerKey.triggerKey(taskName,taskGroup));
           scheduler.unscheduleJob(TriggerKey.triggerKey(taskName,taskGroup));
           scheduler.deleteJob(JobKey.jobKey(taskName,taskGroup));
       }
   }
   ```

   

2. 增加Controller用于接口调用

```java
package com.lonffy.mjob.controller;


import com.lonffy.mjob.common.RespResult;
import com.lonffy.mjob.dto.QuartzJob;
import com.lonffy.mjob.entity.SysTask;
import com.lonffy.mjob.service.QuartzJobService;
import com.lonffy.mjob.service.SysTaskService;
import org.quartz.SchedulerException;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.web.bind.annotation.PathVariable;
import org.springframework.web.bind.annotation.RequestMapping;

import org.springframework.web.bind.annotation.RestController;

import java.security.acl.LastOwnerException;
import java.time.LocalDateTime;
import java.util.Date;

/**
 * <p>
 *  前端控制器
 * </p>
 *
 * @author lonffy
 * @since 2020-08-20
 */
@RestController
@RequestMapping("/sys-task")
public class SysTaskController {

    @Autowired
    private SysTaskService sysTaskService;

    @Autowired
    private QuartzJobService quartzJobService;


    @RequestMapping("/addTask")
    public RespResult addSysTask(SysTask sysTask) throws SchedulerException, ClassNotFoundException {
        sysTask.setCreateTime(new Date());
        sysTask.setUpdateTime(new Date());
        sysTask.setExecDate(new Date());
        sysTaskService.save(sysTask);
        QuartzJob quartzJob = new QuartzJob();
        quartzJob.setTaskId(sysTask.getId());
        quartzJob.setTaskName(sysTask.getTaskName());
        quartzJob.setTaskGroup(sysTask.getTaskGroup());
        quartzJob.setCron(sysTask.getCron());
        quartzJob.setNote(sysTask.getNote());
        quartzJob.setTaskClass(sysTask.getTaskClass());

        quartzJobService.addQuartzJob(quartzJob);
        return  RespResult.success();
    }


    @RequestMapping("/updateTask")
    public RespResult updateSysTask(SysTask sysTask){
        sysTask.setUpdateTime(new Date());
        sysTaskService.updateById(sysTask);
        return  RespResult.success();
    }

    @RequestMapping("/excuteTask/{task_group}/{task_name}")
    public RespResult excuteTask(@PathVariable("task_group") String taskGroup, @PathVariable("task_name") String taskName) throws SchedulerException {
        quartzJobService.excuteJob(taskGroup,taskName);
        return  RespResult.success();
    }


    @RequestMapping("/pauseTask/{task_group}/{task_name}")
    public RespResult pauseTask(@PathVariable("task_group") String taskGroup, @PathVariable("task_name") String taskName) throws SchedulerException {
        quartzJobService.pauseJob(taskGroup,taskName);
        return  RespResult.success();
    }

    @RequestMapping("/deleteTask/{task_group}/{task_name}")
    public RespResult deleteTask(@PathVariable("task_group") String taskGroup, @PathVariable("task_name") String taskName) throws SchedulerException {
        quartzJobService.deleteJob(taskGroup,taskName);
        return  RespResult.success();
    }



}
```



##### 将quartzjob保存到数据库

只需要增加以下配置即可

```properties
quartz:
  jobStoreType: jdbc
  jdbc:
    initialize-schema: never #不初始化表结构
  properties:
    org:
      quartz:
        scheduler:
          instanceId: AUTO #默认主机名和时间戳生成实例ID,可以是任何字符串，但对于所有调度程序来说，必须是唯一的 对应qrtz_scheduler_state INSTANCE_NAME字段
          #instanceName: clusteredScheduler #quartzScheduler
        jobStore:
          class: org.quartz.impl.jdbcjobstore.JobStoreTX #持久化配置
          driverDelegateClass: org.quartz.impl.jdbcjobstore.StdJDBCDelegate #我们仅为数据库制作了特定于数据库的代理
          useProperties: false #以指示JDBCJobStore将JobDataMaps中的所有值都作为字符串，因此可以作为名称 - 值对存储而不是在BLOB列中以其序列化形式存储更多复杂的对象。从长远来看，这是更安全的，因为您避免了将非String类序列化为BLOB的类版本问题。
          tablePrefix: qrtz_  #数据库表前缀
          misfireThreshold: 60000 #在被认为“失火”之前，调度程序将“容忍”一个Triggers将其下一个启动时间通过的毫秒数。默认值（如果您在配置中未输入此属性）为60000（60秒）。
          clusterCheckinInterval: 5000 #设置此实例“检入”*与群集的其他实例的频率（以毫秒为单位）。影响检测失败实例的速度。
          isClustered: true #打开群集功能
        threadPool: #连接池
          class: org.quartz.simpl.SimpleThreadPool
          threadCount: 10
          threadPriority: 5
          threadsInheritContextClassLoaderOfInitializingThread: true
```



##### 接口测试

1. 增加job

   请求地址：http://localhost:8080/sys-task/addTask

   请求参数：

   ```json
   {
     "cron": "0/1 * * * * ?",
     "note": "HelloJob",
     "creator": 0,
     "modifier": 0,
     "concurrent": true,
     "taskClass": "com.lonffy.mjob.task.HelloJob",
     "execParams": "demoData",
     "updateTime": null,
     "taskGroup": "HelloJob",
     "execDate": null,
     "execResult": true,
     "createTime": null,
     "taskName": "HelloJob",
     "id": 0
   }
   ```

   响应：

   ```json
   {
     "code": 1,
     "msg": "成功",
     "data": null
   }
   ```

   ![image-20200826104309260](Quartz.assets/image-20200826104309260.png)





2. 更新任务

   请求地址：http://localhost:8080/sys-task/updateTask

   请求参数：

   ```json
   {
     "cron": "0/3 * * * * ?",
     "note": "HelloJob",
     "modifier": 0,
     "concurrent": true,
     "taskClass": "com.lonffy.mjob.task.HelloJob",
     "execParams": "",
     "id": 10
   }
   ```

   响应：

   ```json
   {
     "code": 1,
     "msg": "成功",
     "data": null
   }
   ```

   ![image-20200826112743094](Quartz.assets/image-20200826112743094.png)

3. 暂停任务

   请求地址：http://localhost:8080/sys-task/pauseTask/HelloJob/HelloJob

   响应：

   ```json
   {
     "code": 1,
     "msg": "成功",
     "data": null
   }
   ```

4. 恢复执行任务

   请求地址：http://localhost:8080/sys-task/resumeTask/HelloJob/HelloJob

   响应：

   {
     "code": 1,
     "msg": "成功",
     "data": null
   }

5. 执行一次任务

   请求地址：http://localhost:8080/sys-task/excuteTask/HelloJob/HelloJob

   响应：

   {
     "code": 1,
     "msg": "成功",
     "data": null
   }

6. 暂停执行任务

   请求地址：http://localhost:8080/sys-task/pauseTask/HelloJob/HelloJob

   响应：

   {
     "code": 1,
     "msg": "成功",
     "data": null
   }

7. 删除任务

   请求地址：http://localhost:8080/sys-task/deleteTask/HelloJob/HelloJob

   响应：

   {
     "code": 1,
     "msg": "成功",
     "data": null
   }

   

##### 接口测试过程中改进的代码

1. com.lonffy.mjob.service.SysTaskService 中增加删除和更新任务的方法

   > 因为
   >
   > 1. 删除任务除了要删除sys_task表还要操作quartz的表，用到两个service类
   >
   > 2. 更新任务要先将任务停掉、删除、再插入新的任务，也要用到两个service类

```java
package com.lonffy.mjob.service;

import com.lonffy.mjob.entity.SysTask;
import com.baomidou.mybatisplus.extension.service.IService;
import com.lonffy.mjob.vo.SysTaskVo;

/**
 * <p>
 *  服务类
 * </p>
 *
 * @author lonffy
 * @since 2020-08-20
 */
public interface SysTaskService extends IService<SysTask> {
     void updateTask(SysTaskVo sysTaskVo);
     void deleteTask(String taskName,String groupName);
}

```

```java
package com.lonffy.mjob.service.impl;

import com.lonffy.mjob.dto.QuartzJob;
import com.lonffy.mjob.entity.SysTask;
import com.lonffy.mjob.mapper.SysTaskMapper;
import com.lonffy.mjob.service.QuartzJobService;
import com.lonffy.mjob.service.SysTaskService;
import com.baomidou.mybatisplus.extension.service.impl.ServiceImpl;
import com.lonffy.mjob.vo.SysTaskVo;
import org.quartz.SchedulerException;
import org.springframework.beans.BeanUtils;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.stereotype.Service;

import java.util.Date;
import java.util.HashMap;
import java.util.Map;

/**
 * <p>
 *  服务实现类
 * </p>
 *
 * @author lonffy
 * @since 2020-08-20
 */
@Service
public class SysTaskServiceImpl extends ServiceImpl<SysTaskMapper, SysTask> implements SysTaskService {

    @Autowired
    private QuartzJobService quartzJobService;

    @Override
    public void deleteTask(String taskName, String groupName) {
        SysTaskMapper baseMapper = this.getBaseMapper();
        Map<String,Object> map = new HashMap<>();
        map.put("task_name",taskName);
        map.put("task_group",groupName);

        baseMapper.deleteByMap(map);
        try {
            quartzJobService.deleteJob(taskName,groupName);
        } catch (SchedulerException e) {
            e.printStackTrace();
        }

    }

    @Override
    public void updateTask(SysTaskVo sysTaskVo) {
        SysTask sysTask = this.getById(sysTaskVo.getId());

        if(sysTask!=null){
            BeanUtils.copyProperties(sysTaskVo,sysTask);
            sysTask.setUpdateTime(new Date());
            this.updateById(sysTask);
            try {
                quartzJobService.deleteJob(sysTask.getTaskName(),sysTask.getTaskGroup());
                QuartzJob quartzJob2 = new QuartzJob();
                quartzJob2.setTaskId(sysTask.getId());
                quartzJob2.setTaskName(sysTask.getTaskName());
                quartzJob2.setTaskGroup(sysTask.getTaskGroup());
                quartzJob2.setCron(sysTask.getCron());
                quartzJob2.setNote(sysTask.getNote());
                quartzJob2.setTaskClass(sysTask.getTaskClass());
                quartzJobService.addQuartzJob(quartzJob2);
            } catch (Exception e) {
                e.printStackTrace();
            }

        }
    }
}

```

2. 增加一个vo类 com.lonffy.mjob.vo.SysTaskVo

   > 原因：更新任务时只能更新部分信息，所以用了vo，简化程序

```java
package com.lonffy.mjob.vo;

import java.util.Date;

import lombok.Data;
import lombok.EqualsAndHashCode;

/**
 * <p>
 * 类中的@Data代替了get set方法
 * </p>
 *
 * @author lonffy
 * @since 2020-08-20
 *
 */
@Data
@EqualsAndHashCode(callSuper = false)
public class SysTaskVo {

    private static final long serialVersionUID = 1L;


    private Long id;

    /**
     * 执行类
     */
    private String taskClass;

    /**
     * 任务说明
     */
    private String note;

    /**
     * 定时规则
     */
    private String cron;

    /**
     * 执行参数
     */
    private String execParams;

    /**
     * 是否允许并发，0(false)：不允许 1（true）：允许
     */
    private Boolean concurrent;

    /**
     * 修改人
     */
    private Long modifier;

}

```

3. controller中的方法改进

   > resumeJob 这个方法会恢复周期执行
   >
   > excuteJob 这个方法只会执行一次

   com.lonffy.mjob.service.impl.QuartzJobServiceImpl 中的关键代码

   > ```
   > // 只会执行一次
   > @Override
   > public void excuteJob(String taskName, String taskGroup) throws SchedulerException {
   >     scheduler.triggerJob(JobKey.jobKey(taskName,taskGroup));
   > }
   > 
   > //暂停调度执行
   > @Override
   > public void pauseJob(String taskName, String taskGroup) throws SchedulerException {
   >     scheduler.pauseJob(JobKey.jobKey(taskName,taskGroup));
   > }
   > 
   > //删除任务，删除之前先停止触发器，再停止调度，最后再删除job
   > @Override
   > public void deleteJob(String taskName, String taskGroup) throws SchedulerException {
   >     scheduler.pauseTrigger(TriggerKey.triggerKey(taskName,taskGroup));
   >     scheduler.unscheduleJob(TriggerKey.triggerKey(taskName,taskGroup));
   >     scheduler.deleteJob(JobKey.jobKey(taskName,taskGroup));
   > }
   > 
   > // 恢复任务调度执行，与pauseJob配合使用
   > @Override
   > public void resumeJob(String taskName, String taskGroup) throws SchedulerException {
   >     scheduler.resumeJob(JobKey.jobKey(taskName,taskGroup));
   > }
   > ```

   控制器中修改后的代码：

   ```java
   @RequestMapping("/updateTask")
   public RespResult updateSysTask(SysTaskVo sysTaskVo) throws SchedulerException, ClassNotFoundException {
       sysTaskService.updateTask(sysTaskVo);
       return  RespResult.success();
   }
   
   @RequestMapping("/excuteTask/{task_group}/{task_name}")
   public RespResult excuteTask(@PathVariable("task_group") String taskGroup, @PathVariable("task_name") String taskName) throws SchedulerException {
       quartzJobService.excuteJob(taskGroup,taskName);
       return  RespResult.success();
   }
   
   @RequestMapping("/resumeTask/{task_group}/{task_name}")
   public RespResult resumeTask(@PathVariable("task_group") String taskGroup, @PathVariable("task_name") String taskName) throws SchedulerException {
       quartzJobService.resumeJob(taskGroup,taskName);
       return  RespResult.success();
   }
   
   
   @RequestMapping("/pauseTask/{task_group}/{task_name}")
   public RespResult pauseTask(@PathVariable("task_group") String taskGroup, @PathVariable("task_name") String taskName) throws SchedulerException {
       quartzJobService.pauseJob(taskGroup,taskName);
       return  RespResult.success();
   }
   
   @RequestMapping("/deleteTask/{task_group}/{task_name}")
   public RespResult deleteTask(@PathVariable("task_group") String taskGroup, @PathVariable("task_name") String taskName) throws SchedulerException {
       sysTaskService.deleteTask(taskName,taskGroup);
       return  RespResult.success();
   }
   ```



​			

