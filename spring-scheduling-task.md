# 1. 基础概念说明
该文档围绕Spring本身提供的定时任务工具(spring task)进行说明。  
这是Spring3.0之后提供了一个定时任务工具，可以看做一个轻量级的Quartz。

# 2. 相关接口说明  
## TaskExecutor && TaskScheduler
spring通过接口TaskExecutor和TaskScheduler这两个接口的方式为异步定时任务提供了一种抽象。  
* [TaskExecutor](https://docs.spring.io/spring/docs/current/javadoc-api/org/springframework/core/task/TaskExecutor.html)   
这个接口目的就是为定时任务的执行提供线程池的支持。  
* [TaskScheduler](https://docs.spring.io/spring/docs/current/javadoc-api/org/springframework/scheduling/TaskScheduler.html)  
这个接口提供定时任务的支持，需要传入一个Runnable的任务做为参数，并指定需要周期执行的时间或者触发器，这样Runnable任务就可以周期性执行了。
TaskScheduler抽象的好处是让需要执行定时任务的代码不需要指定特定的定时框架（比如Timer和Quartz）。
All Known Implementing Classes:  
      1. ConcurrentTaskScheduler  
      2. DefaultManagedTaskScheduler:基于JNDI的调度器  
      3. ThreadPoolTaskScheduler:提供线程池管理的调度器，它实际上代理一个jdk中的SchedulingTaskExecutor，也实现了TaskExecutor接口，从而使的单一的实例可以尽可能快地异步执行。并且也实现了TaskExecutor接口，所以需要经常执行定时任务的场景可以使用这个实现（Spring推荐）。[配置例子](http://www.baeldung.com/spring-task-scheduler)  
      4. TimerManagerTaskScheduler:托管commonj.timers.TimerManager实例的调度器  

 
* TaskExecutor和TaskScheduler的类继承关系:
![TaskExecutor和TaskScheduler的类继承关系](http://img.blog.csdn.net/20160912210248450)  


## SchedulingConfigurer  
[SchedulingConfigurer](https://docs.spring.io/spring/docs/current/javadoc-api/org/springframework/scheduling/annotation/SchedulingConfigurer.html)：It is an Optional interface to be implemented by @Configuration classes annotated with @EnableScheduling. Typically used for setting a specific TaskScheduler bean to be used when executing scheduled tasks or for registering scheduled tasks in a programmatic fashion as opposed to the declarative approach of using the @Scheduled annotation. For example, this may be necessary when implementing Trigger-based tasks, which are not supported by the @Scheduled annotation.

标记了@EnableScheduling注解后：默认情况下，会去在容器中找一个名字为taskScheduler的bean，或者是找一个ScheduledExecutorService 的bean。如果这两个都找不到，就会创建一个默认本地的单线程的scheduler，注册到ScheduledTaskRegistrar中。这个线程是用于执行定时任务的。  
By default, will be searching for an associated scheduler definition: either a unique TaskScheduler bean in the context, or a TaskScheduler bean named "taskScheduler" otherwise; the same lookup will also be performed for a ScheduledExecutorService bean. If neither of the two is resolvable, a local single-threaded default scheduler will be created and used within the registrar.  

如果需要扩展对定时任务的控制，这个@Configuration的类就要去实现`SchedulingConfigurer`接口。这个允许去访问ScheduledTaskRegistrar，注入不同的taskScheduler。  
When more control is desired, a @Configuration class may implement `SchedulingConfigurer`. This allows access to the underlying ScheduledTaskRegistrar instance.   



# 3. 开发说明--基于SpringBoot+Spring注解(@Scheduled,@EnableScheduling)+SchedulingConfigurer
SpringBoot提供了一个非常简单的配置定时任务的方法：[Scheduling Tasks](https://spring.io/guides/gs/scheduling-tasks/)  
只需要引入spring-boot-starter-quartz依赖，再加两个注解[@Scheduled](https://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/scheduling/annotation/Scheduled.html)、[@EnableScheduling](https://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/scheduling/annotation/EnableScheduling.html)即可。

## @Scheduled
The Scheduled annotation defines when a particular method runs.  

可以有如下三种配置方法：  
* 固定延迟  
> @Scheduled(fixedDelay = 1000)  
当上一个任务完成以后再暂停1s后执行下一个任务。

* 固定间隔  
> @Scheduled(fixedRate = 1000)  
不论上一个任务执行多久，都是1s执行一次任务。  
但是这里需要注意的是：如果上一个任务没有完成，则线程会等待，等上一个任务完成后立即执行下一个任务

* cron  
> @Scheduled(cron=". . .")   

更多配置参见[The @Scheduled Annotation in Spring](http://www.baeldung.com/spring-scheduled-tasks)

## @EnableScheduling    
 Ensures that a background task executor is created. Without it, nothing gets scheduled.  
 Processing of @Scheduled annotations is performed by registering a ScheduledAnnotationBeanPostProcessor. This can be done manually or, more conveniently, through the <task:annotation-driven/> element or @EnableScheduling annotation.

Example：

     @SpringBootApplication
     @EnableScheduling
     public class App {
         private static final Logger logger = LoggerFactory.getLogger(App.class);
         public static void main(String[] args) {
             SpringApplication.run(App.class, args);    
             logger.info("start");                       
         }  
     }

     @Component
     public class ScheduledTest {
 
         private static final Logger logger = LoggerFactory.getLogger(ScheduledTasks.class);
 
         @Scheduled(cron="0 0/2 * * * ?")
         public void executeFileDownLoadTask() {
 
             // 间隔2分钟,执行任务    
             Thread current = Thread.currentThread(); 
             System.out.println("定时任务1:"+current.getId());
             logger.info("ScheduledTest.executeFileDownLoadTask 定时任务1:"+current.getId()+ ",name:"+current.getName());
         }
     }


*******
用上面的方式可以非常简单方式实现一个定时任务，满足一般的业务需求。但这样配置出来的任务是单线程执行的。不论有多少个定时任务(一个@Scheduled标记表示一个定时任务)，都是一个线程串行执行的，必须一个任务结束后才会启动下一个任务。  
*******

## SchedulingConfigurer
实现SchedulingConfigurer用于增加线程池支持。
Example:  the following example demonstrates how to customize the Executor used to execute scheduled tasks
     @Configuration
     @EnableScheduling
     public class ScheduleConfig implements SchedulingConfigurer {
         @Override
         public void configureTasks(ScheduledTaskRegistrar taskRegistrar) {
             taskRegistrar.setScheduler(taskExecutor());
         }
 
         @Bean(destroyMethod="shutdown")
         public Executor taskExecutor() {
             return Executors.newScheduledThreadPool(100);
         }
     }
*******
实现了SchedulingConfigurer接口后可以实现定时任务的并行处理。但需要注意的，这只是多个任务之间的并行处理（一个@Schedule标记表示一个任务），但同一个任务还是得等上一次结束后才会启动下一次。
*******

# 4. 开发说明--基于Spring TaskScheduler的定时任务



# 3. 开发说明--不同的定时任务的并发执行  
我们从EnableScheduling开始说起。
[官方文档：EnableScheduling](https://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/scheduling/annotation/EnableScheduling.html)  

      @Configuration
      @EnableScheduling
      public class AppConfig {
           @Scheduled(fixedRate=1000)
           public void work() {
               // task execution logic
           }
       }



以下这个例子就是向ScheduledTaskRegistrar注入了一个线程池。达到的效果就是如果有两个任务（两个@Schedule标记的任务），则不用再共用一个线程，不同的任务可以分到不同的线程处理。
For example, the following example demonstrates how to customize the Executor used to execute scheduled tasks:    

******
以上也是比较简单的。但是需要注意的是：即使配置了：@Scheduled(fixedRate = 1000)，
我们需要的是Concurrent，请看下一章节。 

*******

# 4. 开发说明--同一个定时任务的并发执行
我们从[TaskScheduler](https://docs.spring.io/spring/docs/current/javadoc-api/org/springframework/scheduling/TaskScheduler.html)开始说起。  

