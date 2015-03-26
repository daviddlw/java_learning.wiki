```xml
<?xml version="1.0" encoding="UTF-8"?>
<beans xmlns="http://www.springframework.org/schema/beans"
	xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:context="http://www.springframework.org/schema/context"
	xmlns:task="http://www.springframework.org/schema/task" xmlns:mvc="http://www.springframework.org/schema/mvc"
	xsi:schemaLocation="http://www.springframework.org/schema/mvc http://www.springframework.org/schema/mvc/spring-mvc-4.0.xsd
		http://www.springframework.org/schema/task http://www.springframework.org/schema/task/spring-task-4.0.xsd
		http://www.springframework.org/schema/beans http://www.springframework.org/schema/beans/spring-beans.xsd
		http://www.springframework.org/schema/context http://www.springframework.org/schema/context/spring-context-4.0.xsd">
	
	<!-- 处理spring mvc中的静态资源文件 -->
	<mvc:resources location="/resources/" mapping="/resources/**" />
	<mvc:resources location="/images/" mapping="/images/**" />

	<bean name="/hello.do" class="com.hupu.web.IndexController"></bean>
	<bean name="/apiUpload.do" class="com.hupu.web.ApiUploadController"></bean>
	<bean name="/apiDownload.do" class="com.hupu.web.ApiDownloadController"></bean>
	<bean name="/test.do" class="com.hupu.web.TestController"></bean>
	<bean name="/forward.do" class="com.hupu.web.ForwardController"></bean>
	<bean name="/redirect.do" class="com.hupu.web.RedirectController"></bean>
	<bean name="/apiUploadForm.do" class="com.hupu.web.ApiUploadFormController"></bean>
	<bean name="/soaManagement.do" class="com.hupu.web.SoaManagementController"></bean>
	<bean name="/soaUpload.do" class="com.hupu.web.SoaUploadController"></bean>
	<bean name="/soaDownload.do" class="com.hupu.web.SoaDownloadController"></bean>
	<bean name="/soaUpdate.do" class="com.hupu.web.SoaUpdateController"></bean>
	<bean name="/soaUpdateForm.do" class="com.hupu.web.SoaUpdateFormController"></bean>
	<bean name="/soaDeleteService.do" class="com.hupu.web.SoaDeleteServiceController"></bean>
	<bean name="/soaUploadForm.do" class="com.hupu.web.SoaUploadFormController"></bean>
	<bean name="/testAjax.do" class="com.hupu.web.TestAjaxController"></bean>
	<bean name="/testAjaxEvent.do" class="com.hupu.web.TestAjaxEvent"></bean>

	<bean name="viewResolver"
		class="org.springframework.web.servlet.view.InternalResourceViewResolver">
		<property name="viewClass"
			value="org.springframework.web.servlet.view.JstlView"></property>
		<property name="prefix" value="/WEB-INF/page/"></property>
		<property name="suffix" value=".jsp"></property>
	</bean>

</beans>
```