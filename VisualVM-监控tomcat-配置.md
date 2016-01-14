## visualvm下载地址：

[visualVM download](http://visualvm.java.net/)

1. 在tomcat/conf/server.xml 加上，如下
```HTML
<Listener className="org.apache.catalina.mbeans.JmxRemoteLifecycleListener"
          rmiRegistryPortPlatform="10001" rmiServerPortPlatform="10002" />
```
 
2. 在tomcat/bin/start.sh 最后一行前面加上，如下

```HTML
export JAVA_OPTS="
                  -Dcom.sun.management.jmxremote.ssl=false 
                  -Dcom.sun.management.jmxremote.authenticate=false 
                  -Djava.rmi.server.hostname=192.168.0.109"
```
3. 防火墙打开10001 10002端口

4. success!