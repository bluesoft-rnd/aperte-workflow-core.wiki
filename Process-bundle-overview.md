Aperte Workflow is designed to execute business processes using supplied BPM engine - e.g. [jBPM](http://www.jboss.org/jbpm). Although BPM engines provides some functionality out of the box or by 3rd party extensions, there still remains plenty of room for possible improvements especially if one wants to integrate the complete solution with Liferay or Rich User Interface.


## Process bundle headers
Aperte Workflow distinguishes between a normal OSGI bundle and a process bundle by examining the content of standard manifest file, located in /META-INF/MANIFEST.MF. Process bundle must define **ProcessTool-Process-Deployment** header with the value of the java package name that provides additional process resources, e.g.:

```
ProcessTool-Process-Deployment: pl.net.bluesoft.rnd.pt.ext.liferayprocess
```

Other possible headers include:
<ul>
<li>ProcessTool-Model-Enhancement - comma separated list of domain classes</li>
<li>ProcessTool-Step-Enhancement - comma separated list of process step implementation classes</li>
<li>ProcessTool-I18N-Property - contains the name of I18N property file used by this bundle</li>
</ul>


As the example of [Mule Plugin](https://github.com/bluesoft-rnd/aperte-workflow-core/tree/master/plugins/mule-esb-plugin) shows, it is also possible to support your own headers in your OSGi plugin.


## Process bundle resources
Complete process definition (for jBPM4 Aperte Workflow package) consists of multiple files
<ul>
<li>processdefinition.jpdl.xml - formal definition in jPDL language, mandatory</li>
<li>processtool-config.xml - mapping between jPDL steps and Aperte Workspace user interface configuration, mandatory</li>
<li>queues-config.xml - definition of task queues/groups in the process, mandatory</li>
<li>processdefinition.png - image showing process flow, optional</li>
<li>processdefinition-logo.png - small process logo displayed inside Activities Portlet, optional</li>
</ul>

## Process bundle installation
Copy the process bundle jar into your existing Aperte Workflow installation. Place it into bundle installation directory. If not changed in PluginServlet init parameters it should be either _${aperte.workflow.home}/osgi-plugins_ or _${liferay.home}/osgi-plugins_.


## Example process bundle
Example of fully functional process bundle can be found inside [Aperte Workflow Core](https://github.com/bluesoft-rnd/aperte-workflow-core/) project, in [Liferay PoC Process](https://github.com/bluesoft-rnd/aperte-workflow-core/tree/master/samples/liferay-poc-process) module.