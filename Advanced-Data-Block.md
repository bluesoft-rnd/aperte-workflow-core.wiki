This widget allows to create form for user input in human steps. Each field of this form is bound to a new or existing attribute of process instance. This widget is part of [[Base Widgets plugin]].

Configuration specific to this widget has been divided into three tabs:
 
 * Hierarchy editor
 * Source
 * Widget preview

##Hierarchy editor 

This tab allows to create desired form layout tree by dragging and dropping components from the available list:

 * Positioning elements:
  * Align element
  * Form Layout
  * Grid Layout
  * Horizontal Layout
  * Vertical Layout
 * Main elements
  * Check box
  * Date
  * Text Input
  * Label
  * Link
  * Text Area
  * Upload
 * Special
  * Select
  * Item     

Positioning elements aren't directly displayed, but determine position of other, nested elements. Main elements are bound to process instance attributes and are rendered as html controls. Select element can contain a set of item elements.

[[/images/modeler/widgets/process data widget hierarchy.png|alt=Advanced data block - Hierarchy editor|frame|align=center]]

Each component has its own configuration, displayed next to widget's hierarchy tree. Properties common for most of the components are:

 * Binding properties
  * Bind to process attribute path 
  * Class of process attribute
 * Display properties
  * Caption
  * Width
  * Height
  * Style name
  * Full size
  * Undefined size
  * Style name 
 * Dictionary properties (only Select element)
  * Dictionary name
  * Element provider

Below element's configuration there is *Commit* button, saving it to xml.

##Source

This tab contains editable xml corresponding to layout hierarchy and allows to create hierarchy also in that way. 

[[/images/modeler/widgets/process data widget source.png|alt=Advanced data block - Source|frame|align=center]]

##Widget preview

This tab presents widget's current state, as it would look like in user's task view.

[[/images/modeler/widgets/process data widget preview.png|alt=Advanced data block - Widget preview|frame|align=center]]
