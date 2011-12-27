This page sums up necessary steps one must perform to update Vaadin library and widgetset inside existing Liferay Portal installation. 

Vaadin, being a very active project, releases new versions quite often. Most of the time security patches, bug fixes and optimizations are important and useful. However Liferay 6.0.6 ships with outdated version of Vaadin (6.4), so one should expect that some portlets are going to be broken after a major upgrade e.g. default Liferay Mail (Vaadin) portlet.

Currently, Aperte Workflow requires Vaadin '''6.7.3'''. 

For convenience main Liferay Portal webapp directory is referred below as '''$LIFERAY_WEBAPP'''. If one is using default Tomcat bundle than $LIFERAY_WEBAPP is pointing to $LIFERAY_HOME/tomcat-6.0.29/webapps/ROOT.

==== Step by step instruction ====

* Navigate to [https://vaadin.com/releases Vaadin Releases]
* Select desired Vaadin version
* Download '''Vaadin 6 Jar-only for all platforms''' and '''Vaadin 6 Liferay update package''' jars
* Delete '''$LIFERAY_WEBAPP/WEB-INF/lib/vaadin.jar''' inside Liferay Portal webapp
* Move and rename '''Vaadin 6 Jar-only for all platforms''' jar to '''$LIFERAY_WEBAPP/WEB-INF/lib/vaadin.jar'''. This updates the library.
* Extract '''Vaadin 6 Liferay update package''' and copy the content into '''$LIFERAY_WEBAPP/html/VAADIN''' overwriting all occurring file conflicts. This updates the widgetset.
* If one is using custom addons it may be required to rebuild the widgetset localy. This however is not in scope of this tutorial.

==== Verifing Vaadin version ====

Vaadin version may be verified with handy tool, [https://vaadin.com/directory#addon/vaadin-control-panel-for-liferay Vaadin Control Panel for Liferay].



