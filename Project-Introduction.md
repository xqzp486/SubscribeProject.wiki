# 项目内容简介

## 前提条件
项目使用的框架：Springboot+mybatisPlus<br/>
项目使用的yaml解析工具是Snakeyaml<br/>
项目使用jjwt做token的验证

项目使用jjwt来签发token,使用时请务必自行更改token的密钥,在JwuUtils里面
本项目以ws、ws+tls、tcp+tls协议的封装为示范，其他协议需要自己再微调一下

## 项目的实现思路

（1）拦截器拦截验证请求，生成uuid
项目使用拦截器来拦截请求，然后验证token是否过期是否合法，验证完token之后，获取token中包含的UUID，查询数据库是否存在该UUID<br/>

（2）根据不同的请求地址和uuid,返回订阅
根据的uuid,查询用户信息，和服务器信息，将用户信息和服务器信息封装成节点信息。

转换节点信息，成规定的格式，生成订阅返回给客户端

## 数据表

首先数据库要准备三张表，一张是用户表，一张是服务器信息表，因为服务器和用户是多对多的关系，因此我们需要准备第三张表，用户表和服务器信息的映射关系表

## 项目细节简述

### 1.项目的几个类介绍

- Server类映射数据库的服务器信息表
- User类映射数据库的用户表
- UserServer类用于映射User和Server关系表
- Proxy代表结点信息，由Server和User类封装而成
- Group代表组信息
- GroupConvert 用途是将Group对象转换成LinkedHashMap，用于封装yaml
- ProxyConvert 用途是将Proxy对象转成LinkedHashMap，用于封装yaml

为什么需要转换成LinkedHashMap，因为Snakeyaml会将读取的yaml文件转换成一系列LinkedHashMap和ArrayList的组合。所以我们必须要把Java对象转换成LinkedHashMap，然后封装进去

## 项目的其他功能

（1）ScheduledTask

ScheduledTask是一个定时任务，该任务主要是和wikihost家的转发服务做对接，功能是每天早上9点，解析转发域名的txt记录，获取转发的IP，和数据库的ip做对比，如果发生变动，则更新IP。

如果需要使用的话，请自行在HttpClientUtils的GET请求头中添加自己的x-api-key和x-api-password。在流量转发服务中可以生成，具体参考wikihost家转发的服务API文档

如果无需使用此功能，删除ScheduledTask和HttpClientUtils即可

（2）interceptor

拦截器，拦截请求，验证token和uuid<br/>
AdminWebConfig 将拦截器注册进Spring容器

（3）exception

全局异常处理，不外暴露自己内部的异常信息，仅返回状态码和提示信息<br/>
ExceptionUtil 是用来将异常写进到日志的工具类<br/>
R 自定义的状态响应码

（4）测试类方法

查询数据库的所有用户，获取uuid，然后根据uuid生成token，然后存入数据库