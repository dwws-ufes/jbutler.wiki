Welcome to the tutorial "a Java EE Web Profile application with [JButler](https://github.com/dwws-ufes/jbutler)". In this tutorial, we start from scratch and give step-by-step instructions on how to use many of the features present in  [JButler](https://github.com/dwws-ufes/jbutler).

The running example for this tutorial is [Marvin](https://github.com/dwws-ufes/Marvin), a system which helps academics in various tasks related to their job, such as teaching, research, group administration, etc.



## Tool installation and configuration

The following tools and versions were used in this tutorial (newer versions of these tools might also work the same way):

* Java SE Development Kit 8 ([download](http://www.oracle.com/technetwork/java/javase/downloads/));
* Eclipse IDE for Java EE Developers, codename Neon (version 4.6) ([download](http://www.eclipse.org/downloads/));
* WildFly 10.1, certified Java EE 7 ([download](http://wildfly.org/downloads/));
* MySQL Community Server 5.7 ([download](http://dev.mysql.com/downloads/mysql/));
* MySQL Workbench 6.3 ([download](http://dev.mysql.com/downloads/tools/workbench/));
* MySQL Connector/J JDBC Driver 5.1 ([download](http://dev.mysql.com/downloads/connector/j/)).

Installation instructions vary according to operating system (Linux, MacOS or Windows), therefore we have not included detailed, step-by-step instructions on how to install these tools. In general, for Eclipse and WildFly it's enough to unpack them somewhere in your hard drive. We'll refer to the folder where you unpacked these tools as `$ECLIPSE_HOME` and `$WILDFLY_HOME`, respectively. The JDK and the MySQL server and workbench can be installed using an install wizard downloaded from their website or through your system's package manager (e.g.: `apt-get` in [Ubuntu Linux](http://www.ubuntulinux.com) or any other [Debian](http://www.debian.org)-based distributions). Finally, the Connector/J driver will be used during WildFly's configuration.


### Set-up Eclipse to work with WildFly

To deploy our application in WildFly during development more easily, it's recommended to integrate the IDE Eclipse with the application server WildFly. This is done with some tools provided by JBoss/Red Hat, which can now be installed in a more straightforward way in the latest Eclipse version:

1. Open Eclipse;
2. Open the _Servers_ view (if not visible, use the _Window_ > _Show View_ menu);
3. Click on the _"No servers are available. Click this link to create a new server..."_ link, which is shown when the _Servers_ view is empty. Alternatively, right-click the blank space at the _Servers_ view and select _New_ > _Server_;
4. Open the _Red Hat JBoss Middleware_ folder and select _JBoss AS, Wildfly, & EAP Server Tools_;
5. Click _Next_, wait for the download, accept the license terms, click _Finish_ and restart Eclipse;
6. Repeat steps 2 and 3 to open the _New Server_ dialog again;
7. This time, open the _JBoss Community_ folder and select _WildFly 10.x_. Click _Next_ twice;
8. Fill in the server's directory (`$WILDFLY_HOME`) and click _Finish_.

At the end of the wizard, the WildFly server should be at the _Servers_ view. Right-clicking on it allows you to start, stop, restart the server. Try starting the server and if everything is OK you should see as the last message in the _Console_ view something like shown below. Then open http://localhost:8080/ and you should see WildFly's welcome page.

```
WildFly Full 10.1.0.Final (WildFly Core 2.2.0.Final) started in 9936ms - Started 331 of 577 services (393 services are lazy, passive or on-demand)
```


### Set-up WildFly to connect to MySQL

WildFly comes with an [H2 Database](http://www.h2database.com) driver configured. In this tutorial, however, we use MySQL, so we need to add its driver to WildFly's configuration. Follow these steps to do it (make sure the server is stopped for this):

1. In the folder `$WILDFLY_HOME/modules`, create the following directory structure: `com/mysql/main` (we are using `/` to separate sub-directories; Windows users should replace it with `\`);

2. Unpack the MySQL Connector/J JDBC Driver you downloaded earlier and copy the file `mysql-connector-java-5.1.41-bin.jar` to the newly created folder `$WILDFLY_HOME/modules/com/mysql/main`. If you downloaded a different version of Connector/J, adjust the name accordingly;

3. Still at `$WILDFLY_HOME/modules/com/mysql/main`, create a file named `module.xml` with the following contents (again if you downloaded a different version of Connector/J, adjust the name accordingly):
	
	```xml
	<?xml version="1.0" encoding="UTF-8"?>
	<module xmlns="urn:jboss:module:1.1" name="com.mysql">
		<resources>
			<resource-root path="mysql-connector-java-5.1.41-bin.jar"/>
		</resources>
		<dependencies>
			<module name="javax.api"/>
		</dependencies>
	</module>
	```
	
4. Now open the file `$WILDFLY_HOME/standalone/configuration/standalone.xml` and look for the tag `<subsystem xmlns="urn:jboss:domain:datasources:4.0">`. Inside this tag, locate `<datasources>` and then `<drivers>`. You should find the H2 Database driver configuration there. Next to it, add the configuration for MySQL Connector/J, as following:

	```xml
	<driver name="mysql" module="com.mysql">
		<driver-class>com.mysql.jdbc.Driver</driver-class>
	</driver>
	```

You should now be ready to develop a Java EE project in Eclipse, deploying it in WildFly and configuring it to use MySQL database for persistence. The above steps need to be done just once for all projects which will use these tools. In the next step we start [Marvin](https://github.com/dwws-ufes/Marvin) with some project-specific configurations.



Next: [[create and configure the project in Eclipse|Tutorial: a Java EE Web Profile application with JButler, part 2]]