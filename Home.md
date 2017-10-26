
Nasdanika Foundation Server
========

Nasdanika Foundation Server (NFS) is a collection of OSGi/Equinox bundles providing a full stack for building Java Web applications
which operate on domain models residing in [CDO](https://www.eclipse.org/cdo/) repositories. NFS is a framework for
Domain-Driven Web development. It leverages orthogonal persistence provided by CDO, ECORE model metadata and annotations to
route HTTP requests to repository objects' operations and to dynamically generate JavaScript modules facading repository
objects. It also provides a documentation route which makes model documentation easily accessible through a web browser.   

NFS-based applications are built with Maven/Tycho and output of the build is an Eclipse product - executable and ready for deployment. 

Working on an NFS-based application developers stay focused on the domain instead of infrastructure plumbing - it reduces cognitive load and context switching, facilitates rapid experimentation and model evolution, and shortens the cycle between an idea and usable software. 

In NSF-based applications Web UI is associated with model elements instead of "traditional" way of data being associated with UI through query parameters or path elements. The difference is rather profound! The "traditional" way conceptually corresponds to functional programming - application is a bunch of functions to which data is passed as parameters. The NSF approach corresponds to object-oriented programming - model elements "own" web behavior. In particular it allows to build polymorphic user interfaces, e.g. checking and credit cards account may have the same URL which renders a list of transactions, but rendering might be different.  

## Value proposition

The value of the NFS is demonstrated through the __user stories__ of the __innovator persona__ 
[Pablo](persona_innovator_pablo) in which he uses NFS to help him to achieve his __goals__.

## Comparison with Spring MVC

Disclaimer - I have good enough understanding of Spring MVC, but in no way an expert.

| Criteria               | Spring MVC                  | Nasdanika Foundation Server |
|------------------------|-----------------------------|-----------------------------|
| Paradigm               | Functional - controllers are mapped to fixed URL's and get entity ID as a parameter. Similar to functional programming - ``function(argument)``. | Object-oriented - entities have base URL's. Controllers (routes) are matched to entities by type and are mapped "under" entity url's. Similar to Object-Oriented programming - ``object.method()``. |
| Number of Entity Types | Single-digits or low double digits serving a particular business function. E.g. Customer, Phone, Address. Typically limited use of polymorphism. | Double digits serving the entire application. E.g. the security model alone defines 17 types. Highly polymorpic. |
| Number of instances    | Focuses on serving large amounts of instances - millions of customers placing millions of orders - to a large number of clients. | Focuses on serving rich models to a relatively small number of clients (workgroups, intranet applications). Number of objects in thousands and low millions. |
| Repositories           | Repository per entity type, e.g. Customer repository. | Typically a single repository for Connected Data Object objects. It is possible to have multiple cross-referencing repositories. |
| Entities               | Contain only data, e.g. Customer first name. | Contain data and behavior - EOperations. | 
| Controllers            | POJO's identified by annotations or defined in xml files. | Java classes implementing Route interface registered as extensions or OSGi services. |
| Services               | POJO's identified by annotations or defined in xml files. | Model objects living in the repository and responsible for hosting behavior which doesn't naturally belong to domain objects. In the case of service objects their data is used as configuration. POJO's and OSGi services can also play a role of service. |
| Security               | Role-based.                                              | Action-based because it might be difficult to define a particular set of roles for an application with a large number of entity types. Similar to OS ACL's which are kept at a file/directory level - read, write, execute... Actions can be grouped (imply relationship) and granted to users or groups. Different model classes in the model can define different actions and groupings. |  

## Quick start

* Watch videos:
  * [Application Workspace Wizard](https://www.youtube.com/watch?v=Gg4CNgqoHR4)- 6 minutes.
  * [Create and document a model](http://www.youtube.com/watch?v=qfvr6HWo_Ok) - 11 minutes.
  * [Add web functionality by creating a route operation](http://www.youtube.com/watch?v=SdVgV-iE0Zs) - 10 minutes.
  * [Convert the application into a single page Bootstrap/Backbone router application with 3 route operations](http://www.youtube.com/watch?v=hwcMSwHS7Ew) - 11 minutes.
* Install Nasdanika Application Workspace Wizard:
  * Using Eclipse Marketplace Client.
  * By dragging this button <a href="http://marketplace.eclipse.org/marketplace-client-intro?mpc_install=2574883" class="drag" title="Drag to your running Eclipse workspace to install Nasdanika Application Workspace Wizard"><img src="https://marketplace.eclipse.org/sites/all/themes/solstice/_themes/solstice_marketplace/public/images/btn-install.png" alt="Drag to your running Eclipse workspace to install Nasdanika Application Workspace Wizard" /></a> to your running Eclipse workspace.
  * Or install from ``http://www.nasdanika.org/server/repository``.
* Optionally open Eclipse help and read the Wizard documentation describing how to generate application projects.
* Generate application projects.
* Start the application, open documentation in a web browser.
* Create models.
* Document models.
* Add web functionality by creating route operations.

[GitHub repository of the demo application used in the videos](https://github.com/Nasdanika/demo)   

## Documentation
The bulk of the documentation is available through the documentation route of a NFS-based application, or through the [Nasdanika Information Center](https://github.com/Nasdanika/information-center), which is a NFS-based application.

Online documentation:

* [Architecture](architecture)
* [WebTest](webtest) - a Web UI automated testing and documentation generation framework built on [Selenium WebDriver](http://www.seleniumhq.org/projects/webdriver/) and [JUnit](http://junit.org/). Take a look at a [sample report](http://www.nasdanika.org/examples/test-report/).
* [Server-side Java Development for Innovators](http://server-side-java-development-for-innovators.books.nasdanika.org) - online book, work in progress.

## Resources
* p2 repository - ``http://www.nasdanika.org/server/repository``
* [API Docs](http://www.nasdanika.org/server/apidocs)
* [Archived repository](http://www.nasdanika.org/server/org.nasdanika.repository-0.1.0-SNAPSHOT.zip)
* [Docker images](https://hub.docker.com/r/nasdanika/bank/) for the [Nasdanika Bank](https://github.com/Nasdanika/bank) application built on the NFS.
