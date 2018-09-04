Welcome to the tutorial "a Java EE Web Profile application with [JButler](https://github.com/dwws-ufes/jbutler)". In this tutorial, we start from scratch and give step-by-step instructions on how to use many of the features present in  [JButler](https://github.com/dwws-ufes/jbutler).

The running example for this tutorial is [Oldenburg](https://github.com/dwws-ufes/Oldenburg), a system which helps professors teaching Research Methodology courses to simulate a workshop in which the students will submit papers and perform peer review. The application is named after [Henry Oldenburg](https://en.wikipedia.org/wiki/Henry_Oldenburg) which, according to Wikipedia, is the creator of scientific peer review. If you're using this tutorial to bootstrap your own Web application, you should replace all references to _Oldenburg_ with your application's name throughout the tutorial.



## Tool installation and configuration

The following tools and versions were used in this tutorial (newer versions of these tools might also work the same way):

* Java SE Development Kit 9 ([download](http://www.oracle.com/technetwork/java/javase/downloads/));
* Eclipse IDE for Java EE Developers, codename Photon (version 4.8) ([download](http://www.eclipse.org/downloads/));
* WildFly 13 ([download](http://wildfly.org/downloads/));
* MySQL Community Server 8.0 ([download](http://dev.mysql.com/downloads/mysql/));
* MySQL Workbench 8.0 ([download](http://dev.mysql.com/downloads/tools/workbench/));
* MySQL Connector/J JDBC Driver 8.0 ([download](http://dev.mysql.com/downloads/connector/j/)).

Installation instructions vary according to operating system (Linux, MacOS or Windows), therefore we have not included detailed, step-by-step instructions on how to install these tools. In general, for Eclipse and WildFly it's enough to unpack them somewhere in your hard drive. We'll refer to the folder where you unpacked these tools as `$ECLIPSE_HOME` and `$WILDFLY_HOME`, respectively. The JDK and the MySQL server and workbench can be installed using an install wizard downloaded from their website or through your system's package manager (e.g.: `apt-get` in [Ubuntu Linux](http://www.ubuntulinux.com) or any other [Debian](http://www.debian.org)-based distributions). Finally, the Connector/J driver will be used during WildFly's configuration.


### Set-up Eclipse to work with WildFly

To deploy our application in WildFly during development more easily, it's recommended to integrate the IDE Eclipse with the application server WildFly. This is done with some tools provided by JBoss/Red Hat, which can now be installed in a more straightforward way in the latest Eclipse version:

1. Open Eclipse;
2. Open the _Servers_ view (if not visible, use the _Window_ > _Show View_ menu);
3. Click on the _"No servers are available. Click this link to create a new server..."_ link, which is shown when the _Servers_ view is empty. Alternatively, right-click the blank space at the _Servers_ view and select _New_ > _Server_;
4. Open the _Red Hat JBoss Middleware_ folder and select _JBoss AS, Wildfly, & EAP Server Tools_;
5. Click _Next_, wait for the download, accept the license terms, click _Finish_ and restart Eclipse;
6. Repeat steps 2 and 3 to open the _New Server_ dialog again;
7. This time, open the _JBoss Community_ folder and select _WildFly 13_. Click _Next_ twice;
8. Fill in the server's directory (`$WILDFLY_HOME`) and click _Finish_.

At the end of the wizard, the WildFly server should be at the _Servers_ view. Right-clicking on it allows you to start, stop, restart the server. Try starting the server and if everything is OK you should see as the last message in the _Console_ view something like shown below. Then open http://localhost:8080/ and you should see WildFly's welcome page.

```
WildFly Full 13.0.0.Final (WildFly Core 5.0.0.Final) started in 4715ms - Started 309 of 530 services (311 services are lazy, passive or on-demand)
```


### Set-up WildFly to connect to MySQL

WildFly comes with an [H2 Database](http://www.h2database.com) driver configured. In this tutorial, however, we use MySQL, so we need to add its driver to WildFly's configuration. Follow these steps to do it (make sure the server is stopped for this):

1. In the folder `$WILDFLY_HOME/modules`, create the following directory structure: `com/mysql/main` (we are using `/` to separate sub-directories; Windows users should replace it with `\`);

2. Unpack the MySQL Connector/J JDBC Driver you downloaded earlier and copy the file `mysql-connector-java-8.0.12.jar` to the newly created folder `$WILDFLY_HOME/modules/com/mysql/main`. If you downloaded a different version of Connector/J, adjust the name accordingly;

3. Still at `$WILDFLY_HOME/modules/com/mysql/main`, create a file named `module.xml` with the following contents (again if you downloaded a different version of Connector/J, adjust the name accordingly):
	
	```xml
	<?xml version="1.0" encoding="UTF-8"?>
	<module xmlns="urn:jboss:module:1.1" name="com.mysql">
		<resources>
			<resource-root path="mysql-connector-java-8.0.12.jar"/>
		</resources>
		<dependencies>
			<module name="javax.api"/>
		</dependencies>
	</module>
	```
	
4. Now open the file `$WILDFLY_HOME/standalone/configuration/standalone.xml` and look for the tag `<subsystem xmlns="urn:jboss:domain:datasources:5.0">`. Inside this tag, locate `<datasources>` and then `<drivers>`. You should find the H2 Database driver configuration there. Next to it, add the configuration for MySQL Connector/J, as following:

	```xml
	<driver name="mysql" module="com.mysql">
    	<driver-class>com.mysql.cj.jdbc.Driver</driver-class>
	</driver>
	```

You should now be ready to develop a Java EE project in Eclipse, deploying it in WildFly and configuring it to use MySQL database for persistence. The above steps need to be done just once for all projects which will use these tools.


## Database creation and set-up

We will use JPA (Java Persistence API), one of the Java EE standards, persisting our objects in a relational database stored in the MySQL server. We will, therefore:

1. Create a database schema named `oldenburg`;
2. Create a database user named `dwws` with password `dwws`;
3. Give user `dwws` full permission for the schema `oldenburg`.

(For all example applications that I develop during the _Web Development and the Semantic Web_ course I teach --- whose acronym, in Portuguese, is [DWWS](https://github.com/dwws-ufes/) --- I use the same database user `dwws`. You can use whatever username and password suits you best, as long as you configure the datasource later with the same credentials.)

To do that, use MySQL Workbench. Once you open it, connect to the server using the _root_ user (the administrator) and you should see a screen similar to the figure below (it's from an older version, so you might need to adapt a bit). If you see an error message at the bottom of the screen indicating that a connection to the server could not be established, click on _Server > Startup/Shutdown_ and click the button to start the server.

![MySQL Workbench after connecting to the server as the root user.](https://raw.github.com/wiki/dwws-ufes/jbutler/images/tutorial-mysql-workbench-01.png)

To create the database, click the _Create a new schema_ button in the toolbar, indicated by the red arrow in the above figure. Fill in `oldenburg` as _Schema Name_ and select _utf8 - default collation_ as _Default Collation_. Finally, click _Apply_ and then _Apply_ again to create the database schema.

Next, click on _Users and Privileges_ at the left-hand side of the Workbench's window and the _Administration - Users and Privileges_ tab should open (see figure below). Click on the _Add Account_ button and fill in the `dwws` user information like shown in the figure below (the password, which is hidden in the figure, should be `dwws` as well):

![Creating the marvin user in MySQL Workbench.](https://raw.github.com/wiki/dwws-ufes/jbutler/images/tutorial-mysql-workbench-02.png)

Click _Apply_ and then switch to the _Schema Privileges_ section of the user details (see figure below). Click the _Add Entry_ button, choose the _Selected schema_ radio button and select _oldenburg_ at the list of schemas. Click OK to go back to the _Schema Privileges_ screen, click the _Select "ALL"_ button to give the `dwws` user all the necessary permissions over the `oldenburg` schema and, finally, click _Apply_. The schema privileges configuration should end up like shown in the figure below:

![Setting up schema privileges for the marvin user and the marvin schema.](https://raw.github.com/wiki/dwws-ufes/jbutler/images/tutorial-mysql-workbench-03.png)

You can now close MySQL Workbench.


## Datasource configuration in WildFly

While we could configure JPA to connect to the database we have just created in a configuration file in our project, creating a datasource for it in WildFly allows us to use JTA (Java Transaction API), another standard from Java EE, which provides us with automatic transaction management.

To create a JTA datasource for _Oldenburg_ in WildFly, open the file `$WILDFLY_HOME/standalone/configuration/standalone.xml` and look for the tag `<subsystem xmlns="urn:jboss:domain:datasources:5.0">`. Inside this tag, there is a `<datasources>` tag which holds the configuration for the `java:jboss/datasources/ExampleDS` datasource that WildFly comes with. Next to it, add a datasource for the `oldenburg` database in MySQL:

```xml
<datasource jta="true" jndi-name="java:jboss/datasources/Oldenburg" pool-name="OldenburgPool" enabled="true" use-java-context="true">
    <connection-url>jdbc:mysql://localhost:3306/oldenburg</connection-url>
    <driver>mysql</driver>
    <security>
        <user-name>dwws</user-name>
        <password>dwws</password>
    </security>
</datasource>
```

> If you have SSL problems connecting to the MySQL database with Connector/J, try to append `?useSSL=false` to the connection URL. (Thanks [Claudenir](https://github.com/claudenirmf) for the tip!).

It's a good idea, at this point, to test if the MySQL driver and the data source were properly configured in WildFly. To do this, start the server from within Eclipse's _Servers_ view and verify that the console outputs no errors or exceptions. Instead, you should see messages similar to these (`...` indicates other messages in between):

```
INFO  [org.jboss.modules] (main) JBoss Modules version 1.8.5.Final
...
INFO  [org.jboss.as.connector.deployers.jdbc] (MSC service thread 1-3) WFLYJCA0018: Started Driver service with driver-name = mysql
...
INFO  [org.jboss.as.connector.subsystems.datasources] (MSC service thread 1-6) WFLYJCA0001: Bound data source [java:jboss/datasources/Oldenburg]
...
INFO  [org.jboss.as] (Controller Boot Thread) WFLYSRV0025: WildFly Full 13.0.0.Final (WildFly Core 5.0.0.Final) started in 5106ms - Started 309 of 530 services (311 services are lazy, passive or on-demand)
```

[Next: create a new Web project](Tutorial01)