Welcome to the blog wiki!

visualJVM 监控 tomcat
 1. tomcat conf/server.xml 添加如下代码
```html
 <Listener className="org.apache.catalina.mbeans.JmxRemoteLifecycleListener"  
          rmiRegistryPortPlatform="10001" rmiServerPortPlatform="10002" /> 
```


```javascript

var canvas = document.getElementById("canvas");

var context = canvas.getContext("2d");

```