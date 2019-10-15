# 1.环境准备
    
    IDEA,Mysql,jdk1.8
    
# 2.代码导入
git clone https://github.com/lyg123/EasyReport.git
    
# 3.依赖库下载
遇到的问题Jar下载不到。修改maven配置文件，如下，在mirrors下增加内容，下载更快更全。
```xml
<mirror>
	<id>nexus</id>
	<mirrorOf>central</mirrorOf>
	<name>outside nexus repository</name>
	<url>https://repo.spring.io/plugins-release/</url>
</mirror> 

```

# 4.配置文件修改
从dev.properties中copy相应的值到配置文件中，并修改为mysql数据库。因为官方是从mvn命令启动的，我想改成main方式启动。


```yml

server:
  port: 19099
  error:
    whitelabel:
      enabled: false
  tomcat:
    max-threads: 2000
    accept-count: 2000
    max-connections: 5000
    min-spare-threads: 4
  connection-timeout: 5000
#
# easytoolsoft
#
easytoolsoft:
    easyreport:
        common:
            item1: item1
            item2: item2
        env:
            app-name: EasyReport
            name: dev
            version: 2.1
        member:
            datasource:
                driver-class-name: com.mysql.jdbc.Driver
                password: 123456
                url: jdbc:mysql://localhost:3306/easyreport?tinyInt1isBit=false&useUnicode=true&characterEncoding=utf-8&autoReconnect=true&failOverReadOnly=false&zeroDateTimeBehavior=convertToNull
                username: root
        meta:
            datasource:
                driver-class-name: com.mysql.jdbc.Driver
                password: 123456
                url: jdbc:mysql://localhost:3306/easyreport?tinyInt1isBit=false&useUnicode=true&characterEncoding=utf-8&autoReconnect=true&failOverReadOnly=false&zeroDateTimeBehavior=convertToNull
                username: root
        shiro:
            filters: authc,membership

#
# spring
#
spring:
    messages:
        always-use-message-format: true
        basename: messages/messages
        cache-seconds: 3600
    mvc:
        favicon:
            enabled: false
    thymeleaf:
        mode: HTML
    h2:
        console:
            enabled: true
            path: /h2
    jpa:
        database-platform: org.hibernate.dialect.MysqlDialect
        hibernate:
            ddl-auto: none
#
# logging
#
logging:
  config: classpath:conf/logging/logback-spring.xml
  path: easyreport-web/target/logs
  level:
    default: INFO
    ucenter: debug
    mybatis: debug
#
# management
#
management:
    security:
        enabled: false
    add-application-context-header: false
#
# custom spring mvc
#
my:
    spring:
        mvc:
            response-body:
                base-package: com.easytoolsoft.easyreport.web.controller

```

# 5.数据库改为本地mysql数据库

因为用内存数据库H2启动后，EasyReport界面显示乱码。

启动方式修改为main启动。
示例sql导入到mysql中
修改文件如下schema.sql，data.sql，支持mysql就行。

# 6.修改源码
## 6.1 启动不加载示例sql
`MemberDataSourceConfig.java#dataSource`
修改后如下
```java
    @Primary
    @Bean(name = "memberDataSource")
    public DataSource dataSource() {
        DruidDataSource dsh = firstDataSourceProperties().initializeDataSourceBuilder().type
            (DruidDataSource.class).build();
        dsh.setValidationQuery("select 1");
//        Resource initSchema = new ClassPathResource("schema.sql");
//        Resource initData = new ClassPathResource("data.sql");
//        ResourceDatabasePopulator databasePopulator = new ResourceDatabasePopulator(initSchema, initData);
//        databasePopulator.setSqlScriptEncoding("utf-8"); // 执行sql时指定编码，笔者加的
//        DatabasePopulatorUtils.execute(databasePopulator, dsh);
        return dsh;
```
## 6.2 `MySqlQueryer`代码修改
因为该方法中的preprocessSqlText导致sql改写后加上了limit 1，故结果集只有1条，所以注释掉该方法
# 7.启动
http://localhost:19099 admin/123456
展示图
![首页](https://oscimg.oschina.net/oscnet/3525ac6a236b7726f8cba0d3105d11838f3.jpg)

![图表](https://oscimg.oschina.net/oscnet/5f8e937310c5c0e85ce77b1896c1cd2118e.jpg)

# 8.学习源码
`CustomOpLogAspect` 访问事件入库，SpringAOP注解实现，代码用`@OpLog`标记
比如`PermissionController#list`方法

`CurrentUserMethodArgumentResolver`绑定当前登录的用户

`ResponseBodyWrapHandler`如果是自定义的Controller包下，则转成统一的`ResponseResult`给前端

`ContextInitDataFilter`初始化系统名称，版本信息加入到Request上下文中

`CustomErrorController`自定义错误信息，如Http status 401，403，404，500

`report/table/getData.json`请求，参数是报表uid，响应：报表table
等等，待续。

