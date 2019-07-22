## 属性说明
属性名|类型|说明
host|string|指定redis服务器HostName
port|int|指定redis服务器port
## 使用Redis作为提供商，需要提供Redis基本配置。以下是Redis配置方式
_1. 指定host、port、timeout、password、database和jedisPoolConfig-ref（jedisPoolConfig-ref可以不指定，不指定将会使用内部创建默认配置）。_
_2. 指定jedisPool-ref（如果配置此项，1项将失效）。_
_3. 指定connectionFactory-ref（如果配置此项，1、2项将失效）。_
## host+port+……
`<janytask:application basePackage="cn.mzhong">
    <janytask:provider-redis host="mzhong.cn" port="6379"/>
    <janytask:conf-queue idleInterval="5000"/>
</janytask:application>`