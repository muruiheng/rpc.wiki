

## 1、安装配置环境## 

OS：linux redhat6.5 64bit

 JDK： 1.7.1

zookeeper: 3.4.6

## 2、下载zookeeper安装文件

下载地址：http://archive.apache.org/dist/zookeeper/stable/

 

## 3、 安装zookeeper

 使用tar命令解压zookeeper的压缩文件即可

tar  /usr/loca/zookeeper-3.4.6.tar.gz /usr/local

 

## 4、配置zookeeper

首先修改机器hostName

vi /etc/hosts

内容为：

10.1.19.130 hadoop01
10.1.19.132 hadoop02
10.1.19.134 hadoop03

 

将zookeeper 根目录下 conf/zoo_sample.cfg文件重命名为 conf/zoo.cfg
### 4.1.tickTime：CS通信心跳时间
Zookeeper 服务器之间或客户端与服务器之间维持心跳的时间间隔，也就是每个 tickTime 时间就会发送一个心跳。tickTime以毫秒为单位。
tickTime=2000 

### 4.2.initLimit：LF初始通信时限
集群中的follower服务器(F)与leader服务器(L)之间初始连接时能容忍的最多心跳数（tickTime的数量）。
initLimit=5 

### 4.3.syncLimit：LF同步通信时限
集群中的follower服务器与leader服务器之间请求和应答之间能容忍的最多心跳数（tickTime的数量）。
syncLimit=2 
 
### 4.4.dataDir：数据文件目录
Zookeeper保存数据的目录，默认情况下，Zookeeper将写数据的日志文件也保存在这个目录里。
dataDir=/usr/local/zookeeper-3.4.6/data 

### 4.5.clientPort：客户端连接端口
客户端连接 Zookeeper 服务器的端口，Zookeeper 会监听这个端口，接受客户端的访问请求。
clientPort=2181

### 4.6.服务器名称与地址：集群信息（服务器编号，服务器地址，LF通信端口，选举端口）
这个配置项的书写格式比较特殊，规则如下：
server.N=YYY:A:B
server.1=hadoop01:2888:3888
server.2=hadoop02:2888:3888
server.3=hadoop03:2888:3888
##  5、 在/usr/local/zookeeper-3.4.6/data 目录下创建myid文件
在这个文件中根据 4.6步中的配置，设置本节点ID 例如 server.1=hadoop01:2888:3888 表示在 hadoop01 机器中的myid文件值为1，然后依次类推
 
## 6、设置好三台机器之后启动zookeeper
[root@hadoop01 zookeeper-3.4.6]# ./bin/zkServer.sh start
 
在启动第一台机器之后集群是不能立即正常工作的，需要启动大于集群数量的服务数量之后，集群才能正常工作；例如本次测试为3台虚拟机， 那么需要在启动第二台服务之后，集群才能正常工作
 
所有服务启动之后，通过 ./bin/zkServer.sh status 验证服务是否正常运行
[root@hadoop01 zookeeper-3.4.6]# ./bin/zkServer.sh status
JMX enabled by default
Using config: /usr/local/zookeeper-3.4.6/bin/../conf/zoo.cfg
Mode: leader
 
说明集群已经正常工作