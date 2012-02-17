This article presents two basic ways of installing and starting Aperte Workflow Modeler.


# Download runtime bundle 

Aperte Workflow Modeler is bundled with other Aperte Workflow products inside the runtime bundle archive.
Please refer to main [[quick start guide]] on how to obtain and install this runtime bundle.


# Setup using own application server

This approach assumes one have previously installed and configured Aperte Workflow runtime environment on Liferay Portal. The instruction provided below was prepared for Apache Tomcat 6 application server, with  both Aperte Workflow runtime and Aperte Workflow Modeler web application. Chances are, that no additional steps will be required on your application server of choice.


### Step by step instruction

1. Download the latest Aperte Workflow Modeler WAR archive (apertemodeler.war) from [[http://sourceforge.net/projects/aperteworkflow/files/AW1.0/]].
2. Deploy the WAR archive by copying it into _$CATALINA_HOME/webapps_.
3. Make sure the WAR archive was unpacked and deployed.
3. Edit the configuration in ```WEB-INF/classes/configuration.properties``` to reflect your environment. It may be required to restart the application after your changes are saved. 
    - Make sure that ```host``` parameter value is equivalent to your server address. Provided default may not be valid in your environment.
    - If you want to use existing model repository insert its path into the ```fileSystemRootDirectory``` parameter value. 
    - Make sure that ```fileSystemRootDirectory``` parameter value points to a valid file system directory. If this parameter is left __empty__, the path is going to be resolved as: _${aperte.workflow.home}/modeler-repo_,  _${liferay.home}/modeler-repo_ or just _./modeler-repo_.
    - Make sure that ```jbpmGuiUrl``` parameter value points to the context root of the Aperte Workflow runtime [aperteworkflow web application](http://sourceforge.net/projects/aperteworkflow/files/AW1.0/aperteworkflow.war).
4. Make sure that Aperte Workflow runtime is running and is accessible. 
5. Navigate to Aperte Workflow Modeler page inside browser.
6. When asked to authenticate, log in using your credentials in the Liferay Portal on which Aperte Workflow runtime was installed. The default username is: **test@liferay.com** and test password is **test**.

[[/images/modeler/architecture/authentication.png|frame|align=center|alt=Authentication to the Aperte Workflow Modeler]]