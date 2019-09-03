## JButler Tutorial, Part 01: create a new Web project

We are finally ready to move to Eclipse and start developing our application:

1. Open Eclipse's Java EE perspective;
2. Click on the _File > New > Maven Project_ menu and click _Next_;
3. Select the _maven-archetype-webapp_ archetype (from _org.apache.maven.archetypes_) and click _Next_;
4. Finally, fill in the information below and click _Finish_:
    * Group Id: `br.ufes.informatica`
    * Artifact Id: `oldenburg`
    * Version: `1.0`

Once the project is created, it presents some errors because it's not yet linked with the application server (WildFly), which is responsible for providing the Java EE API required for a Web application to function properly. To do that:

1. In the _Project Explorer_, right-click the _oldenburg_ project and select _Properties_;
2. In the _Server_ page, select the _WildFly 17 at localhost_ server;
3. In the _Targeted Runtimes_ page, check the _WildFly 17.0 Runtime_;
4. Click _Apply and Close_.

The project should have no errors at this point. However, we need to make some adjustments in a few configuration files in order to use the latest versions of Java EE technology:

1. Open `pom.xml` and replace the following inside the `<properties></properties>` tag (this sets the Java version to 11):

    ```xml
    <maven.compiler.source>11</maven.compiler.source>
    <maven.compiler.target>11</maven.compiler.target>
    ```

2. Save `pom.xml`, right-click the _oldenburg_ project, select _Maven > Update Project..._, then click _OK_;

3. Open `Deployed Resources/webapp/WEB-INF/web.xml` and replace its contents to the following (this updates the Web application configuration to version 4.0):

    ```xml
    <?xml version="1.0" encoding="UTF-8"?>
    <web-app xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
        xmlns="http://xmlns.jcp.org/xml/ns/javaee"
        xsi:schemaLocation="http://xmlns.jcp.org/xml/ns/javaee http://xmlns.jcp.org/xml/ns/javaee/web-app_4_0.xsd"
        version="4.0">
        <display-name>Oldenburg</display-name>
    </web-app>
    ```

4. Save `web.xml` and repeat _Maven > Update Project..._ from step 2. It **should** fix the errors that are showing, but it doesn't. So we have to fix it manually;

5. Locate the hidden `.settings` folder inside the _oldenburg_ project directory. Open the file `.settings/org.eclipse.wst.common.project.facet.core.xml` and change the `jst.web` version to `4.0`:

    ```xml
    <installed facet="jst.web" version="4.0"/>
    ```

6. Save the file and repeat _Maven > Update Project..._ from step 2;

7. Finally, in the _Project Explorer_, right-click the _oldenburg_ project and select _Properties_. In the _Project Facets_ page, uncheck _JavaServer Faces_, click _Apply_, check it back and select the latest version (2.3);

8. Also, select _CDI (Contexts and Dependency Injection)_ (also the latest version, 2.0), as JSF will not work properly without CDI anymore;

9. Before you click _Apply_ again, click on _Further configuration available..._. Under _JSF Implementation Library_, select _Library Provided by Target Runtime_. Under _URL Mapping Patterns_, make sure `*.xhtml` is showing. Click _OK_, then _Apply and Close_;

10. If you want to make sure everything is properly configured, open `Deployed Resources/webapp/WEB-INF/web.xml` and check that the `Faces Servlet` is there. Also, check that Eclipse created the files `Deployed Resources/webapp/WEB-INF/beans.xml` and `Deployed Resources/webapp/WEB-INF/faces-config.xml`.

You can now test your Web application. Open `Deployed Resources/webapp/index.jsp`, add `<%= new java.util.Date() %>` inside the `<body></body>` of the page, then save, deploy and test. If you don't know how to do this, here it is:

1. Open the _Servers_ view;
2. Right-click _WildFly 17_ and select _Add and Remove..._;
3. Using the _Add_ button, select and move _oldenburg_ from the left (_Available_) to the right (_Configured_);
4. Click _Finish_, then right-click _WildFly 17_ again and select _Start_;
5. Open http://localhost:8080/oldenburg/ in your favorite Web browser.

[Next: apply a ready-to-use layout](Tutorial02)