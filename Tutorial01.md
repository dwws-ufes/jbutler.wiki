## JButler has moved!

The new version of JButler is now [hosted at Labes/UFES](https://gitlab.labes.inf.ufes.br/labes/jbutler) and there is a [new tutorial as well](https://gitlab.labes.inf.ufes.br/labes/jbutler/-/wikis/home). This repository contains an older version, if you're interested.

***

## JButler Tutorial, Part 01: create a new Web project

We are finally ready to move to Eclipse and start developing our application:

1. Open Eclipse's Java EE perspective;
2. Click on the _File > New > Maven Project_ menu and click _Next_;
3. Select the _maven-archetype-webapp_ archetype (from _org.apache.maven.archetypes_) and click _Next_;
4. Finally, fill in the information below and click _Finish_:
    * Group Id: `br.ufes.informatica`
    * Artifact Id: `oldenburg`
    * Version: `1.0`

Next, we need to make some adjustments in a few configuration files in order to use the latest versions of Java and Jakarta EE technology:

1. Open `pom.xml` and replace the following inside the `<properties></properties>` tag (this sets the Java version to 13):

    ```xml
    <maven.compiler.source>13</maven.compiler.source>
    <maven.compiler.target>13</maven.compiler.target>
    ```

2. Also add the following dependency under the `<dependencies></dependencies>` tag (this tells Maven that we will use Jakarta EE 8. We only need the API, since the actual libraries are provided by WildFly at runtime):

    ```xml
    <dependency>
        <groupId>jakarta.platform</groupId>
        <artifactId>jakarta.jakartaee-api</artifactId>
        <version>8.0.0</version>
        <scope>provided</scope>
    </dependency>
    ```

2. Save `pom.xml`, open `Deployed Resources/webapp/WEB-INF/web.xml` and replace its contents to the following (this updates the Web application configuration to version 4.0):

    ```xml
    <?xml version="1.0" encoding="UTF-8"?>
    <web-app xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
        xmlns="http://xmlns.jcp.org/xml/ns/javaee"
        xsi:schemaLocation="http://xmlns.jcp.org/xml/ns/javaee http://xmlns.jcp.org/xml/ns/javaee/web-app_4_0.xsd"
        version="4.0">
        <display-name>Oldenburg</display-name>
    </web-app>
    ```

3. Save `web.xml`, right-click the _oldenburg_ project, select _Maven > Update Project..._, then click _OK_;

4. Right-click the _oldenburg_ project, select _Properties_. Go to the _Project Facets_ page and make sure that _Java_ is set to version _13_. If not, set it and click _Apply_. Go to the _Java Build Path_ page and, under the _Libraries_ tab, make sure that the _JRE System Library_ is also version 13. If not, select it, click _Edit_ and set the _Execution environment_ to JavaSE-13 and click _Finish_; 

5. Back at the _Project Facets_ page, try to change _Dynamic Web Module_ to verion _4.0_. If you can, click _Apply and Close_. If you cannot, click _Cancel_, locate the hidden `.settings` folder inside the _oldenburg_ project directory, open the file `.settings/org.eclipse.wst.common.project.facet.core.xml` and change the `jst.web` version to `4.0`:

    ```xml
    <installed facet="jst.web" version="4.0"/>
    ```

6. Then, save the file, right-click the _oldenburg_ project, select _Refresh..._ and check back at the _Project Facets_ page that _Dynamic Web Module_ is not at version _4.0_;

7. Still at the _Project Facets_ page, check _JavaServer Faces_ and select the latest version (2.3);

8. Also, select _CDI (Contexts and Dependency Injection)_ (also the latest version, 2.0), as JSF will not work properly without CDI anymore;

9. Before you click _Apply_ again, click on _Further configuration available..._. Click _Next_ to accept the default CDI configuration. Then, under _JSF Implementation Library_, select _Disable Library Configuration_. Under _URL Mapping Patterns_, make sure `*.xhtml` is showing. Click _OK_, then _Apply and Close_;

10. If you want to make sure everything is properly configured, open `Deployed Resources/webapp/WEB-INF/web.xml` and check that the `Faces Servlet` is there. Also, check that Eclipse created the files `Deployed Resources/webapp/WEB-INF/beans.xml` and `Deployed Resources/webapp/WEB-INF/faces-config.xml`.

You can now test your Web application. Open `Deployed Resources/webapp/index.jsp`, add `<p><%= new java.util.Date() %></p>` inside the `<body></body>` of the page, then save, deploy and test. If you don't know how to do this, here it is:

1. Open the _Servers_ view;
2. Right-click _WildFly 22_ and select _Add and Remove..._;
3. Using the _Add_ button, select and move _oldenburg_ from the left (_Available_) to the right (_Configured_);
4. Click _Finish_, then right-click _WildFly 12_ again and select _Start_;
5. Open http://localhost:8080/oldenburg/ in your favorite Web browser.

If the Web application works and, in the _Markers_ view, you still see some errors under _Maven Java EE Configuration Problem_, select these errors, right-click on them and select _Delete_, so they no longer bother you. If you still see little error icons at the _Project Explorer_, right-click the _oldenburg_ project and select _Refresh..._ to make them go away.

[Next: apply a ready-to-use layout](Tutorial02)
