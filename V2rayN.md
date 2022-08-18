#  生成V2rayN订阅的原理

V2rayN的订阅格式具体可以参考[V2rayN的文档](https://github.com/2dust/v2rayN/wiki)

V2rayN的订阅原理是客户端向服务器发送一个get请求，服务器端返回一串字符串
<br/>其中有两种形式的字符串都可以被V2rayN所接受

那么我们分析一下这两种字符串是什么吗，怎么来的？

1、一开始是json格式的节点信息<br/>
![](./images/json.jpg)


2、然后将json格式的节点信息转换成byte数组，然后再对这个byte数组进行base64加密，生成加密的字符串，然后字符串再拼接上协议头,这就是V2rayN可以接受的第一种类型的字符串

vmess://base64(Configuration)<br/>
ss://base64(Configuration)<br/>
socks://base64(Configuration)<br/>

3、除此之外还可以将多个以上形式的字符串,拼接上换行符"\n",再进行一次整体的base64加密，这就是第二种VrayN可以接受的字符串格式

~~~java
for(Object proxy:proxyList){
    V2Proxy v2Proxy = new V2Proxy().addProxyInfo((Proxy) proxy);
    try {
        //将json对象转换成byte数组,base64只能对原始byte类型的数组进行加密
        byte[] bytes1 = objectMapper.writeValueAsBytes(v2Proxy);
        //对byte数组进行加密,形成的字符串,拼接上协议头,再拼接上换行符
        String base64 = Base64.getEncoder().encodeToString(bytes1);
        String proxyStr = "vmess://"+base64+"\n";
        sw.write(proxyStr);
    } catch (JsonProcessingException e) {
        e.printStackTrace();
    }
}
//对整体再进行一次base64加密,获得最终要传给客户端的字符串
byte[] bytes2 = sw.toString().getBytes(StandardCharsets.UTF_8);
String finalstr = Base64.getEncoder().encodeToString(bytes2);
~~~