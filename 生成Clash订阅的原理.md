# 生成Clash订阅——Java

## 前提条件
项目使用的框架：Springboot+mybatisPlus<br/>
项目使用的yaml解析工具是Snakeyaml<br/>

项目使用拦截器来拦截请求，然后验证token，验证完token之后，获取token中包含的UUID，查询数据库是否存在该UUID<br/>

项目使用jjwt来签发token,使用时请务必自行更改token的密钥,在JwuUtils里面。

本项目以ws、ws+tls、tcp+tls协议的封装为示范，其他协议需要自己再微调一下

## 简介
Clash订阅原理是向订阅的地址发送get请求，下载Clash的配置文件——yaml格式<br/>
因此我们在服务端需要实现的功能是动态的生成一个yaml文件，并将其传输出去

那么如何生成一个yaml文件，这里我们使用的是Snakeyaml<br/>
如果写的是Springboot项目则无需额外引入依赖，因为spring-boot-starter中已经引入了依赖

## 一、Clash配置文件和Snakeyaml

### 1、Clash配置文件

我们首先观察一下Clash配置文件，Clash的配置文件必须的组成部分有三个

* 第一部分是结点的信息
* 第二部分是结点所属的组信息
* 第三部分是路由规则

![最简单的配置文件格式](./images/1.jpg)

其中路由规则有时候内容会很多，且大部分情况下无需动态生成，所以我们可以准备一个原始的配置文件，原始的配置文件包含路由规则，然后我们动态的填充其他部分即可

### 2、Snakeyaml
Snakeyaml会将Clash配置文件映射成一系列LinkedHashMap和ArrayList的组合<br/>
比如每一个结点的信息都会被封装成一个LinkedHashMap<br/>
所有的结点会被封装成一个ArrayList<br/>

![](./images/2.png)

## 三、项目的实现思路

目标是根据不同的uuid，返回相应的yaml文件

### 1、数据的封装和转换

首先数据库要准备三张表，一张是用户表，一张是服务器信息表，因为服务器和用户是多对多的关系，因此我们需要准备第三张表，用户表和服务器信息的映射关系表

查询出用户信息和服务器信息，将其封装成结点信息
同时封装组信息

将组信息和结点信息分别转换成ArrayList<LinkedHashMap<String,Object>>

### 2、yaml文件生成逻辑

准备一个原始的yaml，里面包含路由规则。上文论述，我们没必要从零开始生成一个yaml，这样太麻烦。因为路由规则内容较长，且相对固定，没必要动态生成。

将原始的yaml文件转换成Java的对象，Snakeyaml会将其转换成LinkedHashMap<String,Object><br/>
将查询并转换好的信息封装进去，然后再将LinkedHashMap<String,Object>转换成StringBuffer，然后把StringBuffer放入到输出流中，即可完成文件的下载。

## 四、项目细节简述

### 1.项目的几个类介绍

- Server类映射数据库的服务器信息表
- User类映射数据库的用户表
- UserServer类用于映射User和Server关系表
- Proxy代表结点信息，由Server和User类封装而成
- Group代表组信息
- GroupConvert 用途是将Group对象转换成LinkedHashMap，用于封装yaml
- ProxyConvert 用途是将Proxy对象转成LinkedHashMap，用于封装yaml

为什么需要转换成LinkedHashMap，因为Snakeyaml会将读取的yaml文件转换成一系列LinkedHashMap和ArrayList的组合。所以我们必须要把Java对象转换成LinkedHashMap，然后封装进去

### 2、项目的其他功能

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
