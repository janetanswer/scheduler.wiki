# 基础概念说明
该文档主要包括[Quartz](http://www.quartz-scheduler.org/)的介绍、以及SpringBoot和Quartz的集成使用方法。

# 相关接口说明
## Scheduler  
* Scheduler：调度容器，一个调度容器中可以注册多个JobDetail和Trigger。当Trigger与JobDetail组合，就可以被Scheduler容器调度了。the main API for interacting with the scheduler.  
* Scheduler使用说明：在使用scheduler之前，得先实例化它，通常是用SchedulerFactory来获取一个scheduler实例。当一个scheduler实例化后，就可以进行“start”，“设置为备用模式”，“shutdown”等操作。也可以使用“add”、“remove”、“list Jobs and Triggers”及其他操作。一个scheduler被关闭以后，不能再重启，只能重新实例化。scheduler进行“start”操作以后，Triggers 才会触发。   

## Job && JobDetail && JobBuilder && Job “Instances”
* Job表示一个工作，要执行的具体内容。此接口中只有一个方法：void execute(JobExecutionContext context)。an interface to be implemented by components that you wish to have executed by the scheduler.   
* JobDetail表示一个具体的可执行的调度程序，Job是这个可执行程调度程序所要执行的内容，另外JobDetail还包含了这个任务调度的方案和策略。 used to define instances of Jobs.  
该对象在Job被添加给scheduler的时候被Quartz client(your program)创建。  
当实现Job接口的时候，只有一个execute(JobExecutionContext context)方法需要实现，这个方法里指定了具体的任务要做什么，同时Quartz还需要知道这个job的一些其他设置参数，这个时候，就需要JobDetailClass这个类了。
* JobBuilder：used to define/build JobDetail instances, which define instances of Jobs. 
* Job “Instances”：在该文档中，我们将JobDetail 称为“job definition” or “JobDetail instance”或者就是“job”，每个执行的job任务称为“job instance” or “instance of a job definition”。In “Quartz speak”, we refer to each stored JobDetail as a “job definition” or “JobDetail instance”, and we refer to a each executing job as a “job instance” or “instance of a job definition”. Usually if we just use the word “job” we are referring to a named definition, or JobDetail. When we are referring to the class implementing the job interface, we usually use the term “job class”.

## Trigger && TriggerBuilder
 Trigger：触发器，觉得任务以什么频率进行操作。a component that defines the schedule upon which a given Job will be executed. 
 TriggerBuilder： used to define/build Trigger instances.  



# 使用说明
## Spring || Spring Boot集成
* 定义任务类
public class CustomerJob {  
  
    public void execute(){  
          //这儿插入具体的调度任务  
    }  
}  

* 定义JobDetail：org.springframework.scheduling.quartz.MethodInvokingJobDetailFactoryBean  

Spring 配置：  

      <bean id="quartzLine" class="org.springframework.scheduling.quartz.MethodInvokingJobDetailFactoryBean">  
         <property name="targetObject" ref="CustomerJob " />  
         <property name="targetMethod" value="execute" />  
      </bean> 

SpringBoot Bean定义：  

      @Bean(name = "detailFactoryBean")  
      public MethodInvokingJobDetailFactoryBean detailFactoryBean(CustomerJob job){  
              MethodInvokingJobDetailFactoryBean bean = new MethodInvokingJobDetailFactoryBean ();  
              bean.setTargetObject (job);  
              bean.setTargetMethod ("execute");  
              bean.setConcurrent (false);  
              return bean;  
      }  

> bean.setConcurrent (false): 将并发执行关闭。如果不设置“concurrent”为false，很可能带来并发或者死锁的问题，而且几率较小，不容易复现，请大家使用的时候注意设置“concurrent”。









## Job 的使用说明：  
+ job的定义是通过JobBuilder的build方法。  
+ 当一个Job的trigger触发的时候，execute(..)方法会被scheduler的一个工作线程调用，JobExecutionContext对象会将job实例和一些运行环境等信息带给execute(..)方法，这些信息包括“a handle to the Scheduler that executed it”，“a handle to the Trigger that triggered the execution”，“the job’s JobDetail object”和其它一些信息。  
When the Job’s trigger fires (more on that in a moment), the execute(..) method is invoked by one of the scheduler’s worker threads. The JobExecutionContext object that is passed to this method provides the job instance with information about its “run-time” environment - a handle to the Scheduler that executed it, a handle to the Trigger that triggered the execution, the job’s JobDetail object, and a few other items.

+ JobDetail  
该对象在Job被添加给scheduler的时候被Quartz client(your program)创建。  
当实现Job接口的时候，只有一个execute(JobExecutionContext context)方法需要实现，这个方法里指定了具体的任务要做什么，同时Quartz还需要知道这个job的一些其他设置参数，这个时候，就需要JobDetailClass这个类了。 
While a job class that you implement has the code that knows how do do the actual work of the particular type of job, Quartz needs to be informed about various attributes that you may wish an instance of that job to have. This is done via the JobDetail class。  
The JobDetail object is created by the Quartz client (your program) at the time the Job is added to the scheduler. It contains various property settings for the Job, as well as a JobDataMap, which can be used to store state information for a given instance of your job class. It is essentially the definition of the job instance, and is discussed in further detail in the next lesson.   
    > JobDetail job = newJob(HelloJob.class)
      .withIdentity("myJob", "group1") // name "myJob", group "group1"
      .build();

+ JobDataMap：  
每次scheduler执行任务，在调用 execute(..) 方法之前，都会新建一个Job的实例。当执行完以后，这个Job的实例都会被回收。所以在job的实例里存放任何内容都是没用的，所以如果要想保留一些job的状态信息，就要使用JobDetail 中的 JobDataMap。 
Notice that we give the scheduler a JobDetail instance, and that it knows the type of job to be executed by simply providing the job’s class as we build the JobDetail. Each (and every) time the scheduler executes the job, it creates a new instance of the class before calling its execute(..) method. When the execution is complete, references to the job class instance are dropped, and the instance is then garbage collected. One of the ramifications of this behavior is the fact that jobs must have a no-argument constructor (when using the default JobFactory implementation). Another ramification is that it does not make sense to have state data-fields defined on the job class - as their values would not be preserved between job executions.  
You may now be wanting to ask “how can I provide properties/configuration for a Job instance?” and “how can I keep track of a job’s state between executions?” The answer to these questions are the same: the key is the JobDataMap, which is part of the JobDetail object.  
如果用了持久化的JobStore，对于存到JobDataMap里的对象就要谨慎一些了，可能会遇到持久化的问题。    
因为Triggers 也是可以关联JobDataMaps 。从JobExecutionContext 中获取的JobDataMaps 是两个的集合，会存在同名的属性被覆盖的问题。

    > JobDetail job = newJob(DumbJob.class)  
      .withIdentity("myJob", "group1") // name "myJob", group "group1"  
      .usingJobData("jobSays", "Hello World!")  
      .usingJobData("myFloatValue", 3.141f)  
      .build();




+ Job State and Concurrency  
@DisallowConcurrentExecution ：这个注解是加到job class上的，用于告诉quartz，对于一个job definition，不要同时执行多个job任务。注意这个限制是放到job definition（jobDetail）上的，所以如果是多个jobDetail，是可以同时运行的。
@PersistJobDataAfterExecution ：这个注解是加到job class上的，用于告诉quartz，在每次任务执行成功完成后，update the stored copy of the JobDetail’s JobDataMap。这个注解也是作用于jobDetail对象上的。



## Tirgger的使用说明：
+ tirgger的定义是通过TriggerBuilder的build方法。
+ Trigger对象被用于触发job的执行。
Trigger objects are used to trigger the execution (or ‘firing’) of jobs. When you wish to schedule a job, you instantiate a trigger and ‘tune’ its properties to provide the scheduling you wish to have. Triggers may also have a JobDataMap associated with them - this is useful to passing parameters to a Job that are specific to the firings of the trigger. Quartz ships with a handful of different trigger types, but the most commonly used types are SimpleTrigger and CronTrigger.

+ SimpleTrigger is handy if you need ‘one-shot’ execution (just single execution of a job at a given moment in time), or if you need to fire a job at a given time, and have it repeat N times, with a delay of T between executions. CronTrigger is useful if you wish to have triggering based on calendar-like schedules - such as “every Friday, at noon” or “at 10:15 on the 10th day of every month.”

+ 为什么要把Jobs和Triggers对象分开设计？  
Why Jobs AND Triggers? Many job schedulers do not have separate notions of jobs and triggers. Some define a ‘job’ as simply an execution time (or schedule) along with some small job identifier. Others are much like the union of Quartz’s job and trigger objects. While developing Quartz, we decided that it made sense to create a separation between the schedule and the work to be performed on that schedule. This has (in our opinion) many benefits.  For example, Jobs can be created and stored in the job scheduler independent of a trigger, and many triggers can be associated with the same job. Another benefit of this loose-coupling is the ability to configure jobs that remain in the scheduler after their associated triggers have expired, so that that it can be rescheduled later, without having to re-define it. It also allows you to modify or replace a trigger without having to re-define its associated job.




[Quartz配置](http://www.quartz-scheduler.org/documentation/quartz-2.2.x/configuration/)。 比较常用的是以下两类：
 - [Configure Main Scheduler Settings](http://www.quartz-scheduler.org/documentation/quartz-2.2.x/configuration/ConfigMain.html)  
 - [Quartz Configuration Reference](http://www.quartz-scheduler.org/documentation/quartz-2.2.x/configuration/ConfigThreadPool.html)
# Quartz Configuration Reference
The best way to configure Quartz is to edit a quartz.properties file, and place it in your application’s classpath.  

 