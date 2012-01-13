Aperte Workflow provies a custom mechanism for integrating Java code into business processes. This functionality, achieved with automatic step bundles, allows to seamlessly integrate code with Aperte Workflow engine or [[Aperte Workflow Modeler]]. 

Because this mechanism must be integrated with the underlying BPM engine functionality, one must provide needed bindings. An example for JBPM4 is provided with 


## Automatic step bundle headers 
Aperte Workflow distinguishes between a normal OSGi bundle and an automatic step bundle by examining the content of standard manifest file, located in /META-INF/MANIFEST.MF. Process bundle must define **ProcessTool-Step-Enhancement** header with the comma separated list of classes implementing the _pl.net.bluesoft.rnd.processtool.steps.ProcessToolProcessStep_ interface. 

```
ProcessTool-Step-Enhancement: org.aperteworkflow.my.MyJavaStep,org.aperteworkflow.my.OtherJavaStep
```

Other possible headers include:

* ProcessTool-Model-Enhancement - comma separated list of domain classes
* ProcessTool-I18N-Property - contains the name of I18N property file used by this bundle


## Automatic step bundle resources


## Example automatic step bundle
Example of fully functional automatic step bundle can be found inside [Aperte Workflow Core](https://github.com/bluesoft-rnd/aperte-workflow-core/) project, in [[Drools Step Plugin]].