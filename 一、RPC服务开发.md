本节介绍如何开发一个RPC的服务
## 1.1 定义接口
package rpc.junit;

public interface HttpServiceDemo {

	public String helloword(String name);
}
## 1.2 根据接口实现服务
在这一步，需要注意两点：一、必须实现某一个接口， 二、必须添加注解@HttpService 或 @TcpService， 同时需要说明用户实现的是哪一个接口

例如：@HttpService(HttpServiceDemo.class)


以下为示例代码：

package rpc.junit;

import rpc.common.annotation.HttpService;

@HttpService(HttpServiceDemo.class)
public class HttpServiceDemoImpl implements HttpServiceDemo{

	@Override
	public String helloword(String name) {
		// TODO Auto-generated method stub
		String result = "hello "+ name;
		return result;
	}

}

## 1.3 配置Spring的xml文件，用于启动服务
        <!--服务注组件-->
        <bean id="serviceRegistry" class="rpc.server.registry.ZkServiceRegistryImpl">
		<constructor-arg name="registryAddress" value="127.0.0.1:2181"/>
	</bean>
	 <!--服务启组件 -->
	<bean id="rpcServer" class="rpc.server.ExtRpcServer">
		<property name="serviceRegistry" ref="serviceRegistry" />
	</bean>

	 <!--rpc服务-->
	<bean id="httpDemo" class="rpc.junit.HttpServiceDemoImpl"/>

根据以上三步即可发布一个RPC服务