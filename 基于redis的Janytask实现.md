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
## host+port+……  
<pre>
<code>
<?xml version="1.0" encoding="UTF-8"?>  
<beans xmlns="http://www.springframework.org/schema/beans"  
       xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"  
       xmlns:context="http://www.springframework.org/schema/context"  
       xmlns:janytask="http://www.mzhong.cn/schema/janytask"  
       xsi:schemaLocation="http://www.springframework.org/schema/beans http://www.springframework.org/schema/beans/spring-beans.xsd  
            http://www.mzhong.cn/schema/janytask http://www.mzhong.cn/schema/janytask.xsd  
            http://www.springframework.org/schema/context http://www.springframework.org/schema/context/spring-context.xsd">  
    <janytask:application basePackage="cn.mzhong">  
        <janytask:provider-redis host="mzhong.cn" port="6379"/>  
        <janytask:conf-queue idleInterval="5000"/>  
    </janytask:application>  
</beans>
</code>
</pre>