This article presents two basic ways of installing Aperte Workflow. 

## Download provided bundle 

By downloading this bundle one will get out-of-the-box functionality of Aperte Workflow. That way it's very easy to setup new runtime environment, consisting of:

* Liferay 6.0.6
* Tomcat 6
* HSQL Database
* Aperte Workflow (on top of jBPM4) and a sample process developed with it

### Step by step instructions

1. Download latest bundle from [[http://sourceforge.net/projects/aperteworkflow/]].
2. Unpack to a new directory.
3. Make sure nothing runs on local port 8080.
4. Run _$INSTALLATION_DIR/aperteworkflow-bundle/tomcat-6.0.29/bin/startup.bat_ (on Windows) or _$INSTALLATION_DIR/aperteworkflow-bundle/tomcat-6.0.29/bin/startup.sh_ (on Linux/UNIX/*BSD/AIX/etc.).
5. Navigate to [[http://localhost:8080]].

## Setup using other application server

This approach assumes one have previously installed and configured Liferay Portal 6.0.X with portlet autodeploy functionality. Although the instruction provided below was prepared only for Apache Tomcat 6 chances are, that no additional steps will be required on Your application server of choice.

### Step by step instructions

1. [[Update Vaadin version inside your Liferay | Updating Vaadin inside Liferay ]] installation.
2. Create new directory osgi-plugins in _${liferay.home}_ directory.
3. Make sure that there is a JDBC DataSource defined by the JNDI name _jdbc/aperte-workflow-ds_.
4. Download the latest WAR archive from [[http://sourceforge.net/projects/aperteworkflow/]].
5. Copy the WAR archive into _$LIFERAY_HOME/deploy_ directory. The portlet should be installed by Liferay shortly after this.
6. Navigate to Liferay page inside browser.
7. From the top bar select _Add > More_. Now You should see new Aperte Workflow group with four portlets, as in the picture below <img src="http://i44.tinypic.com/4gvh0.png" alt="Aperte Workflow Portlets" />
8. Drag or add the _Aperte Workflow Activities portlet_ to the page.
9. You can put any additional Aperte Workflow plugins (widgets, mule plugin, process definitions) into _osgi-plugins_ directory - they should be detected and deployed automatically.