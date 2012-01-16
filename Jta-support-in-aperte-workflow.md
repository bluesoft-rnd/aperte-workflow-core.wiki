Aperte Workflow at this moment supports Java Transaction API in following configurations:

* Apache Tomcat 6 with [http://docs.codehaus.org/display/BTM/Home](Bitronix TM)
* [http://www.jboss.org](JBoss AS 5.1) with default Arjuna TM

The JTA environment is detected automagically by Aperte Workflow, it is also possible to configure JTA behaviour using system properties (-Dproperty.name=property.value args given on JVM startup):  

* **org.aperteworkflow.nojta** - if **true**, do not try to autodetect JTA environment and go with per-thread managed connections (**current_session_context_class** -> **thread**) 
* **org.aperteworkflow.hibernate.transaction.manager_lookup_class** - class name of transaction manager lookup class. If empty, Aperte Workflow will try to guess it from the available classes and system properties. Default values are:

 * `org.hibernate.transaction.BTMTransactionManagerLookup` - when class `bitronix.tm.BitronixTransactionManager` is in the classpath of Aperte Workflow
 * `org.hibernate.transaction.JBossTransactionManagerLookup` - when system property `jboss.home.dir` is not empty
* **org.aperteworkflow.hibernate.transaction.factory_class**

# Tomcat configuration instructions

## Install and configure Bitronix TM
Just follow instructions from [http://docs.codehaus.org/display/BTM/Tomcat2x](http://docs.codehaus.org/display/BTM/Tomcat2x).

### Sample configuration for PostgreSQL datasources

In _conf/context.xml_, you should add XA datasource (above `<WatchedResource>` tag), and Transaction factory, below the `<WatchedResource>` tag. So the result would look like this:

```xml
<Resource name="jdbc/aperte-workflow-dsB" auth="Container" type="javax.sql.DataSource"
              factory="bitronix.tm.resource.ResourceObjectFactory" uniqueName="jdbc/aperte-workflow-ds" />
<!-- Default set of monitored resources -->
<WatchedResource>WEB-INF/web.xml</WatchedResource>

<Transaction factory="bitronix.tm.BitronixUserTransactionObjectFactory" />
```

You also have to configure XA datasource in _conf/resources.properties_:

```
resource.ds1.className=org.postgresql.xa.PGXADataSource
resource.ds1.uniqueName=jdbc/aperte-workflow-ds
resource.ds1.minPoolSize=5
resource.ds1.maxPoolSize=25
resource.ds1.driverProperties.user=aperteworkflow
resource.ds1.driverProperties.password=*************
resource.ds1.driverProperties.databaseName=aperteworkflow
resource.ds1.driverProperties.serverName=localhost
```