This article presents the basic ways of building and installing Aperte Workflow Modeler.


## Modeler downloads

Modeler source code can be obtained from its Aperte Workflow [github repository](https://github.com/bluesoft-rnd/aperte-workflow-core/tree/master/modeler/). 


## Modeler installation

Unlike most of other Aperte Workflow components, that are OSGi enabled bundles, modeler is a standalone Java web application distributed as a separate .WAR archive. Please refer to Your application server of choice instruction on how to deploy the WAR archive.

Modeler can be installed and run inside servlet container other than one used to run Aperte Workflow.

## Supported configurations

### Servlet Containers/Application Servers

The list below consists servlet containers/application servers that Aperte Workflow Modeler is regularly tested against.

|**Container**|**Status**|**Notes**|
|:------------|:---------|:--------|
| Tomcat 6 | OK |  |
| Tomcat 7 | needs tests, should work | | 
| JBoss 5,6 | needs tests, should work | | 


### Web browsers

Aperte Workflow Modeler is accessible from every web browser supported by Signavio Core Components library. 

|**Web browser**|**Status**|**Notes**|
|:--------------|:---------|:--------|
| Firefox 3+ | OK | |
| Chrome 12+ | OK | |
| Opera 9+ | OK | |
| any browser based on AppleWebKit | OK | |


## Known limitations

Although modeler module size is relatively small, during build phase (Maven's compile goal) it will try to download additional resources from Aperte Workflow [github downloads repository](https://github.com/bluesoft-rnd/aperte-workflow-core/downloads). That's why one can't run the build in offline mode, at least not for the first time before the resources are obtained and verified.

The module is build with Maven. However, because it depends heavily on Signavio Core Components library which is distributed only with Ant build scripts, maven-antrun-plugin was used to provide needed integration. This introduces certain limitations and sometimes may lead to strange behaviour, that we are still working on.