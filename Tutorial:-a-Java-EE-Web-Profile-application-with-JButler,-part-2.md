In this step we create the [Marvin](https://github.com/dwws-ufes/Marvin) project and set it up to use [JButler](https://github.com/dwws-ufes/jbutler).

> **Note:**
>
> This tutorial could be used in two ways: (a) to implement a feature in [Marvin](https://github.com/dwws-ufes/Marvin) using [JButler](https://github.com/dwws-ufes/jbutler) to experiment it; or (b) to bootstrap a new system. In the latter case, you should replace all occurrences of `marvin` or _Marvin_ with your system's name.


## Database creation and set-up

We will use JPA (Java Persistence API), one of the Java EE standards, persisting our objects in a relational database stored in the MySQL server. We need, therefore, to:

1. Create a database schema named `marvin`;
2. Create a database user named `marvin` with password `marvin`;
3. Give user `marvin` full permission for the schema `marvin`.

To do that, use MySQL Workbench. Once you open it, connect to the server using the _root_ user (the administrator) and you should see a screen similar to the figure below. If you see an error message at the bottom of the screen indicating that a connection to the server could not be established, click on _Server > Startup/Shutdown_ and click the button to start the server.

![MySQL Workbench after connecting to the server as the root user.](https://raw.github.com/wiki/dwws-ufes/jbutler/images/tutorial-mysql-workbench-01.png)

To create the database, click the _Create a new schema_ button in the toolbar, indicated by the red arrow in the above figure. Fill in `marvin` as _Schema Name_ and select _utf8 - default collation_ as _Default Collation_. Finally, click _Apply_ and then _Apply_ again to create the database schema.

Next, click on _Users and Privileges_ at the left-hand side of the Workbench's window and the _Administration - Users and Privileges_ tab should open (see figure below). Click on the _Add Account_ button and fill in the `marvin` user information like shown in the figure below (the password, which is hidden in the figure, should be `marvin` as well):

![Creating the marvin user in MySQL Workbench.](https://raw.github.com/wiki/dwws-ufes/jbutler/images/tutorial-mysql-workbench-02.png)

Click _Apply_ and then switch to the _Schema Privileges_ section of the user details (see figure below). Click the _Add Entry_ button, choose the _Selected schema_ radio button and select _Marvin_ at the list of schemas. Click OK to go back to the _Schema Privileges_ screen, click the _Select "ALL"_ button to give the `marvin` user all the necessary permissions over the `marvin` schema and, finally, click _Apply_. The schema privileges configuration should end up like shown in the figure below:

![Setting up schema privileges for the marvin user and the marvin schema.](https://raw.github.com/wiki/dwws-ufes/jbutler/images/tutorial-mysql-workbench-03.png)

You can now close MySQL Workbench.


## Datasource configuration in WildFly

While we could configure JPA to connect to the database we have just created in a configuration file in our project, creating a datasource for it in WildFly allows us to use JTA (Java Transaction API), another standard from Java EE, which provides us with automatic transaction management.

To create a JTA datasource for _Marvin_ in WildFly, open the file `$WILDFLY_HOME/standalone/configuration/standalone.xml` and look for the tag `<subsystem xmlns="urn:jboss:domain:datasources:4.0">`. Inside this tag, there is a `<datasources>` tag which holds the configuration for the `java:jboss/datasources/ExampleDS` datasource that WildFly comes with. Next to it, add a datasource for the `marvin` database in MySQL:

```xml
<datasource jta="true" jndi-name="java:jboss/datasources/Marvin" pool-name="MarvinPool" enabled="true" use-java-context="true">
    <connection-url>jdbc:mysql://localhost:3306/marvin</connection-url>
    <driver>mysql</driver>
    <security>
        <user-name>marvin</user-name>
        <password>marvin</password>
    </security>
</datasource>
```

> If you have SSL problems connecting to the MySQL database with Connector/J, try to append `?useSSL=false` to the connection URL. (Thanks [Claudenir](https://github.com/claudenirmf) for the tip!).

It's a good idea, at this point, to test if the MySQL driver and the data source were properly configured in WildFly. To do this, start the server from within Eclipse's _Servers_ view and verify that the console outputs no errors or exceptions. Instead, you should see messages similar to these (`...` indicates other messages in between):

```
INFO  [org.jboss.modules] (main) JBoss Modules version 1.5.2.Final
...
INFO  [org.jboss.as.connector.deployers.jdbc] (MSC service thread 1-4) WFLYJCA0018: Started Driver service with driver-name = mysql
...
INFO  [org.jboss.as.connector.subsystems.datasources] (MSC service thread 1-3) WFLYJCA0001: Bound data source [java:jboss/datasources/Marvin]
...
INFO  [org.jboss.as] (Controller Boot Thread) WFLYSRV0025: WildFly Full 10.1.0.Final (WildFly Core 2.2.0.Final) started in 22253ms - Started 734 of 970 services (405 services are lazy, passive or on-demand)
```


## Project creation and JButler set-up in Eclipse

We are finally ready to move to Eclipse and start developing our application. Instead of creating a new project, however, we'll use a base project created for this tutorial and based on the [Marvin](https://github.com/dwws-ufes/Marvin) project.

> **Why do it this way?**
>
> [JButler](https://github.com/dwws-ufes/jbutler)'s base project is basically a copy of [Marvin](https://github.com/dwws-ufes/Marvin) before any of its modules were developed, so the only features that are implemented are _Install System_, _Log in_ and _Log out_, which are fairly common in many information systems, so you might as well reuse them instead of creating them from scratch.
>
> Moreover, the base project already has [Marvin](https://github.com/dwws-ufes/Marvin)'s decorator, which is based on [AdminLTE](https://almsaeedstudio.com/preview), a responsive, HTML5 free web design. Also, some base files that are used by [JButler](https://github.com/dwws-ufes/jbutler) are also already there.
>
> If, however, you'd like to start your own project from scratch, what you need to do is to create a new Dynamic Web Project targeted to the Wildfly server, convert it to a Maven project and then add [JButler](https://github.com/dwws-ufes/jbutler) as a dependency, as explained in [JButler's README file](https://github.com/dwws-ufes/jbutler/blob/master/README.md).
>
> Enough explanation, let's move on.

Here are the steps to copy [JButler](https://github.com/dwws-ufes/jbutler)'s base project contents into a new Eclipse project:

1. **Create a simple project**: in Eclipse, click on the _File > New > Project..._ menu and select _General > Project_ (yes, the simplest project type, not even a Java project) and click _Next_. Call it _Marvin_ (_Project name_ field) and click _Finish_;

2. **Create a Git repository in the project folder**: click on the _Window > Show View > Other..._ menu and select _Git > Git Repositories_ and click OK. In that view, click on the fourth icon of the toolbar (whose tooltip is _Create a new Git repository and add to this view_), select the _Marvin_ directory in your workspace and click _Finish_;

3. **Commit the simple project**: right-click the new _Marvin_ repository and select _Commit_. Write a commit message (e.g., _Empty project configuration_), move all files from _Unstaged Changes_ to _Staged Changes_ (actually there's just one, the `.project` file with your project's configuration) and click _Commit_. This will create the _master_ branch at your local repository;

4. **Copy the contents from the base project**: Right-click the _Marvin_ repository again and select _Remote > Fetch_. Fill in `https://github.com/dwws-ufes/jbutler-base-project.git` at the _URI_ field and click _Next_. Click on the _Add All Branches Spec_ button and then _Finish_. This will copy the contents of the base project to a _choose_remote_name/master_ branch at your local repository;

5. **Merge the branches**: right-click the _Marvin_ repository once again and click on _Merge..._. Select the _choose_remote_name/master_ branch under _Remote Tracking_, change _Merge options_ to the _Squash_ option and click on _Merge_. This will squash all commits that were imported from the GitHub remote repository into a single merge commit and will cause an (expected) conflict (denoted by the red arrows icon over the project's folder) concerning the `.project` file, since both _Marvin_ and _jbutler-base-project_ projects have one of those. Since this is an essencial file to Eclipse, this conflict will cause an error message to appear. Don't panic and click _OK_, we'll fix it next;

6. **Resolve the conflict**: right-click the _Marvin_ project under _Project Explorer_, select _Team > Synchronize Workspace_. Eclipse will automatically switch to the _Team Synchronizing_ perspective, which shows the _Synchronize_ view at the left-hand side of the window, in which you can see all files in the _Marvin_ repository, including Eclipse's `.project` configuration file, the file in conflict (look for the red arrows icon). This is what you'll see when you double-click and open it:

    ```xml
    <?xml version="1.0" encoding="UTF-8"?>
    <projectDescription>
    <<<<<<< HEAD
        <name>Marvin</name>
        <comment></comment>
        <projects>
        </projects>
        <buildSpec>
        </buildSpec>
        <natures>
    =======
        <name>jbutler-base-project</name>
        <comment></comment>
        <projects>
        </projects>
        <buildSpec>
            <buildCommand>
                <name>org.eclipse.wst.jsdt.core.javascriptValidator</name>
                <arguments>
                </arguments>
            </buildCommand>
            <buildCommand>
                <name>org.eclipse.jdt.core.javabuilder</name>
                <arguments>
                </arguments>
            </buildCommand>
            <buildCommand>
                <name>org.eclipse.wst.common.project.facet.core.builder</name>
                <arguments>
                </arguments>
            </buildCommand>
            <buildCommand>
                <name>org.eclipse.wst.validation.validationbuilder</name>
                <arguments>
                </arguments>
            </buildCommand>
            <buildCommand>
                <name>org.eclipse.m2e.core.maven2Builder</name>
                <arguments>
                </arguments>
            </buildCommand>
        </buildSpec>
        <natures>
            <nature>org.eclipse.m2e.core.maven2Nature</nature>
            <nature>org.eclipse.jem.workbench.JavaEMFNature</nature>
            <nature>org.eclipse.wst.common.modulecore.ModuleCoreNature</nature>
            <nature>org.eclipse.wst.common.project.facet.core.nature</nature>
            <nature>org.eclipse.jdt.core.javanature</nature>
            <nature>org.eclipse.wst.jsdt.core.jsNature</nature>
    >>>>>>> refs/remotes/choose_remote_name/master
        </natures>
    </projectDescription>
    ```
    The lines between `<<<<<<< HEAD` and `=======` belong to _Marvin_, whereas the lines between `=======` and `>>>>>>> refs/remotes/choose_remote_name/master` belong to the base project, explaining the conflict. To manually merge this conflict, keep the `<name>Marvin</name>` from _Marvin_'s version of the file, but use all the other tags from the base project version. Don't forget to remove the lines starting with `=======`, `<<<<<<<` and `>>>>>>>`. After you do that, right-click `.project` and select _Mark as Merged_. Your `.project` file should end up like this:

    ```xml
    <?xml version="1.0" encoding="UTF-8"?>
    <projectDescription>
        <name>Marvin</name>
        <comment></comment>
        <projects>
        </projects>
        <buildSpec>
            <buildCommand>
                <name>org.eclipse.wst.jsdt.core.javascriptValidator</name>
                <arguments>
                </arguments>
            </buildCommand>
            <buildCommand>
                <name>org.eclipse.jdt.core.javabuilder</name>
                <arguments>
                </arguments>
            </buildCommand>
            <buildCommand>
                <name>org.eclipse.wst.common.project.facet.core.builder</name>
                <arguments>
                </arguments>
            </buildCommand>
            <buildCommand>
                <name>org.eclipse.wst.validation.validationbuilder</name>
                <arguments>
                </arguments>
            </buildCommand>
            <buildCommand>
                <name>org.eclipse.m2e.core.maven2Builder</name>
                <arguments>
                </arguments>
            </buildCommand>
        </buildSpec>
        <natures>
            <nature>org.eclipse.m2e.core.maven2Nature</nature>
            <nature>org.eclipse.jem.workbench.JavaEMFNature</nature>
            <nature>org.eclipse.wst.common.modulecore.ModuleCoreNature</nature>
            <nature>org.eclipse.wst.common.project.facet.core.nature</nature>
            <nature>org.eclipse.jdt.core.javanature</nature>
            <nature>org.eclipse.wst.jsdt.core.jsNature</nature>
        </natures>
    </projectDescription>
    ```    

7. **Final fix**: Go back to _Java EE_ perspective and notice your project has an error (if you open the _Markers_ view you'll see is something about its JPA facet). To fix it, right-click the _Marvin_ project, select _Maven > Update project..._ and click _OK_.

Everything should be error-free at this point and if you open _Java Resources > Libraries > Maven Dependencies_ you should see some JARs: `primefaces-6.1.jar`, `bootstrap-1.0.10.jar` and `jbutler-wp-1.2.4.jar` (versions may vary if these components are updated after this tutorial was written).

If you want, you can delete the _choose_remote_name/master_ branch by right-clicking on it under _Marvin > Branches > Remote Tracking_ at the _Git Repositories_ view and selecting _Delete Branch_. Also, it makes sense to delete or to edit the _README.md_ file, which was fetched from the base project and may cause confusion if you send this new project to a GitHub repository...

There's one down side of copying [JButler](https://github.com/dwws-ufes/jbutler)'s base project this way: if we deploy it, WildFly will think that the web application is called _jbutler-base-project_ instead of _Marvin_. This is because _Marvin_ inherits from the base project its Web context root name. Right-click the _Marvin_ project and select _Properties_. Then, at the _Web Project Settings_ section, change the _Context root_ field contents from `jbutler-base-project` to `Marvin` and click _OK_.

However, that does not fix it completely, thanks to an [Eclipse bug](http://stackoverflow.com/questions/2174581/why-when-i-rename-a-project-in-eclipse-does-tomcat-not-pick-up-the-new-resource). A configuration file, more precisely _.settings/org.eclipse.wst.common.component_ keeps two references to the old project name. To change it, click on _Search > File_, fill in the _Containing text_ field with `jbutler-base-project` and click _Search_. The _Search_ view will show _Marvin > .settings > org.eclipse.wst.common.component_ and if you expand it, you'll see the two places the `jbutler-base-project` name still lingers there and also in the `<artifactId />` tag of _pom.xml_. Change them to `Marvin` (I belive for Maven's _pom.xml_ the correct is `marvin`, lower case), save and now you're done.

You might also want to make sure that the `<wb-module deploy-name="">` tag in _.settings/org.eclipse.wst.common.component_ contains the same name as the context root of your WebApp. It may contain a version suffix (e.g., `Marvin-1.2.2`), so remove it (e.g., make it `Marvin`).

Finally, it is possible that Maven will fail to retrieve some of the project's dependencies due to a problem with SSL certificates. If that happens, please read [the README file at Marvin's repository](https://github.com/dwws-ufes/Marvin#maven-primefaces-and-ssl-certificates) to learn how to solve it.



## Testing the application

To make sure everything is in order before we actually start developing the application, deploy and test it:

1. Open the _Servers_ view, right-click the WildFly server and choose _Add and Remove..._. Move the _Marvin_ project from the _Available_ list to the _Configured_ list and click _Finish_;

2. Make sure the MySQL server is already started, start the WildFly server and open [http://localhost:8080/Marvin/](http://localhost:8080/Marvin/) -- the initial screen should be shown, as in the figure below;

    ![Marvin's start screen, with the _Install System_ feature available in the menu.](https://raw.github.com/wiki/dwws-ufes/jbutler/images/tutorial-marvin-shot-01.png)

3. Open the MySQL Workbench tool and see that JPA has already created tables for some domain entities that already exist in the base project;

4. Click on _Install System_ menu of _Marvin_, fill in your data as administrator and click on _Register admin_. Then fill in your university's acronym (e.g., `Ufes`) in the next screen and click _Save configuration_;

5. You can now log in (at the left-hand side menu) and log out (at the top-right menu that shows if you click your own name).

Try resizing the browser screen to simulate lower screen sizes (tablets and smartphones) and you'll see [AdminLTE](https://almsaeedstudio.com/preview)'s responsive features in action...

Next: [[understand the base project's architecture|Tutorial: a Java EE Web Profile application with JButler, part 3]]
