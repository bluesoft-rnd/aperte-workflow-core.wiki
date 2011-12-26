This article presents two basic ways of installing Aperte Workflow. 

== Download provided bundle ==

By downloading this bundle one will get out-of-the-box functionality of Aperte Workflow. That way it's very easy to setup new runtime environment, consisting of:

* Liferay 6.0.6
* Tomcat 6
* HSQL Database
* Aperte Workflow (on top of jBPM4) and a sample process developed with it

==== Step by step instructions ====

# Download latest bundle from [[http://sourceforge.net/projects/aperteworkflow/]].
# Unpack to a new directory.
# Make sure nothing runs on local port 8080.
# Run $INSTALLATION_DIR/aperteworkflow-bundle/tomcat-6.0.29/bin/startup.bat (on Windows) or $INSTALLATION_DIR/aperteworkflow-bundle/tomcat-6.0.29/bin/startup.sh (on Linux/UNIX/*BSD/AIX/etc.).
# Navigate to [[http://localhost:8080]].

== Setup using other application server ==

This approach assumes one have previously installed and configured Liferay Portal 6.0.X with portlet autodeploy functionality. Although the instruction provided below was prepared only for Apache Tomcat 6 chances are, that no additional steps will be required on Your application server of choice.

==== Step by step instructions =====

# [[Updating Vaadin inside Liferay|Update Vaadin version inside your Liferay]] installation.
# Create new directory osgi-plugins in ${liferay.home} directory.
# Make sure that there is a JDBC DataSource defined by the JNDI name **jdbc/aperte-workflow-ds**.
# Download the latest WAR archive from [[http://sourceforge.net/projects/aperteworkflow/]].
# Copy the WAR archive into ''$LIFERAY_HOME/deploy'' directory. The portlet should be installed by Liferay shortly after this.
# Navigate to Liferay page inside browser.
# From the top bar select '''Add > More'''. Now You should see new Aperte Workflow group with four portlets, as in the picture below <img src="http://i44.tinypic.com/4gvh0.png" alt="Aperte Workflow Portlets" />
# Drag or add the '''Aperte Workflow Activities portlet''' to the page.
# You can put any additional Aperte Workflow plugins (widgets, mule plugin, process definitions) into osgi-plugins directory - they should be detected and deployed automatically.