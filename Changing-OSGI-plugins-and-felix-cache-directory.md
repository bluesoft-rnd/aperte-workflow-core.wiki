Since 2.0 changing osgi default folder and felix-cache can by performed by adding code block to web.xml:

```xml
<servlet>
	<servlet-name>OSGIServlet</servlet-name>
	<servlet-class>pl.net.bluesoft.rnd.processtool.plugins.PluginServlet</servlet-class>
	<!--
The default should be guessed basing on: aperte.workflow.home/liferay.home/catalina.home/ etc. -->
	<init-param>
		<param-name>osgi-plugins-directory</param-name>
		<param-value>${aperte.workflow.home}/osgi-plugins</param-value>
	</init-param>
	<init-param>
		<param-name>felix-cache-directory</param-name>
		<param-value>${aperte.workflow.home}/felix-cache</param-value>
	</init-param>
	<load-on-startup>1</load-on-startup>
</servlet>

```