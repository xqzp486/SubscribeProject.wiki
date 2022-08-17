# 生成Clash订阅的原理

Clash订阅原理是向订阅的地址发送get请求，下载Clash的配置文件——yaml格式<br/>
因此我们在服务端需要实现的功能是动态的生成一个yaml文件，并将其传输出去

那么如何生成一个yaml文件，这里我们使用的是Snakeyaml<br/>
如果写的是Springboot项目则无需额外引入依赖，因为spring-boot-starter中已经引入了依赖


## 1、Clash配置文件
Clash配置文件可以配置的内容很多,具体可以参考[Clash的文档](https://github.com/Dreamacro/clash/wiki/configuration)

虽然配置内容很多,但大部分配置Clash有默认的值

我们只需要对必要的部分进行配置覆盖,其中**必须配置的组成部分有三个**

* 第一部分是结点的信息
* 第二部分是结点所属的组信息
* 第三部分是路由规则

![最简单的配置文件格式](./images/1.jpg)

其中路由规则有时候内容会很多，且大部分情况下无需动态生成，所以我们可以准备一个原始的配置文件，原始的配置文件包含路由规则，然后我们动态的填充其他部分即可

## 2、Snakeyaml
Snakeyaml会将Clash配置文件映射成一系列LinkedHashMap和ArrayList的组合<br/>
比如每一个结点的信息都会被封装成一个LinkedHashMap<br/>
所有的结点会被封装成一个ArrayList<br/>

![](./images/2.png)

## 3、yaml文件的生成逻辑
（1）准备一个原始的yaml文件，里面包含路由规则

上文论述，我们没必要从零开始生成一个yaml，这样太麻烦。因为路由规则内容较长，且相对固定，没必要动态生成。

（2）将原始的yaml文件转换成Java的对象，Snakeyaml会将其转换成LinkedHashMap<String,Object><br/>

（3）查询必要的信息并转换格式，并封装进LinkedHashMap<String,Object>

（4）再将LinkedHashMap<String,Object>转换成StringBuffer，然后把StringBuffer放入到输出流中，即可完成文件的下载。