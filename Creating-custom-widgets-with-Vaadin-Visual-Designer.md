Aperte Workflow provides wide range of customizable widgets, and it is advised to build user interfaces using that set. However, sometimes it is not possible to customize any widget to suit your needs. In that case you need to create a widget with custom behaviour.

This tutorial describe creation of such a widget, which displays data of currently signed in Liferay's user. 
In this example we will use Eclipse with [[Vaadin Visual Designer| https://vaadin.com/book/-/page/eclipse.editor.html]].

**Table of contents**

1. Prerequisties
2. Create project in Eclipse
3. Create layout in Visual Designer
4. Add widget's logic
5. Build with maven and deploy
6. Create test process in Aperte Modeler to test widget

#Prerequisties

This tutorial assumes that you have successfuly installed:

* [[Aperte Workflow with Aperte Modeler | Quick start guide]]
* [[Eclipse with Vaadin plugin|http://vaadin.com/eclipse]]

#Create project in Eclipse

1. From the menu bar, select _File -> New -> Other..._. 
2. In the opened window select _Maven -> Maven Project_.
    [[/images/tutorials/custom-widget/6.png|frame]]
3. Select desired project name and location
4. Select archetype _org.aperteworkflow:custom-widget-archetype:1.0.1_
    [[/images/tutorials/custom-widget/7.png|frame]]
    If the archetype's artifact is not on the list, you can add it manually:
    [[/images/tutorials/custom-widget/9.png|frame]]
5. Configure archetype parameters. Additional parameter _widgetName_ is widget's name that will be displayed in modeler.  
    [[/images/tutorials/custom-widget/8.png|frame]]


#Create layout in Visual Designer

1. In the Package Explorer right-click on _SampleWidgetComponent_ and select _Open with -> Vaadin editor_ 
2. Create layout as on the picture:
    
    [[/images/tutorials/custom-widget/1.png|frame]]

_Tip: if a desired component is not available from Components palette, i.e. FormLayout, you can set it's type directly in the code_
 
In order to provide access to _SampleWidgetComponent_ class fields, you have to whether generate getters for them or make them protected. In the second option, please not that after any change, Visual Designer  will make them private back.

#Add widget's logic
	
1. Open _SampleWidget_ class in standard Java Editor
2. Implement _setContext_ and _render_ methods as on code listing below:

```java
package org.aperteworkflow.custom.mywidget;

import java.text.SimpleDateFormat;
import java.util.Set;

import pl.net.bluesoft.rnd.processtool.ProcessToolContext;
import pl.net.bluesoft.rnd.processtool.bpm.ProcessToolBpmSession;
import pl.net.bluesoft.rnd.processtool.model.UserData;
import pl.net.bluesoft.rnd.processtool.model.config.ProcessStateConfiguration;
import pl.net.bluesoft.rnd.processtool.model.config.ProcessStateWidget;
import pl.net.bluesoft.rnd.processtool.ui.widgets.ProcessToolWidget;
import pl.net.bluesoft.rnd.processtool.ui.widgets.annotations.AliasName;
import pl.net.bluesoft.rnd.processtool.ui.widgets.annotations.ChildrenAllowed;
import pl.net.bluesoft.rnd.processtool.ui.widgets.impl.BaseProcessToolVaadinWidget;
import pl.net.bluesoft.rnd.util.i18n.I18NSource;

import com.liferay.portal.kernel.exception.PortalException;
import com.liferay.portal.kernel.exception.SystemException;
import com.liferay.portal.model.Role;
import com.liferay.portal.model.User;
import com.liferay.portal.service.UserServiceUtil;
import com.vaadin.Application;
import com.vaadin.data.Container;
import com.vaadin.data.util.BeanItemContainer;
import com.vaadin.ui.Component;

@AliasName(name = "Sample Widget")
@ChildrenAllowed(value = false)
public class SampleWidget extends BaseProcessToolVaadinWidget {

	private static final SimpleDateFormat DF = new SimpleDateFormat("dd-MM-yyyy hh:mm");
	private User liferayUser;

	@Override
	public void setContext(ProcessStateConfiguration state,
			ProcessStateWidget configuration, I18NSource i18nSource,
			ProcessToolBpmSession bpmSession, Application application,
			Set<String> permissions, boolean isOwner) {

//		get user from context
		UserData user = bpmSession.getUser(ProcessToolContext.Util
				.getThreadProcessToolContext());
		try {
			
//		load associated liferay user 
			liferayUser = UserServiceUtil.getUserByEmailAddress(
					user.getCompanyId(), user.getEmail());

		} catch (SystemException e) {
			e.printStackTrace();
		} catch (PortalException e) {
			e.printStackTrace();
		}
		super.setContext(state, configuration, i18nSource, bpmSession,
				application, permissions, isOwner);
	}

	@Override
	public Component render() {
		return new SampleWidgetComponent() {

			
			
			@Override
			protected void loadData() {
//				fill labels with user data
				label_1.setValue(liferayUser.getFullName());
				label_2.setValue(liferayUser.getEmailAddress());
				label_3.setValue(liferayUser.getScreenName());
				label_4.setValue(liferayUser.getGreeting());
				label_5.setValue(DF.format(liferayUser.getLastLoginDate()));
//				fill table with user roles
				try {
					Container container = new BeanItemContainer<Role>(Role.class, liferayUser.getRoles());
					table_1.setContainerDataSource(container);
					Object[] visibleColumns = {"descriptiveName"};
					table_1.setVisibleColumns(visibleColumns );
					String[] columnHeaders = {"Role name"};
					table_1.setColumnHeaders(columnHeaders );
				} catch (IllegalArgumentException e) {
					e.printStackTrace();
				} catch (SystemException e) {
					e.printStackTrace();
				}
			}
		};
	}


	@Override
	public void addChild(ProcessToolWidget child) {
		throw new UnsupportedOperationException();

	}

}

```

#Build with maven and deploy

1. Open console and change directory to the project's root
2. Type:
    
    ```
    mvn clean package
    ```
3. Copy bundle jar file into running Aperte Workflow instance's _osgi-plugins_ directory

#Create test process in Aperte Modeler to test widget

1. Enter Aperte Modeler
2. Create new design as on the picture:
    [[/images/tutorials/custom-widget/2.png|frame]]
3. Edit step: drag and drop _Sample Widget_ from available widgets list
    [[/images/tutorials/custom-widget/3.png|frame]]
4. Set it's permissions:
    [[/images/tutorials/custom-widget/4.png|frame]]
5. Deploy process
6. Sign in to liferay and test - you should see something like this:
    [[/images/tutorials/custom-widget/5.png|frame]]