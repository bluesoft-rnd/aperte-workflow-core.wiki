BPM Notifications plugin introduces email notifications, that can be sent to Aperte Workflow users when process state is changed. Entire implementation is based on BPM engine events and external configuration. That way no additional modifications are necessary inside process definitions, cutting down the cost of possible failures and integration tests when change in notification behaviour is required. 


## Plugin capabilities

* Sending email notifications to any email addresses.
* Matching process names with regular expression.
* Matching process states with regular expression.
* Independence from any specific mail vendor or protocol, by using the [Java Mail](http://www.oracle.com/technetwork/java/javamail/index.html).
* Advanced text formatting and transformations, by utilizing the [Freemarker](http://freemarker.sourceforge.net) template engine.


## Plugin downloads

The plugin source code can be obtained from its Aperte Workflow [github repository](https://github.com/bluesoft-rnd/aperte-workflow-core/tree/master/plugins/bpm-notifications/).

Compiled version can be downloaded with Aperte Workflow Bundle from [sourceforge repository](http://sourceforge.net/projects/aperteworkflow/).


## Plugin installation

Copy the plugin jar into your existing Aperte Workflow installation. Place it into bundle installation directory. If not changed in PluginServlet init parameters it should be either _${aperte.workflow.home}/osgi-plugins_ or _${liferay.home}/osgi-plugins_.


## Plugin configuration

### Database configuration

Plugin runtime configuration is based on following database tables. Because the plugin uses Hibernate as DB abstraction layer the types of the fields were listed as Java types.

#### pt_ext_bpm_notify_config

|**Column name**|**Type**|**Required**|**Default value**|**Role**|
|:--------------|:-------|:-----------|:----------------|:-------|
| id | Long | True | | Primary key |
| active | Boolean | False | False | Should this configuration be evaluated by plugin |
| notifyEmailAddresses | String | False | | Comma separated list of e-mail addresses to notify |
| notifyTaskAssignee | Boolean | True |  | Should the task owner be notified |
| processTypeRegex | String | False | | Regular expression (java syntax) that must be matched by process definition name for the configuration to be effective. |
| sendHtml | Boolean | True | | Should the e-mail content be send as HTML | 
| skipNotification | Boolean | True | | Should the notification for task owner be skipped when the state change was triggered by the task owner |
| stateRegex | String | False | | Regular expression (java syntax) that must be matched by process state name for the configuration to be effective |
| templateName | String | True | | The name of the BPM Notification e-mail template to be used |


#### pt_ext_bpm_notify_template

|**Column name**|**Type**|**Required**|**Default value**|**Role**|
|:--------------|:-------|:-----------|:----------------|:-------|
| id | Long | True | | Primary key |
| sender | String | True | | Sender address, as expected by Java Mail [InternetAddress](http://javamail.kenai.com/nonav/javadocs/javax/mail/internet/InternetAddress.html#InternetAddress%28java.lang.String%29) |
| subjectTemplate | String | True | | Name of the template that will be used to render subject. Assuming that notification content template name is _myname_, the corresponding subject template should have it's name matching _myname__subject_. |
| templateBody | String | True | | Content of the template, as expected by Freemarker [TemplateLoader](http://freemarker.sourceforge.net/docs/api/freemarker/cache/TemplateLoader.html#findTemplateSource%28java.lang.String%29)|
| templateName | String | True | |  Name of the template |

### Properties configuration 

#### mail.properties


## Sample configuration

```sql
INSERT INTO PT_EXT_BPM_NOTIFY_CONFIG(ID, ACTIVE, NOTIFYEMAILADDRESSES, NOTIFYTASKASSIGNEE, PROCESSTYPEREGEX, SENDHTML, SKIPNOTIFICATION, STATEREGEX, TEMPLATENAME)
VALUES (9999971, TRUE, 'someone1@aperteworkflow.org,someone2@aperteworkflow.org', TRUE, 'liferaysymposium', TRUE, FALSE, '.*', 'my-bpm-notification');

INSERT INTO PT_EXT_BPM_NOTIFY_TEMPLATE(ID, SENDER, SUBJECTTEMPLATE, TEMPLATENAME, TEMPLATEBODY)
VALUES (9999972, 'test@aperteworkflow.org', 'my-bpm-notification__subject', 'my-bpm-notification', 'This notification is send because of process with externalKey <b>${process.externalKey}</b> experienced a state change triggered by user <b>${user.login}</b>.<br/><br/>This is also a valid Freemarker template, one can use most of the language features.<br/><br/><#assign x=3><#list 1..x as i>${i}</#list>');

INSERT INTO PT_EXT_BPM_NOTIFY_TEMPLATE(ID, SENDER, SUBJECTTEMPLATE, TEMPLATENAME, TEMPLATEBODY)
VALUES (9999973, 'test@aperteworkflow.org', NULL, 'my-bpm-notification__subject', 'New notification for ${process.externalKey} process');
```

## Sample template 

