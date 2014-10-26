### 关于JavaEE项目构建的若干建议

## 规范数据库设计：

 + 统一字段命名，方便与系统间对接，减少不必要的复杂度。例如 name、create_by、create_date、update_by、remarks等字段各表统一使用。要以文档形式规定常用的字段名，避免各行其是。具体再作讨论；

 + 时间字段统一采用datetime格式，以避免混乱，至于Java中有简单的方式自动将string转为date数据类型，请正视；

 + 表命名为 [系统名-]模块名-具体表，表与表字段皆用小写，命名可适当采用简写（要让人类一眼能看懂），如：ur-system-userinfo可写为ur-sys-user，可考虑省略系统名；

 + 表主键统一采用"id"作字段名，方便统一管理，及考虑使用UUID作为用户表、日志表等表的主键的生成策略，便于多系统表合并的数据唯一性;

 + 对订单、工单等重要操作采取*逻辑删除*，并不真正地从数据库删除，而是采用状态开关;

## Java技术选型及环境相关

 + 使用 **Maven** 构建项目，管理项目报告，管理JAR文件，打包布署，生成站点，持续集成，代码质量检查，etc. 没有理由不用, javor!

 + 使用 **shiro** 作为安全（权限）框架，用来完成认证、授权、加密、会话管理、单点登录、多项目集中权限管理及分布式会话、缓存等功能;

 + 使用 **SiteMesh** 完成Web页面布局、装饰以及与现有Web应用集成，有助于在由大量页面构成的项目中创建一致的页面布局和外观、一致的导航条、一致的布局方案等；

 + 使用 **Joda-Time** 作为时间操作工具库，完全可以满足对时间的任何操作；

 + 使用 **Druid** 作为数据源；

 + 采用JDK7、Tomcat7，本机及服务器的版本要严格统一，以避免惊喜不断；

 + 采用 **Spring 4.x** ：MVC、Transactions;

 + 使用 **Hibernate JPA** 注解作实体映射，取消xml配置方案；

 + 使用 **Spring Data JPA** 简化数据访问层代码编写；

 + 采用 **Hibernate 4.x** ;

 + 使用 **Hibernate Search** 作全文搜索；

 + 使用缓存提高系统性能：**Ehcache** 或 **Guava CacheBuilder**；

 + 使用 **Quartz** 做系统任务调度；

 + 使用Assert作防御式编程；

 + **Slf4j**已经成为Logger的事实标准API，无需多说（在Cluster环境下，考虑使用Logstash做集中化的日志管理）；

 + 采用 **Hibernate Validator** 与Spring MVC作后端数据验证，以防止用户恶意攻击；

 + 标配工具库：**Apache Commons Langs** 、**Guava** 、**Apache Commons IO**；

 + 使用 **Dozer** 来进行异构对象间的复制拷贝；

 + 使用 **Spring Mail** 发送邮件，在开发测试环境中，使用GreenMail模拟Smtp Server；

 + 充分使用集中配置加强系统灵活性，例如，后台contextPath、前端页面访问后缀、文件上传大小限制、数据库连接等；

 + 使用Sonar进行代码质量管理，是除SCM, CI, Issue Tracker和Wiki外，另一个必不可少的项目管理软件；
    
    
## JSP、Javascript、CSS 相关
    
 + 使用 **Spring MVC** 表单标签，在JSP中更轻松地展示Model数据；

 + 使用JSP2.1的 **Taglib** 编写一些JSP代码片段及可复用的组件之类的东西，充分模块化与解耦；   

 + 使用 **YUICompressor** 压缩CSS和JavaScript文件，顺便还能混乱里面的符号。并考虑做在线压缩功能 ；

 + 采用Twitter Bootstrap写页面；

 + 采用JQuery Validate作前端数据验证；

## 项目相关

 + 除业务模块外的其它建议模块：
  + 内容管理：前台新闻、广告、活动、模板及各种展示内容的管理；
   + 开发维护：
     + 静态资源版本控制
     + 任务调度

   + 系统监控：
     + 在线用户列表
     + 数据库监控
     + hibernate监控
     + ehcache监控
     + jvm监控    

## 综合

 + 开发人员在编写模块时如果遇到一个可能会在多处使用的功能，应找相关人员讨论，将其封装成公共插件，并告知开发组所有成员，避免造重复的轮子。磨刀不误砍柴功，请重视。
    