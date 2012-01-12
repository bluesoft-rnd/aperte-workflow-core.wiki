This article serves as basic overview for process diagram that can be constructed with Aperte Workflow Modeler. All currently available BPMN2.0/JPDL4 constructs are described here. For Aperte Workflow specific constructs one may want to read separate articles on [[Aperte Step Editor]] and [[Aperte Queue Editor]].


# Diagram attributes

For the process diagram to become a full fledged process bundle a couple of configuration attributes must be supplied.


|**Attribute name**|**Type**|**Required**|**Default value**|**Description**|
|:-----------------|:-------|:----------:|:----------------|:--------------|
| Name | String | True | | Name of the business process as seen by workflow engine. |
| Aperte process filename | String | True | | Name of the JAR used to deploy the process. |
| Aperte process version number |  String | True | | Version of the JAR used to deploy the process. |
| Manifest: Bundle-Name | String | True | | Name of the bundle used to deploy the process. | 
| Mainfest: Bundle-Description | String | True | | Description of the bundle used to deploy the process. |
| Manifest: ProcessTool-Process-Deployment | String | True | | Valid name of the java package that is going to be linked with process resources. It must be unique for every bundle deployed inside the Aperte Workflow OSGi infrastructure. |


# BPMN2.0/JPDL4 constructs

Aperte Workflow Modeler currently provides only certain set of supported diagram symbols. We are working towards full BPMN2.0 compatibility in next releases. 

* [[Start event]]
* [[End event]]
* [[Decision activity]]
* [[Task activity]]
* [[Transition]]
