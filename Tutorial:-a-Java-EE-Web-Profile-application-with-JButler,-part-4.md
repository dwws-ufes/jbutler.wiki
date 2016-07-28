In this step we develop a simple CRUD (Create, Retrieve, Update and Delete) functionality in the [Marvin](https://github.com/dwws-ufes/Marvin) project using [JButler](https://github.com/dwws-ufes/jbutler)'s CRUD mini-framework.

The feature will be developed following the architecture described in [[the previous step of this tutorial|Tutorial: a Java EE Web Profile application with JButler, part 3]]. As before, we describe each layer of the architecture separately, but this time we begin with the data access and move towards the presentation.

The feature to be developed is the _Manage Academics_ use case, which allows the administrator to create, retrieve, update and delete academics from the system.


## The data access tier

For the _Manage Academics_ CRUD, we need the `persistence` package to provide a DAO for Academic objects (the latter belonging to the business tier). [JButler](https://github.com/dwws-ufes/jbutler) offers a base interface and class to create such a DAO, which has already been created at the base project. Here's its interface:

```java
package br.ufes.inf.nemo.marvin.core.persistence;

import javax.ejb.Local;

import br.ufes.inf.nemo.jbutler.ejb.persistence.BaseDAO;
import br.ufes.inf.nemo.jbutler.ejb.persistence.exceptions.MultiplePersistentObjectsFoundException;
import br.ufes.inf.nemo.jbutler.ejb.persistence.exceptions.PersistentObjectNotFoundException;
import br.ufes.inf.nemo.marvin.core.domain.Academic;

@Local
public interface AcademicDAO extends BaseDAO<Academic> {
	Academic retrieveByEmail(String email) throws PersistentObjectNotFoundException, MultiplePersistentObjectsFoundException;
}
```

The `@Local` EJB interface extends [JButler](https://github.com/dwws-ufes/jbutler)'s `BaseDAO` specifying the `Academic` class as the generic type. This would be enough for a CRUD, but this particular DAO is also used in the _Log in_ feature, which needs to retrieve academics given their e-mail addresses. The generic `BaseDAO` interface specifies the following methods:

* `long retrieveCount()`: returns how many instances of the `@Entity` class are found in the database;
* `long retrieveFilteredCount(Filter<?> filter, String value)`: returns how many instances of the Entity class that match the specified filter (with the given value) are found in the database;
* `List<T> retrieveAll()`: returns all the instances of the Entity class from the database;
* `List<T> retrieveWithFilter(Filter<?> filter, String value)`: returns all the instances of the Entity class that match the specified filter (with the given value) from the database;
* `List<T> retrieveSome(int[] interval)`: same as `retrieveAll()`, but with pagination (returns instances from `interval[0]` up to `interval[1]`);
* `List<T> retrieveSomeWithFilter(Filter<?> filter, String value, int[] interval)`:  same as `retrieveWithFilter()`, but with pagination;
* `T retrieveById(Long id)`: returns the instance of the Entity class that has the given ID;
* `T retrieveByUuid(String uuid)`: returns the instance of the Entity class that has the given UUID;
* `void save(T object)`: saves the instance in the database;
* `void delete(T object)`: deletes the instance from the database;
* `T merge(T object)`: merges the instance with the current entity manager (c.f. the [life-cycle of a persistent object](http://docs.oracle.com/cd/E14101_01/doc.1013/e13981/undejbs003.htm#CIHCJGGJ));
* `T refresh(T object)`: refreshes the instance with the current entity manager (c.f. the [life-cycle of a persistent object](http://docs.oracle.com/cd/E14101_01/doc.1013/e13981/undejbs003.htm#CIHCJGGJ)).

Don't worry that there are a lot of methods, they are all implemented by `BaseJPADAO`, so you're not inheriting the obligation to write them all, but instead you inherit all of them already implemented! Other than `retrieveByEmail()`, the `AcademicJPADAO` implementation needs to provide only a single method needed by the base DAO implementation, as we can see below:

```java
package br.ufes.inf.nemo.marvin.core.persistence;

import java.util.logging.Level;
import java.util.logging.Logger;

import javax.ejb.Stateless;
import javax.persistence.EntityManager;
import javax.persistence.PersistenceContext;
import javax.persistence.criteria.CriteriaBuilder;
import javax.persistence.criteria.CriteriaQuery;
import javax.persistence.criteria.Root;

import br.ufes.inf.nemo.jbutler.ejb.persistence.BaseJPADAO;
import br.ufes.inf.nemo.jbutler.ejb.persistence.exceptions.MultiplePersistentObjectsFoundException;
import br.ufes.inf.nemo.jbutler.ejb.persistence.exceptions.PersistentObjectNotFoundException;
import br.ufes.inf.nemo.marvin.core.domain.Academic;
import br.ufes.inf.nemo.marvin.core.domain.Academic_;

@Stateless
public class AcademicJPADAO extends BaseJPADAO<Academic> implements AcademicDAO {
	/** Serialization id. */
	private static final long serialVersionUID = 1L;

	/** The logger. */
	private static final Logger logger = Logger.getLogger(AcademicJPADAO.class.getCanonicalName());

	/** The application's persistent context provided by the application server. */
	@PersistenceContext
	private EntityManager entityManager;

	/** @see br.ufes.inf.nemo.util.ejb3.persistence.BaseJPADAO#getEntityManager() */
	@Override
	protected EntityManager getEntityManager() {
		return entityManager;
	}

	/** @see br.ufes.inf.nemo.marvin.core.persistence.AcademicDAO#retrieveByEmail(java.lang.String) */
	@Override
	public Academic retrieveByEmail(String email) throws PersistentObjectNotFoundException, MultiplePersistentObjectsFoundException {
		logger.log(Level.FINE, "Retrieving the academic whose e-mail is \"{0}\"...", email);

		// Constructs the query over the Academic class.
		CriteriaBuilder cb = entityManager.getCriteriaBuilder();
		CriteriaQuery<Academic> cq = cb.createQuery(Academic.class);
		Root<Academic> root = cq.from(Academic.class);

		// Filters the query with the email.
		cq.where(cb.equal(root.get(Academic_.email), email));
		Academic result = executeSingleResultQuery(cq, email);
		logger.log(Level.INFO, "Retrieve academic by the email \"{0}\" returned \"{1}\"", new Object[] { email, result });
		return result;
	}
}
```

`AcademicJPADAO` extends `BaseJPADAO<Academic>`, inheriting all the good stuff, already adapted to `Academic` (the `@Entity`) as the choice for the generic type. The method that needs to be implemented is `getEntityManager()`, which should return the entity manager, injected into `AcademicJPADAO` by CDI via `@PersistenceContext`.

In summary, we provided a DAO (divided in interface and implementation) that inherits all basic DAO features (save, retrieve, delete, etc.) from the CRUD mini-framework. The DAO class asks JPA for the _persistence context_, receiving _automagically_ from CDI an _entity manager_ object capable of communicating with the database through object/relational mapping (i.e. Hibernate). Being a stateless EJB, this class can be injected by CDI wherever it's needed. 


## The business tier

At this tier, concerning the _Manage Academics_ CRUD, we must have the domain class that represents academics (i.e., the `Academic` class) at the `domain` package and the _service class_ at the `application` package. The former is already provided by the base project for the same reason the DAO was: to implement the _Install System_ and _Log In_ features that come with it. The latter will be implemented at this step of the tutorial.

### The `domain` part of the CRUD

The `Academic` class extends the `Person` class from the `people` package described in [[the previous step of this tutorial|Tutorial: a Java EE Web Profile application with JButler, part 3]]. Bottom line, the `Academic` class has the following attributes we should consider when implementing the CRUD feature: `String name`, `Date birthDate`, `Character gender`, `String shortName` and `String email`. Some attributes will not be handled:

* `String password`: will be left `null`, the password should be set by the academic herself, not the administrator;

* `Set<Telephone> telephones`: will not be handled in this step of the tutorial;

* `Date creationDate`, `Date lastUpdateDate` and `Date lastLoginDate`: will be set automatically by the system.

As said before, the `Academic` class extends the `Person` class. This class, in its turn, extends [JButler](https://github.com/dwws-ufes/jbutler)'s `PersistentObjectSupport`, which is the domain part of the CRUD mini-framework. This part of the framework is actually divided in two classes, each of which providing also an interface:

* `PersistentObjectSupport` (`PersistentObject` interface): provides JPA `@Id` and `@Version` attributes so each domain entity has an artificial ID and implements optimistic locking. This class extends `DomainObjectSupport`;

* `DomainObjectSupport` (`DomainObject` interface): provides an unique universal identifier (UUID) based on `java.util.UUID` and implements `equals()` and `hashCode()` based on it.

The interfaces are provided in case the domain entities cannot extend a class from [JButler](https://github.com/dwws-ufes/jbutler) but the developer still wants to use its CRUD mini-framework.

### The `application` part of the CRUD

The `application` package contribution for this CRUD is the service that implements the CRUD scenarios that compose the use case. As with the DAOs, service classes are also separated in interface and implementation. As opposed to DAOs, they are not already implemented in the base project, so we begin coding new classes now, finally.

Right-click `Java Resources/src/br.ufes.inf.nemo.marvin.core.application`, choose _New_ > _Interface_ and fill in:

* _Name_: `ManageAcademicsService`;
* In _Extended interfaces_, click _Add..._ and add `br.ufes.inf.nemo.jbutler.ejb.application.CrudService<br.ufes.inf.nemo.marvin.core.domain.Academic>`. 

The service interface should also be a `@Local` EJB. For the implementation, right-click `Java Resources/src/br.ufes.inf.nemo.marvin.core.application`, select _New_ > _Class_ and fill in:

* _Name_: `ManageAcademicsServiceBean`;
* _Superclass_: `br.ufes.inf.nemo.jbutler.ejb.application.CrudServiceBean<br.ufes.inf.nemo.marvin.core.domain.Academic>`;
* In _Extended interfaces_, click _Add..._ and add `br.ufes.inf.nemo.marvin.core.application.ManageAcademicsService`.

Then, there are three simple steps to finish:

1. Mark the class as `@Stateless` (like the DAO);
2. Add the annotated attribute `@EJB private AcademicDAO academicDAO;` (notice we refer to the DAO's interface and ask CDI to automatically inject it using the `javax.ejb.EJB` annotation); and
3. Have the `getDAO()` method return the `academicDAO` attribute.

In summary, this creates a basic CRUD service, without any validation. You can add validation later in order to, for instance, prevent the users from creating two academics with the same e-mail address. The service inherits methods from the CRUD mini-framework which implement the basic CRUD use case scenarios (the CRUD acronym plus listing). The service implementation class asks CDI to inject the DAO and uses its methods to operationalize the scenarios.


## The presentation tier

At this tier, concerning the _Manage Academics_ CRUD, we must have the controller and the necessary web pages, respectively at the `controller` and `view` packages.

### The `controller` part of the CRUD

The `controller` package -- the Java part of the _presentation tier_ -- contributes with a single class to the CRUD (no need to split between interface and implementation, as the controller is used by the Web pages via EL, not injected by CDI as the service and the DAO are). As before, [JButler](https://github.com/dwws-ufes/jbutler) has a base class to help. Right-click `Java Resources/src/br.ufes.inf.nemo.marvin.core.controller` and select _New_ > _Class_. Then fill in:

* _Name_ = `ManageAcademicsController`;
* _Superclass_ = `br.ufes.inf.nemo.jbutler.ejb.controller.CrudController<br.ufes.inf.nemo.marvin.core.domain.Academic>`. 

Annotate the class with `@Named` (from `javax.inject`) and `@SessionScoped` (from `javax.enterprise.context`). Here, make sure to pay close attention and **not** use `javax.faces.bean.SessionScoped`! Although we **are** writing a JSF bean, since we have used CDI elsewhere, we have to always use CDI annotations (i.e., `javax.enterprise.context` ones) instead of the JSF ones. Yes, it's weird and CDI could have been developed in a way to consider JSF annotations, but it wasn't so trust me on this.

We finish our class with three more steps:

1. Add the annotated attribute `@EJB private ManageAcademicsService manageAcademicsService;` so the service class is injected at the controller by CDI;
2. Have the `getCrudService()` method return the `manageAcademicsService` attribute.
3. Add the following line of code to the `initFilters()` method to create a simple filter by academic name:

```java
addFilter(new SimpleFilter("manageAcademics.filter.byName", "name", getI18nMessage("msgsCore", "manageAcademics.text.filter.byName")));
```

The `getI18nMessage()` method inherited from [JButler](https://github.com/dwws-ufes/jbutler) retrieves text from a resource bundle registered in JSF. The `msgsCore` resource bundle is already registered in [the base project](https://github.com/dwws-ufes/jbutler-base-project/). So open _Java Resources/src/br/ufes/inf/nemo/marvin/core/view/messages.properties_ and add the following:

```
# Text for use case "Manage Academics":
manageAcademics.text.filter.byName = by name
```

This concludes the `controller` package and the Java part of the CRUD. In summary, we created a CRUD controller inheriting all basic features from the CRUD mini-framework, including methods to display existing objects in a paginated list, switching to a form to create new objects, or to see/update object details and to delete existing objects from the list. Like with the application before, CDI also plays a part here, injecting the service class so the controller can fulfill its role as the mediator between the Web pages and the application's functionality.

We can now finally provide the `view`.

### The `view` part of the CRUD

In the last (or first?) package of our architecture, we leave the _Java Resources_ part of our Eclipse project and start working with the _WebContent_ section. For the CRUD, we have basically two pages: the listing and the form. The former shows a list with the existing objects and allows the user to delete some of them, whereas the latter contains form fields to display an entity's attributes or to create/update entities.

By now you must have noticed how CRUD functionality is repetitive and even the things that are specific for our domain (the `Academic` class, for instance) could have been inserted as a parameter to a code generation tool (which doesn't exist, by the way, and you're welcome to create one and share!) which would do most of the things we have done so far.

So both the listing and the form pages have pre-written templates that allow you to quickly write them, even if they have dozens of lines of code. They are located in the _jbutler-templates_ folder directly under the project and are called _crud-form.xhtml_ and _crud-list.xhtml_. So, right-click the _WebContent/core_ folder of your project and select _New_ > _Folder_ to create a folder named _manageAcademics_. Then copy the template files to this new folder and rename them _form.xhtml_ and _list.xhtml_.

In these files, some variables in EL expressions have been used to represent the domain-specific aspects of the CRUD. For example:

* `#{msgs['manage${Entities}.title']}`: title of the CRUD page;
* `#{manage${Entities}Controller}`: the controller class;
* `#{entity.${attribute1}}`: one of the attributes of the managed entity.

The `${}` notation is **not** part of EL, though. It's just a way to make it easier for us to replace them with their proper names. Given that our controller is called `ManageAcademicsController` and that the academic attributes to show in the listing are `name` and `email`, to start customizing these generic templates to our "Manage Academics" CRUD pages you should use Eclipse's _Edit_ > _Find/Replace..._ feature, check the options _Case sensitive_ and _Wrap search_ and perform the following replacements in both _form.xhtml_ and _list.xhtml_:

* `${Entities}` -> `Academics`;
* `${attribute1}` -> `name`;
* `${attribute2}` -> `email`.

This sets up the listing page to show a table with the existing academics, showing their names and e-mails. Feel free to add/remove columns to show/hide attributes depending on your case. Just copy the `<p:column />` code and change it accordingly. It also sets up the form page to show a single field, for the `name` attribute. We thus need to replicate (and adjust) it for the other attributes: `Date birthDate`, `Character gender`, `String shortName` and `String email`.



Note: replace msgsCore with your package's if adapting the instructions to another CRUD.

TODO: hotkeys da listagem. findObjectById() está presente? Testar todas as hotkeys.







---

This is as far as the tutorial goes currently, but there's more to [JButler](https://github.com/dwws-ufes/jbutler). Hopefully in the future more steps of the tutorial are written, showing advanced CRUD filters, CRUD validation, the object converter, etc. 

The source code of the [Marvin](https://github.com/dwws-ufes/Marvin) project up to this step of the tutorial can be found here, in [JButler's repository](https://github.com/dwws-ufes/jbutler/tree/master/tutorial/Marvin-part04).