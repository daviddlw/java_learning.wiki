### Log4j配置

```
log4j.rootLogger=INFO,stdout,D,E

log4j.appender.stdout=org.apache.log4j.ConsoleAppender
log4j.appender.stdout.Target=System.out
log4j.appender.stdout.layout=org.apache.log4j.PatternLayout
log4j.appender.stdout.layout.ConversionPattern=%-d{yyyy-MM-dd HH:mm:ss,SSS} [%c]-[%p] %m%n

log4j.appender.D=org.apache.log4j.DailyRollingFileAppender
log4j.appender.D.File=${catalina.home}/logs/biz_log/info.log
log4j.appender.D.Threshold=INFO
log4j.appender.D.Append=true
log4j.appender.D.layout=org.apache.log4j.PatternLayout
log4j.appender.D.layout.ConversionPattern=%d{yyyy-MM-dd HH:mm:ss,SSS} [%t] [%c] [%p] - %m%n

log4j.appender.E=org.apache.log4j.DailyRollingFileAppender
log4j.appender.E.File=${catalina.home}/logs/biz_log/error.log
log4j.appender.E.Threshold=ERROR
log4j.appender.E.Append=true
log4j.appender.E.layout=org.apache.log4j.PatternLayout
log4j.appender.E.layout.ConversionPattern=%d{yyyy-MM-dd HH:mm:ss,SSS} [%t] [%c] [%p] - %m%n
```

### dbconfig配置

```
db.driver=com.mysql.jdbc.Driver
db.url=jdbc:mysql://localhost:3306/test?useUnicode=true&characterEncoding=UTF-8

db.username=root
db.password=123456

db.preferredTestQuery=select count(*) from Dual
db.idleConnectionTestPeriod=60000
db.testConnectionOnCheckin=true
db.testConnectionOnCheckout=true
db.maxIdleTime=0
db.initPoolSize=10
db.minPoolSize=10
db.maxPoolSize=100
db.maxStatements=0
db.acquireIncrement=10
db.checkoutTimeout=30000
db.acquireRetryAttempts=10
db.breakAfterAcquireFailure=false
```