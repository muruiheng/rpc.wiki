2.1 引入服务端的接口
引入服务端提供的jar文件，该文件中需要包含服务端所实现的接口

2.2 开发代码
客户端通过rpc-client中的RpcProxy类创建一个rpc的代理类，用于实现rpc服务调用功能，这样就能像调用本地代码一样调用远程的rpc服务

package rpc.demo.client;

import org.junit.Test;
import org.junit.runner.RunWith;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.test.context.ContextConfiguration;
import org.springframework.test.context.junit4.SpringJUnit4ClassRunner;

import rpc.client.proxy.RpcProxy;
import rpc.junit.HttpServiceDemo;

public class HttpClientDemo {

	@Autowired
	private RpcProxy proxy;

	
	
	/**
	 * @param proxy the proxy to set
	 */
	public void setProxy(RpcProxy proxy) {
		this.proxy = proxy;
	}



	@Test
	public void testHttp() {
		HttpServiceDemo httpDemo = this.proxy.create(HttpServiceDemo.class);
		String result = httpDemo.helloword("HTTP");
		System.out.println(result);
	}
	
}
2.3 配置Spring的xml
        <!--服务发现组件-->
        <bean id="serviceDiscovery" class="rpc.client.discover.ZKServiceDiscovery">
		<constructor-arg name="registryAddress" value="${com.techstar.zkservers}"/>
	</bean>
        <!--rpc服务代理-->
	<bean id="proxy" class="rpc.client.proxy.RpcProxy">
		<constructor-arg name="serviceDiscovery" ref="serviceDiscovery"/>
	</bean>

以上三步及可完成rpc服务调用