# 基础概念说明
该文档围绕Spring本身提供的定时任务(Scheduling Tasks)进行说明。
[官方文档：Scheduling Tasks](https://spring.io/guides/gs/scheduling-tasks/)

# 开发说明  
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

更多配置参见[官方文档：The @Scheduled Annotation in Spring](http://www.baeldung.com/spring-scheduled-tasks)

## @EnableScheduling：  
 Ensures that a background task executor is created. Without it, nothing gets scheduled.