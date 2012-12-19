In this tutorial, you will learn how to build complex user interfaces for human steps. 

Table of contents:

1. Assumptions
2. Creating dummy process
3. Creating task's layout
4. Adding dynamical behaviour with scripting

# Assumptions

We assume that you have previously [[installed|Quick start guide]] Aperte Workflow with Aperte Modeler and have deployed those bundles:

* base-widgets \*
* scripting 
* groovy-script-processor

*\*Please note that scripting will be supported since version 1.1.*
*Until it's officially released,  in order to use scripting you have to build _base-widgets_ from current development version (available in branch master).*


# Creating dummy process

At first, create in Aperte Modeler a dummy process with only one step, following those steps:

1. Sign in to Aperte Modeler
2. Click _New_ -> _Business Process Diagram (...)_ - an empty design will be opened.
    [[/images/modeler/tutorials/interface/1.png|frame]]
3. Click _Save_ and enter _Human Task Tutorial_ in the _Title_ field. After saving, click on _Attributes_ bar on the right side of editor and set process properties as on the picture:
    [[/images/modeler/tutorials/interface/2.png|frame]]
4. Drag and drop start event, task and end event on white space. Now name and connect them, as on the picture below.
    [[/images/modeler/tutorials/interface/3.png|frame]]
5. Save the design - your dummy process is ready.

# Creating task's layout
Now we will edit step layout with Step Editor.

1. Open it by clicking on the task and later on Aperte Workflow logo, which will apear below.    
    [[/images/modeler/tutorials/interface/4.png|frame]]
2. Click on _Assignment_ tab and set _Assignee_ field to value _#{initiator}_:
    [[/images/modeler/tutorials/interface/2.1.png|frame]]
3. Drag _Process Data Block_ from available widgets list and drop below _Step_ in the _Step Structure_ tree. Click on the new node to edit its attributes.
    [[/images/modeler/tutorials/interface/5.png|frame]]
4. Switch to Permissions tab in the ProcessDataBlock widget.
[[/images/modeler/tutorials/interface/5-1.png|frame]]
5. For all the permissions select the .* role, granting all the users ability to interact with the widget.
[[/images/modeler/tutorials/interface/5-2.png|frame]]
4. In the _Hierarchy editor_, drag and drop elements to widget hierarchy tree to create structure as on the picture below.
    [[/images/modeler/tutorials/interface/6.png|frame]]
5. Edit each properties as shown on pictures below:
    [[/images/modeler/tutorials/interface/7.1.png|frame]]
    [[/images/modeler/tutorials/interface/7.2.png|frame]]
    [[/images/modeler/tutorials/interface/7.3.png|frame]]
    [[/images/modeler/tutorials/interface/7.4.png|frame]]
    [[/images/modeler/tutorials/interface/7.5.png|frame]]

6. Click on _Widget preview_ tab - you should see something like on the picture:
    [[/images/modeler/tutorials/interface/8.png|frame]]

# Adding dynamical behaviour with scripting

Now you have a static form which looks nice, but you may want to add some dynamic behaviour, for example hiding the Return date if user selected _One way_ option.
We can achieve this using scripting supported by Aperte Workflow. In this tutorial we'll use Groovy, but virtually any JSR223 copliant language can be used (currently plugins for Groovy and Drools are available).

1. In order to refer to the widget's elements, we have to name them by setting the _Id_ property. We want also the script to be run on _One way?_ option group selection change, so set property _Run script on change_ to true (checked). Update elements properties as on the pictures:
    [[/images/modeler/tutorials/interface/9.1.png|frame]]
    [[/images/modeler/tutorials/interface/9.2.png|frame]]
    [[/images/modeler/tutorials/interface/9.3.png|frame]]

3. Select _Groovy script processor_ in _Script Engine_ combo box.
4. Script source code to be executed can be provided in two ways: by specifying URL to external resource containing that source, or entering it in _Script source code_ field. Here we will use the second option. Copy code below into that field, and click _Apply_.

    ```groovy
    if("TRUE".equals(tripType.getValue()))
        returnDate.setVisible(false);
    if("FALSE".equals(tripType.getValue()))
        returnDate.setVisible(true);
    ``` 
    [[/images/modeler/tutorials/interface/11.png|frame]]
5. To test it, click _Widget preview_ tab in Step Editor or save it and deploy the process - scripting works in both cases. 

Preview:
    [[/images/modeler/tutorials/interface/12.png|frame]]
Deployed process:
[[/images/modeler/tutorials/interface/13.1.png|frame]][[/images/modeler/tutorials/interface/13.2.png|frame]]