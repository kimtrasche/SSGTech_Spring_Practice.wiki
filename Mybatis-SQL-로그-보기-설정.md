### pom.xml 추가
```xml
<!-- Mybatis sql 로그 나오는거 -->
<dependency>
    <groupId>org.bgee.log4jdbc-log4j2</groupId>
    <artifactId>log4jdbc-log4j2-jdbc4</artifactId>
    <version>1.16</version>
</dependency>		
```

### root-context Datasource 수정
```xml
<!-- Data Connection 등록 -->
<bean id="dataSource" class="org.springframework.jdbc.datasource.DriverManagerDataSource">
    <!-- <property name="driverClassName" value="oracle.jdbc.driver.OracleDriver"></property>
    <property name="url" value="jdbc:oracle:thin:@127.0.0.1:1521:xe"></property> -->
    
    <property name="driverClassName" value="net.sf.log4jdbc.sql.jdbcapi.DriverSpy"></property>
    <property name="url" value="jdbc:log4jdbc:oracle:thin:@127.0.0.1:1521:xe"></property>
    <property name="username" value="hr"></property>
    <property name="password" value="hr"></property>
</bean>

```

### src/main/resources/log4jdbc.log4j2.properties 신규생성
```
log4jdbc.spylogdelegator.name=net.sf.log4jdbc.log.slf4j.Slf4jSpyLogDelegator
```

### src/main/resources/logback.xml 신규생성
```xml
<?xml version="1.0" encoding="UTF-8"?>
<configuration>
    <include resource="org/springframeworkboot/logging/logback/base.xml"/>
    
    log4jdbc-log4j2
    <logger name="jdbc.sqlonly" level="DEBUG"/>
    <logger name="jdbc.sqltiming" level="INFO"/>
    <logger name="jdbc.audit" level="WARN"/>
    <logger name="jdbc.resultset" level="ERROR"/>
    <logger name="jdbc.resultsettable" level="ERROR"/>
    <logger name="jdbc.connection" level="DEBUG"/>

</configuration>
```