Log Step plugin provides a logging capability that can be employed during process instance execution as simple tracking or debug mechanism. As rest of the Aperte Workflow runtime the plugin uses [Java Util Logging](http://docs.oracle.com/javase/6/docs/api/java/util/logging/package-summary.html) library.


## Plugin capabilities

* Logging custom messages that can contain current value of process attributes


## Provided components

* [[LogStep]]


## Plugin downloads

The plugin source code can be obtained from its Aperte Workflow [github repository](https://github.com/bluesoft-rnd/aperte-workflow-core/tree/master/plugins/log-step).

Compiled version can be downloaded with Aperte Workflow Bundle from [sourceforge repository](http://sourceforge.net/projects/aperteworkflow/).


## Plugin installation

Copy the plugin jar into your existing Aperte Workflow installation. Place it into bundle installation directory. If not changed in PluginServlet init parameters it should be either ```${aperte.workflow.home}/osgi-plugins``` or ```${liferay.home}/osgi-plugins```.