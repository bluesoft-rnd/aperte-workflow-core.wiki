This tutorial shows the basic way of creating fully functional Aperte Workflow development environment with [Eclipse IDE](http://www.eclipse.org). Most important steps were described and covered here. However, it's assumed that one already is familiar with this work environment, because we do not provide screenshots and explanations for every operation.


## Software versions
This tutorial was prepared and tested on:

* Eclipse 3.6 Helios
* Windows 7 x86_64
* Oracle JDK 1.6u30 x86
* Liferay 6.0.6 bundled with Tomcat 6.0.29
* Apache Maven 3.0.3


## Install Eclipse IDE
1. [Download Eclipse IDE](http://www.eclipse.org/downloads/). Although one can choose from many preconfigured bundles we suggest _Eclipse IDE for Java EE Developers_ because it comes with quite a lot of useful features already installed, some of which are essential during development in Aperte Workflow environment. 
2. Install or unpack Eclipse (from now on, we refer to this directory as _$ECLIPSE_HOME_)
3. Make sure Eclipse is running using JDK. You can ensure this by adding _-vm_ option to _$ECLIPSE_HOME/eclipse.ini_ e.g.<br/>```-vm C:/Program Files (x86)/Java/jdk1.6.0_30/bin```

## Install optional Eclipse Plugins 
To speed up the development process by automating some common operations, one may want to consider installing few additional Eclipse IDE plugins.

### Maven integrtion (M2 plugin)
[Plugin home page](http://eclipse.org/m2e/)

Entire Aperte Workflow Core is build with Maven.

### Liferay integration (Liferay IDE plugin) 
[Plugin home page](http://www.liferay.com/community/wiki/-/wiki/Main/Liferay+IDE)

This plugin provides some useful features for developing Liferay specific projects, as well as provides integration with Your local portal installation. If You do not plan to manage Liferay instance from Your IDE it might not be needed.

### jBPM v4.4 designer (GPD plugin) 
[Plugin installation guide](http://docs.jboss.com/jbpm/v4/userguide/html_single/#d0e660)

Provides graphical interface for designing processes with jPDL.

### Git integration (EGit plugin)
[Plugin home page](http://eclipse.org/egit/)

Aperte Workflow Core is hosted with Git and one may want to access it's repository on Github. Otherwise, this plugin is not needed.


## Configure runtime environment with Liferay Portal
1. Download [Liferay Portal](http://www.liferay.com). We suggest using _Liferat Portal Community Edition 6.0.6 bundled with Tomcat_ for development environment. This is also the version we provide with our [[Aperte Workflow bundle|Quick Start guide]].
2. Unpack Liferay Portal (from now on we refer to this directory as _$LIFERAY_HOME_).
3. [[Update Vaadin|Updating Vaadin inside Liferay]] to the version used by Aperte Workflow.


## Start Liferay Portal from Eclipse IDE
Eclipse provides means to run and manage the J2EE application server directly from the IDE. This allows to integrate the runtime environment with configuration wizards, log console and some other handy tools. A more traditional approach, based on console scripts is described [[here|Setting up development environment with Intellij IDEA Community Edition]].   

1. Open _File > New > Other ..._
2. Select _Server_. Press Next.
3. Choose _Liferay, Inc > Liferay v6.0 CE Server (Tomcat 6)_. Press Next.
4. Set _Liferay Tomcat Directory_ to the root tomcat directory inside Liferay. Press Next.
5. The _Liferay Tomcat bundle zip file_ option may be left blank, it's important only for Liferay development and not utilized in Aperte Workflow development process. Press Next.
6. The _Add or Remove resources_ functionality is optional as well. Aperte Workflow utilizes OSGi to ensure modularity and hot deployment of its components. Press Finish.  


