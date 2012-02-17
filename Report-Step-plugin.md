Report Step plugin integrates [Jasper Reports](http://jasperforge.org/projects/jasperreports), one of the most popular Open Source reporting solutions into Aperte Workflow infrastructure. This allows to reuse Jasper libraries to generate pixel-perfect documents that can be exported into multitude of formats, including HTML, PDF, OpenOffice and MS Office. After producing the report, Report Step plugin provides a way to store it into CMIS supporting content repository, e.g. [Alfresco](http://www.alfresco.com) or [Nuxeo](http://www.nuxeo.com).


## Plugin capabilites

* Ability to create graphical reports, that can be exported in variety of formats.
* Integration with Jasper Reports template engine.
* Integration with CMIS supporting repository over RESTful AtomPub service.


## Provided components

* [[GenerateDocumentStep]]


## Plugin downloads

The plugin source code can be obtained from its Aperte Workflow [github repository](https://github.com/bluesoft-rnd/aperte-workflow-core/tree/master/plugins/cmis-widget/).

Compiled version can be downloaded with Aperte Workflow Bundle from [sourceforge repository](http://sourceforge.net/projects/aperteworkflow/files/).


## Plugin installation

Copy the plugin jar into your existing Aperte Workflow installation. Place it into bundle installation directory. If not changed in PluginServlet init parameters it should be either ```${aperte.workflow.home}/osgi-plugins``` or ```${liferay.home}/osgi-plugins```.
