serPrint 命令行参数介绍

serPrint 与mqtt服务器连接, 从而显示来自serT终端透传的数据.
与serT终端配置不同, serPrint只需要制定mqtt服务器(包括域名,端口,用户名,密码,数据Topic),不需要制定波特率.

以下示例使用的服务器配置仅作示意!

### 1. 无参数,使用默认参数连接mqtt服务器
(v0.1 中, 默认服务器设置为eclipse mqtt server, 无密码, 用户可以在程序中修改, 下同)

`java -jar serPrint.jar`

回显:
broker = [tcp://iot.eclipse.org:1883], username = [null], password = [null], topic = [sertcom_123].

### 2.1个参数,指定 datatopic

`java -jar serPrint.jar data2`

回显:
broker = [tcp://iot.eclipse.org:1883], username = [null], password = [null], topic = [data2].

### 3.2个参数(暂不支持)

### 4.3个参数, 指定server, 端口, datatopic

`java -jar serPrint.jar v.vvlogic.com 9001 data2`

回显:
broker = [tcp://v.vvlogic.com:9001], username = [null], password = [null], topic = [data2].

### 4.4个参数(暂不支持)

### 5.5个参数, 全参数
使用全参数连接mqtt服务器(服务器为 v.vvlogic.com, 端口9001, 用户名xx, 密码=pass, 数据topic=sertdatatopic)

`java -jar serPrint.jar f.vvlogic.com 9001 xx pass sertdatatopic`

回显:
broker = [tcp://f.vvlogic.com:9001], username = [xx], password = [pass], topic = [sertdatatopic].