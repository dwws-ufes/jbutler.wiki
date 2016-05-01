In this step we explain the architecture of [JButler](https://github.com/dwws-ufes/jbutler)'s base project (i.e., [Marvin](https://github.com/dwws-ufes/Marvin)), which we suggest for most Web-based Information Systems (WIS) and on which [JButler](https://github.com/dwws-ufes/jbutler) is based.

This step of the tutorial is optional and recommended only if you wish to understand what has already been done in the [Marvin](https://github.com/dwws-ufes/Marvin)-based base project you copied in the previous step. If you don't need to (or don't care), you can skip to the [[next step|Tutorial: a Java EE Web Profile application with JButler, part 4]] and implement the CRUD using [JButler](https://github.com/dwws-ufes/jbutler).


## The WIS architecture

[JButler](https://github.com/dwws-ufes/jbutler)'s mini CRUD framework is built for use in WISs that follow a three-tier architecture on top of Java Enterprise Edition, as shown in the figure below.

![Proposed architecture for Web-based Information Systems that use Java EE.](https://raw.github.com/wiki/dwws-ufes/jbutler/images/tutorial-webapp-architecture.png)

At the **Presentation Tier**, the **View** is composed of Web pages and related resources (scripts, stylesheets, images, etc.). Facelets applies a template to our pages, whereas [Primefaces](http://www.primefaces.org), a JSF component library that offers a [large set of components](http://www.primefaces.org/showcase/index.xhtml), is used to assemble web forms and such.

The **Control** package contains JSF Managed Beans, which are classes responsible for establishing the communication between "the Java world" and "the Web world": JSF Web pages at the **View** refer to attributes and methods of JSF Beans at the **Control** using an Expression Language (EL), allowing users to send and obtain data from the WIS using a Web-based user interface.

At the **Business Tier**, the **Application** and **Domain** packages implement the business rules independently of the presentation and persistence technologies. In **Domain** we have the entity (persistent) classes that represent elements of the domain of the problem (in this case, academics, students, classes, etc.), whereas in **Application** there are Session EJBs which implement the use cases of the system (register an academic, manage an academic's research, etc.).

Finally, the **Data Access Tier** is composed of a single package, **Persistence**, which is where the [Data Access Objects](http://en.wikipedia.org/wiki/Data_access_object) are. The DAOs are responsible for storing, retrieving and deleting data from the domain entities in the data storage (in our case, the MySQL database) and uses JPA to do it through [Object/Relational Mapping](http://en.wikipedia.org/wiki/Object-relational_mapping).

The dependencies between the three tiers -- **Control** depends on **Application** to execute the system's use cases upon user request and, in its turn, **Application** depends on **Persistence** to store data in the database -- are satisfied by CDI, which, along with JSF, EJBs and JPA, is part of Java EE.

In what follows, we'll describe what [Marvin](https://github.com/dwws-ufes/Marvin) brings in each of the three layers of its architecture.


## The presentation tier

[Marvin](https://github.com/dwws-ufes/Marvin) uses JSF and, therefore, its Eclipse project has the _JSF Facet_ configured. If you right-click on the project and open its properties, under _Project Facets_ you'll see _JavaServer Faces_ is checked. Moving on to _Project Facets > Java Server Faces_, you'll see that we chose to use the JSF implementation provided by the target runtime, i.e., WildFly.

The JSF configuration also maps any request that ends in `.faces` to JSF. Eclipse, unfortunately, doesn't show that anywhere, unless we perform a _trick_: under _Project Facets_, uncheck _JavaServer Faces_ and click _Apply_, then check _JavaServer Faces_ back again so the _Further configuration available..._ link shows up. Clicking on that link will allow you to configure the _URL Mapping Patterns_. You can also change that directly in _WebContent/WEB-INF/web.xml_, in the part that is shown below:

```xml
  <servlet>
    <servlet-name>Faces Servlet</servlet-name>
    <servlet-class>javax.faces.webapp.FacesServlet</servlet-class>
    <load-on-startup>1</load-on-startup>
  </servlet>
  <servlet-mapping>
    <servlet-name>Faces Servlet</servlet-name>
    <url-pattern>*.faces</url-pattern>
  </servlet-mapping>
```

### The _web.xml_ file

If you take this opportunity to explore [Marvin](https://github.com/dwws-ufes/Marvin)'s _web.xml_, you'll see that it comes with a bunch of other configuration items. Here's what each of them does:

* `javax.faces.PROJECT_STAGE = Development`: when under development, error messages are more informative, but at the cost of performance. When you're ready to put your WIS under production, change it to `Production` to emphasize performance and have some of those error messages turned off. See [this blog](https://community.oracle.com/blogs/driscoll/2009/09/28/jsf-20-reminder-project-stage);

* `javax.faces.INTERPRET_EMPTY_STRING_SUBMITTED_VALUES_AS_NULL = true`:  does exactly what is says, sending `null` values to String parameters when their respective form fields are empty. This is required for [Bean Validation to enforce the `@NotNull` validation for Strings](https://docs.oracle.com/cd/E19798-01/821-1841/gkcrg/index.html);

* `javax.faces.DATETIMECONVERTER_DEFAULT_TIMEZONE_IS_SYSTEM_TIMEZONE = true`: this [changes the default time zone of JSF date/time converters](http://stackoverflow.com/a/7491706/361343) from UTC to the time zone of the machine that runs the application server. In practice, this solves a bug that adjusts all date/time values you send to such converters to UTC before setting them at their destination objects, which depending on where you are in the World might not be a good thing! For instance, in Brazil the converters subtract 3 hours and all dates end up being saved as the day before (for when you want just the date, the time part is sent as 00:00);

* The `org.primefaces.examples.filter.CharacterEncodingFilter` filter: this is a Servlet filter that forces Unicode (UTF-8) character encoding to all requests. Implemented by PrimeFaces development team and [available at GitHub](https://github.com/svn2github/primefaces-showcase/blob/master/src/main/java/org/primefaces/examples/filter/CharacterEncodingFilter.java) under the [Apache License, Version 2.0](http://www.apache.org/licenses/LICENSE-2.0), it was copied as such to JButler;

* `com.sun.faces.allowTextChildren = true`: this configuration allows children of `<h:inputText />` and `<h:outputText />` to be rendered in JSF 2.0. It's [required by PrimeFaces 2.x](http://stackoverflow.com/a/3298723/361343). Checking if this is still required is [on our TO-DO list](https://github.com/dwws-ufes/jbutler-base-project/issues/2);

* `primefaces.THEME = bootstrap`: this selects one of [PrimeFaces' community themes](http://www.primefaces.org/themes), namely the _bootstrap_ theme, which was also defined as a dependency in our `pom.xml` file (so if you want to switch themes, remember to change also the Maven dependency);

* `<session-timeout>30</session-timeout>`: this sets the timeout for HTTP sessions for 30 minutes;

* `<welcome-file-list>`: come on, you should [know this one](https://docs.oracle.com/cd/E24329_01/web.1211/e21049/web_xml.htm#WBAPP535)!

* Error page for `javax.faces.application.ViewExpiredException`: defines which Web page to render when a `ViewExpiredException` is thrown, i.e., when you're sending a postback request to the server and the associated view is no longer there. See [this](http://stackoverflow.com/a/3642969/361343) for a lot more information on this issue;

* Error page for `javax.ejb.EJBAccessException`: defines which Web page to render when a `EJBAccessException` is thrown, i.e., when [a client access to a business method was denied](http://docs.oracle.com/javaee/7/api/javax/ejb/EJBAccessException.html);

* Error page for `javax.ejb.EJBException`: defines which Web page to render when a `EJBException` is thrown, i.e., when [the invoked business method or callback method could not be completed because of an unexpected error (e.g. the instance failed to open a database connection)](http://docs.oracle.com/javaee/7/api/javax/ejb/EJBException.html); 

* Error page for `javax.faces.FacesException`: defines which Web page to render when a `FacesException` is thrown, i.e., when [something went wrong while JSF was processing the request](http://docs.oracle.com/javaee/7/api/javax/faces/FacesException.html).

### Facelets

[Marvin](https://github.com/dwws-ufes/Marvin) uses the [AdminLTE](https://almsaeedstudio.com/preview) HTML 5, responsive template, applying it to every page using a Facelets decorator. The decorator can be found at _WebContent/resources/default/decorator.xhtml_ and is the result of simplifying [AdminLTE](https://almsaeedstudio.com/preview) and adapting it to use with JSF/Facelets. Explaining it would make this part of the tutorial even longer than it already is (sorry!).

If you open _WebContent/index.xhtml_ you'll see how the decorator is applied. A web pages is a `<ui:composition />`, defining four sections: `head`, `title`, `description` and `body`. `<ui:insert />` tags at the decorator show where each of these sections go.

You'll notice that the _resources_ folder has a single subfolder called _default_. This subfolder represents the default decorator. One can create other decorators for the same WIS and even change them at the request of the user or using some other logic. Inside the _resources/default_ folder you'll find:

* _images_: images of the default template; 
* _stylesheets_: CSS style sheets of the default template;
* _decorator.xhtml_: the decorator itself;
* _form*.xhtml_: form and form field decorations, mini-templates done in Facelets to reuse code that is useful in HTML forms (e.g., validation).

You can see an example of use of the latter in the _Install System_ feature we used in the previous step of the tutorial. If you open the file _WebContent/core/installSystem/index.xhtml_, you'll see the following code starting at line 26:

```xml
<!-- The form to be filled with information on the administrator. -->
<ui:decorate template="/resources/#{coreInfo.decorator}/form.xhtml">
    <ui:param name="formName" value="form" /> 
    <ui:param name="formLabel" value="#{msgsCore['installSystem.form.admin']}" />
    <p:focus />

    <ui:decorate template="/resources/#{coreInfo.decorator}/formfield.xhtml">
        <ui:param name="fieldName" value="name" />
        <ui:param name="label" value="#{msgsCore['installSystem.field.admin.name']}" />
        <p:inputText id="name" value="#{installSystemController.admin.name}" required="true" pt:placeholder="#{msgsCore['installSystem.field.admin.name.placeholder']}">
            <f:ajax event="blur" render="nameField shortNameField" listener="#{installSystemController.suggestShortName}" />
        </p:inputText>
    </ui:decorate>
```

The `<ui:decorate />` tags specify which mini-template is to be applied. There's one for the entire form and one for each field (we show above only the first field, called `name`). For each `<ui:decorate />`, you can specify parameters (`<ui:param />`) and sections (`<ui:define />`, not currently used), the latter working just like the main decorator. Anything inside the `<ui:decorate />` tag that is not a parameter nor a section is the main section to be inserted.

The mini-template has the generic code that is used in every form/field, whereas in the page you only have to specify that which is specific for that form/field. For instance, this is the main contents of the _form.xhtml_ mini-template:

```xml
<div class="box box-solid box-info">
    <div class="box-header with-border">
        <h3 class="box-title">
            <h:outputText value="#{formLabel}" />
        </h3>
    </div>
    <div class="box-body">
        <f:validateBean>
            <h:form id="#{formName}" pt:class="form-horizontal">
                <ui:insert />
            </h:form>
        </f:validateBean>
    </div>
</div>
```

This means that every form will be validated (`<f:validateBean />`) and will use a layout inspired by the [bootstrap](http://getbootstrap.com) front-end framework. No need to repeat this code in every form. The `<ui:insert />` tag without attributes indicates where to insert the main section when applying the mini-template. Something similar takes place in _formfield.xhtml_, but enough about this...

A final remark, since we mentioned the _WebContent/core/installSystem/_ folder, across the system, features are divided in subsystems and use cases. Inside _WebContent/core/installSystem/_, then, lie the web pages that belong to the _Install System_ use case from the _Core_ subsystem.

### Internationalization (i18n)

[Marvin](https://github.com/dwws-ufes/Marvin) is prepared for internationalization (i18n), meaning that all strings are externalized and could be translated to other languages in order to give users the possibility of switching.

Two files are provided in the _Java Resources/src/_ folder under package `br.ufes.inf.nemo.marvin`: _faces.properties_ and _messages.properties_. The former contains messages displayed by JSF in various ocasions such as, e.g., conversion and validation. This file is useful in case you want to customize some of these standard messages or if you want to translate them as part of your application's i18n effort.

The latter contains messages used by JButler, e.g., in its CRUD framework, and also global [Marvin](https://github.com/dwws-ufes/Marvin) messages. Note that messages that are specific to a subsystem should be placed under that subsystem's _view_ package, e.g., _Java Resources/src/br/ufes/inf/nemo/marvin/core/view/messages.properties_ (again, we specify packages hierarchically: Organization (Nemo) > WIS (Marvin) > Subsystem (Core) > Architectural Package (View)).

These resource bundles (name given in Java to _.properties_ files containing i18n strings) are then given to JSF via a configuration in _WebContent/WEB-INF/faces-config.xml_:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<faces-config xmlns="http://xmlns.jcp.org/xml/ns/javaee"
	xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
	xsi:schemaLocation="http://xmlns.jcp.org/xml/ns/javaee http://xmlns.jcp.org/xml/ns/javaee/web-facesconfig_2_2.xsd"
	version="2.2">

	<application>
		<!-- Defines the resource bundle that contains the standard JSF messages (overriding the ones provided). -->
		<message-bundle>br.ufes.inf.nemo.marvin.faces</message-bundle>

		<!-- Loads resource bundles for i18n messages and assigns names to them. -->
		<resource-bundle>
			<base-name>br.ufes.inf.nemo.marvin.messages</base-name>
			<var>msgs</var>
		</resource-bundle>
		<resource-bundle>
			<base-name>br.ufes.inf.nemo.marvin.core.view.messages</base-name>
			<var>msgsCore</var>
		</resource-bundle>

		<!-- Defines the default locale. -->
		<locale-config>
			<default-locale>en-US</default-locale>
		</locale-config>
	</application>

</faces-config>
```

Under `<application />`, the `<message-bundle />` tag specifies the fully qualified name (FQN) of the JSF messages bundle, whereas the [Marvin](https://github.com/dwws-ufes/Marvin) ones are specified using `<resource-bundle />`: `msgs` and `msgsCore`, the latter belonging to the _Core_ subsystem.


## The business tier

[Marvin](https://github.com/dwws-ufes/Marvin)'s _Core_ subsystem has classes in this tier, divided in two packages: `application` and `domain`.

The domain package contains the entities that are registered during the _Install System_ and _Log in_ use cases: the `Academic` which is the administrator of the website and the `MarvinConfiguration` object that holds the institution acronym (the only thing configured so far). Each domain class is properly annotated for Object/Relational Mapping with JPA and has their respective [JPA static metamodels](https://docs.oracle.com/javaee/7/tutorial/persistence-criteria002.htm#GJIUP) (in a different source folder called _src-metamodel_ and generated automatically by Eclipse) so we can use the Criteria API.

Domain classes already benefit from [JButler](https://github.com/dwws-ufes/jbutler)'s code by extending the `PersistentObjectSupport` [mapped superclass](http://docs.oracle.com/javaee/7/api/javax/persistence/MappedSuperclass.html). We will discuss [JButler](https://github.com/dwws-ufes/jbutler)'s features, however, in the next step of the tutorial.

The application package has a `CoreInformation` bean that holds package-wide information (provides the name of the current decorator, checks if the system is installed, etc.) and, following the [program to an interface, not an implementation](http://www.artima.com/lejava/articles/designprinciples.html) principle, one pair of stateless session EJB interface/implementation for each use case: `InstallSystemService` and `SessionInformation` (the latter is for the _Log In_ use case). The `Bean` prefix is used in the implementation classes. In these classes you can see that CDI was used to inject DAOs from the data access tier where they are needed.


## The data access tier

The base project comes with the JPA facet and _persistence.xml_ configured. Open _JPA Content/persistence.xml_ and switch to the _Source_ tab of the editor to see the following contents:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<persistence version="2.1" xmlns="http://xmlns.jcp.org/xml/ns/persistence" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:schemaLocation="http://xmlns.jcp.org/xml/ns/persistence http://xmlns.jcp.org/xml/ns/persistence/persistence_2_1.xsd">
	<persistence-unit name="Marvin">
		<provider>org.hibernate.ejb.HibernatePersistence</provider>
		<jta-data-source>java:jboss/datasources/Marvin</jta-data-source>
		<class>br.ufes.inf.nemo.jbutler.ejb.persistence.PersistentObjectSupport</class>
		<exclude-unlisted-classes>false</exclude-unlisted-classes>
		<properties>
			<property name="hibernate.hbm2ddl.auto" value="update" />
		</properties>
	</persistence-unit>
</persistence>
```

Deploying on [WildFly](http://wildfly.org), we will use [Hibernate](http://hibernate.org) as JPA implementation, since it already comes with the application server. We provide the name of the JTA data source we configured in [[the previous step|Tutorial: a Java EE Web Profile application with JButler, part 2]] and, at the end, we configure Hibernate to create database tables automatically when needed.

The `<class>` and `<exclude-unlisted-classes>` are also in the file because of an [Eclipse bug](http://stackoverflow.com/questions/12045710/jpa-mappedsuperclass-in-separate-jar-in-eclipse) that fails to recognize persistence mappings inherited from mapped superclasses that are located in JARs listed as dependencies of the project. By adding the mapped superclass to the list of persistent classes (in case of [JButler](https://github.com/dwws-ufes/jbutler), it's `PersistentObjectSupport`), Eclipse stops behaving strangely. Since we add a persistent class to the configuration, we also tell JPA not to consider only this class, but search for other JPA entities in the code.

[Marvin](https://github.com/dwws-ufes/Marvin)'s data access tier for the _Core_ subsystem is basically the `persistence` package, which contains a pair of stateless session EJB interface/implementation for each domain class that needs a DAO (in our case, both `Academic` and `MarvinConfiguration`). The `JPA` infix (between the name of the domain class and the `DAO` suffix) indicates the implementation.

[JButler](https://github.com/dwws-ufes/jbutler) also offers code for this tier, as each DAO interface extends `BaseDAO` and each implementation implements `BaseJPADAO`. We will discuss [JButler](https://github.com/dwws-ufes/jbutler)'s features, however, in the next step of the tutorial.


## The `people` package

The base project comes with [Marvin](https://github.com/dwws-ufes/Marvin)'s `br.ufes.inf.nemo.marvin.people` package, which contains some useful domain classes (mapped superclasses) useful for representing people (and their phone numbers), plus their respective static metamodels (in the same way as [Marvin](https://github.com/dwws-ufes/Marvin)'s _Core_ subsystem) and DAOs. They were given their own package because subsystems other than _Core_ might have use for them.


## Maven's _pom.xml_ 

Last, but not least, [JButler](https://github.com/dwws-ufes/jbutler)'s base project comes with Maven's _pom.xml_ properly configured to:

* Look for dependencies also in [PrimeFaces'](http://repository.primefaces.org) and [Nemo's](http://dev.nemo.inf.ufes.br/maven2) repositories;

* Use Java 8 (sorry if this is a problem for you, I'm a bleeding edge kind of guy);

* Retrieve [JButler](https://github.com/dwws-ufes/jbutler), [PrimeFaces' bootstrap theme](http://www.primefaces.org/themes) and their transitive dependencies automatically (we saw that in the previous step of the tutorial).

---

Now that you understand how [JButler](https://github.com/dwws-ufes/jbutler)'s base project (i.e., [Marvin](https://github.com/dwws-ufes/Marvin)) is organized, we can go back to talking about [JButler](https://github.com/dwws-ufes/jbutler) itself and its CRUD framework, next.

Next: [[implement a basic CRUD feature|Tutorial: a Java EE Web Profile application with JButler, part 4]]
