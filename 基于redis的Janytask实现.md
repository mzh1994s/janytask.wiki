## 属性说明
<table>
<tr><th>属性名</th><th>类型</th><th>说明</th><th>默认值</th></tr>
<tr><td>host</td><td>string</td><td>Redis服务器的IP地址、域名等</td><td>localhost</td></tr>
<tr><td>port</td><td>int</td><td>Redis服务器的端口</td><td>6379</td></tr>
<tr><td>password</td><td>string</td><td>Redis服务器的密码</td><td>无</td></tr>
<tr><td>database</td><td>int</td><td>Redis服务器使用的数据库，一般情况下0-15</td><td>0</td></tr>
<tr><td>timeout</td><td>long</td><td>Redis服务器连接超时时间</td><td>0</td></tr>
<tr><td>jedisPoolConfig-ref</td><td>bean</td><td>JedisPoolConfig的引用</td><td>无</td></tr>
<tr><td>jedisPool-ref</td><td>bean</td><td>JedisPool的引用</td><td>无</td></tr>
<tr><td>connectionFactory-ref</td><td>bean</td><td>ConnectionFactory的引用</td><td>无</td></tr>
<tr><td>rootPath</td><td>string</td><td>可以理解为Redis的key前缀</td><td>janytask</td></tr>
</table>

## 使用Redis作为提供商，需要提供Redis基本配置。有以下三种配置方式。  
_1. 指定host、port、timeout、password、database和jedisPoolConfig-ref（jedisPoolConfig-ref可以不指定，不指定将会使用内部创建默认配置）。_  
_2. 指定jedisPool-ref（如果配置此项，1项将失效）。_  
_3. 指定connectionFactory-ref（如果配置此项，1、2项将失效）。_  
### host+port+……  
```
<beans xmlns="http://www.springframework.org/schema/beans"  
       xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"  
       xmlns:janytask="http://www.mzhong.cn/schema/janytask"  
       xsi:schemaLocation="http://www.springframework.org/schema/beans http://www.springframework.org/schema/beans/spring-beans.xsd  
            http://www.mzhong.cn/schema/janytask http://www.mzhong.cn/schema/janytask.xsd">  
    <janytask:application basePackage="cn.mzhong">  
        <janytask:provider-redis host="localhost" port="6379" ……/>  
    </janytask:application>  
</beans>
```
### 指定jedisPoolConfig-ref
```
<?xml version="1.0" encoding="UTF-8"?>
<beans xmlns="http://www.springframework.org/schema/beans"
       xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
       xmlns:janytask="http://www.mzhong.cn/schema/janytask"
       xsi:schemaLocation="http://www.springframework.org/schema/beans http://www.springframework.org/schema/beans/spring-beans.xsd
            http://www.mzhong.cn/schema/janytask http://www.mzhong.cn/schema/janytask.xsd">
    <bean id="jedisPoolConfig" class="redis.clients.jedis.JedisPoolConfig">
        <property name="maxTotal" value="1000"/>
        <property name="maxIdle" value="50"/>
    </bean>
    <janytask:application basePackage="cn.mzhong">
        <janytask:provider-redis host="localhost" port="6379" jedisPoolConfig-ref="jedisPoolConfig"/>
    </janytask:application>
</beans>
```
### 指定jedisPool-ref
```
<?xml version="1.0" encoding="UTF-8"?>
<beans xmlns="http://www.springframework.org/schema/beans"
       xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
       xmlns:janytask="http://www.mzhong.cn/schema/janytask"
       xsi:schemaLocation="http://www.springframework.org/schema/beans http://www.springframework.org/schema/beans/spring-beans.xsd
            http://www.mzhong.cn/schema/janytask http://www.mzhong.cn/schema/janytask.xsd">
    <bean id="jedisPool" class="redis.clients.jedis.JedisPool">
        <constructor-arg value="localhost"/>
        <constructor-arg value="6379"/>
    </bean>
    <janytask:application basePackage="cn.mzhong">
        <janytask:provider-redis jedisPool-ref="jedisPool"/>
    </janytask:application>
</beans>
```
### 指定connectionFactory-ref
此种方式一般用于与Spring内部共享连接池。
```
<?xml version="1.0" encoding="UTF-8"?>
<beans xmlns="http://www.springframework.org/schema/beans"
       xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
       xmlns:janytask="http://www.mzhong.cn/schema/janytask"
       xsi:schemaLocation="http://www.springframework.org/schema/beans http://www.springframework.org/schema/beans/spring-beans.xsd
            http://www.mzhong.cn/schema/janytask http://www.mzhong.cn/schema/janytask.xsd">
    <!-- redis 连接池 -->
    <bean id="jedisPoolConfig" class="redis.clients.jedis.JedisPoolConfig">
        <property name="maxTotal" value="1000" />
        <property name="maxIdle" value="50" />
    </bean>

    <!-- redis 连接工厂 -->
    <bean id="redisConnectionFactory" class="org.springframework.data.redis.connection.jedis.JedisConnectionFactory">
        <property name="hostName" value="localhost"/>
        <property name="port" value="6379"/>
        <property name="poolConfig" ref="jedisPoolConfig"/>
    </bean>

    <janytask:application>
        <janytask:provider-redis connectionFactory-ref="redisConnectionFactory"/>
    </janytask:application>

</beans>
```