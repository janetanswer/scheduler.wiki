# 1. 基础概念说明
该文档围绕Spring本身提供的定时任务(Scheduling Tasks)进行说明。


# 2. 开发说明--单线程定时任务 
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

cron后面跟着一个时间表达式，可以通过简单的配置就能完成各种时间的配置，我们通过CRON表达式几乎可以完成任意的时间搭配，它包含了六或七个域：  
Seconds : 可出现", - * /"四个字符，有效范围为0-59的整数  
Minutes : 可出现", - * /"四个字符，有效范围为0-59的整数  
Hours : 可出现", - * /"四个字符，有效范围为0-23的整数  
DayofMonth : 可出现", - * / ? L W C"八个字符，有效范围为0-31的整数  
Month : 可出现", - * /"四个字符，有效范围为1-12的整数或JAN-DEC  
DayofWeek : 可出现", - * / ? L C #"四个字符，有效范围为1-7的整数或SUN-SAT两个范围。1表示星期天，2表示星期一， 依次类推  
Year : 可出现", - * /"四个字符，有效范围为1970-2099年  

下面简单举几个例子：  
"0 0 12 * * ?"    每天中午十二点触发  
"0 15 10 ? * *"    每天早上10：15触发  
"0 15 10 * * ?"    每天早上10：15触发  
"0 15 10 * * ? *"    每天早上10：15触发  
"0 15 10 * * ? 2005"    2005年的每天早上10：15触发  
"0 * 14 * * ?"    每天从下午2点开始到2点59分每分钟一次触发  
"0 0/5 14 * * ?"    每天从下午2点开始到2：55分结束每5分钟一次触发  
"0 0/5 14,18 * * ?"    每天的下午2点至2：55和6点至6点55分两个时间段内每5分钟一次触发  
"0 0-5 14 * * ?"    每天14:00至14:05每分钟一次触发  
"0 10,44 14 ? 3 WED"    三月的每周三的14：10和14：44触发  
"0 15 10 ? * MON-FRI"    每个周一、周二、周三、周四、周五的10：15触发  

更多配置参见[The @Scheduled Annotation in Spring](http://www.baeldung.com/spring-scheduled-tasks)

## @EnableScheduling    
 Ensures that a background task executor is created. Without it, nothing gets scheduled.

*******
用上面的方式可以非常简单方式实现一个定时任务，满足一般的业务需求。但这样配置出来的任务是单线程执行的。不论有多少个定时任务(一个@Scheduled标记表示一个定时任务)，都是一个线程串行执行的，必须一个任务结束后才会启动下一个任务。  
如果我们希望多个任务的执行互相不影响，请看下面的章节。
*********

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

默认情况下，会去在容器中找一个名字为taskScheduler的bean，或者是找一个ScheduledExecutorService 的bean。如果这两个都找不到，就会创建一个默认本地的单线程的scheduler，注册到ScheduledTaskRegistrar中。这个线程是用于执行定时任务的。  
By default, will be searching for an associated scheduler definition: either a unique TaskScheduler bean in the context, or a TaskScheduler bean named "taskScheduler" otherwise; the same lookup will also be performed for a ScheduledExecutorService bean. If neither of the two is resolvable, a local single-threaded default scheduler will be created and used within the registrar.  

如果需要扩展对定时任务的控制，这个@Configuration的类就要去实现`SchedulingConfigurer`接口。这个允许去访问ScheduledTaskRegistrar，注入不同的taskScheduler。  
When more control is desired, a @Configuration class may implement `SchedulingConfigurer`. This allows access to the underlying ScheduledTaskRegistrar instance.   

以下这个例子就是向ScheduledTaskRegistrar注入了一个线程池。达到的效果就是如果有两个任务（两个@Schedule标记的任务），则不用再共用一个线程，不同的任务可以分到不同的线程处理。
For example, the following example demonstrates how to customize the Executor used to execute scheduled tasks:    


     @Configuration
     @EnableScheduling
     public class AppConfig implements SchedulingConfigurer {
         @Override
         public void configureTasks(ScheduledTaskRegistrar taskRegistrar) {
             taskRegistrar.setScheduler(taskExecutor());
         }

         @Bean(destroyMethod="shutdown")
         public Executor taskExecutor() {
             return Executors.newScheduledThreadPool(100);
         }
     }

******
以上也是比较简单的。但是需要注意的是：即使配置了：@Scheduled(fixedRate = 1000)，但同一个任务还是得等上一次结束后才会启动下一次。
我们需要的是Concurrent，请看下一章节。 

*******

# 4. 开发说明--同一个定时任务的并发执行
我们从[TaskScheduler](https://docs.spring.io/spring/docs/current/javadoc-api/org/springframework/scheduling/TaskScheduler.html)开始说起。  

