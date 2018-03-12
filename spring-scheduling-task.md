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

更多配置参见[官方文档：The @Scheduled Annotation in Spring](http://www.baeldung.com/spring-scheduled-tasks)

## @EnableScheduling：  
 Ensures that a background task executor is created. Without it, nothing gets scheduled.