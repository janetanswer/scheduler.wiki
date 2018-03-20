1. Quartz的JobDetail支持concurrent的设置，同一个任务可以并发执行，即不一定等前一个任务执行完了，才能执行下一个任务
2. Spring Task支持的@Scheduled(fixedDelay = 8*1000)形式，Quartz的SimpleTrigger不支持。