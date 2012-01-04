DeadlineEngine provides the core of the [[Process Deadlines plugin]] evaluation functionality. By utilizing [Quartz Scheduler](http://quartz-scheduler.org) it provides scalable solution that can process considerable amounts of jobs.


## Configuration

### Database configuration

This configuration is based on following database tables. Because the DeadlineEngine uses Hibernate as DB abstraction layer the types of the fields were listed as Java types.

#### pt_ext_pi_deadline_template

|**Column name**|**Type**|**Required**|**Default value**|**Description**|
|:--------------|:-------|:-----------|:----------------|:--------------|
| id | Long | True | | Primary key |
| sender | String | True | | Sender address, as expected by Java Mail [InternetAddress](http://javamail.kenai.com/nonav/javadocs/javax/mail/internet/InternetAddress.html#InternetAddress%28java.lang.String%29) |
| subjectTemplate | String | True | | Content of the template that will be rendered as message subject, as expected by Freemarker [TemplateLoader](http://freemarker.sourceforge.net/docs/api/freemarker/cache/TemplateLoader.html#findTemplateSource%28java.lang.String%29) |
| templateBody | String | True | | Content of the template, as expected by Freemarker [TemplateLoader](http://freemarker.sourceforge.net/docs/api/freemarker/cache/TemplateLoader.html#findTemplateSource%28java.lang.String%29) |
| templateName | String | True | |  Name of the template |


### Properties configuration

#### mail.properties

This properties are used to construct [Java Mail](http://www.oracle.com/technetwork/java/javamail/index.html) session with password authentication. User name is stored inside _mail.smtp.user_ and password is stored inside the _mail.smtp.password_ property. For further informations refer to Appendix A of Java Mail Specification.

#### quartz.properties

This properties are used to construct Quartz SchedulerFactory. For further information refer to [StdSchedulerFactory](http://quartz-scheduler.org/api/2.0.0/org/quartz/impl/StdSchedulerFactory.html) documentation.


## Examples

