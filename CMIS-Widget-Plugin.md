CMIS Widget plugin provides convenient way to store files correlated with Aperte Workflow process instance. The plugin through the use of [Apache Chemistry library](http://chemistry.apache.org/) can support any CMIS  content repository, e.g. [Alfresco](http://www.alfresco.com) or [Nuxeo](http://www.nuxeo.com).

## Plugin capabilities

* Storing and updating documents inside CMIS reospitory.
* Integration with CMIS supporting repository over RESTful AtomPub service.


## Provided widgets

* [[CMIS Document List Widget]]


## Plugin downloads

The plugin source code can be obtained from its Aperte Workflow [github repository](https://github.com/bluesoft-rnd/aperte-workflow-core/tree/master/plugins/report-step/).

Compiled version can be downloaded with Aperte Workflow Bundle from [sourceforge repository](http://sourceforge.net/projects/aperteworkflow/files/).


## Plugin installation

Copy the plugin jar into your existing Aperte Workflow installation. Place it into bundle installation directory. If not changed in PluginServlet init parameters it should be either ```${aperte.workflow.home}/osgi-plugins``` or ```${liferay.home}/osgi-plugins```.


