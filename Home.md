
Nasdanika Foundation Server
========

Nasdanika Foundation Server (NFS) is a collection of OSGi/Equinox bundles providing a full stack for building Java Web applications
which operate on domain models residing in [CDO](https://www.eclipse.org/cdo/) repositories. NFS allows to quickly build Web applications by
leveraging orthogonal persistence provided by CDO, ECORE model metadata, and Java annotations.   

## Why?
With so many different web application stacks and frameworks out there one may wonder "Why yet another one?". The answer is in the priorities
of architectural qualities. NFS priority is speed of delivery both initial and continuous, modifiability, ease of consumption and integration
with external systems. 

* The speed of initial delivery is achieved by the use of a wizard to generate a collection of projects ready for Maven/Tycho build and 
by use of modeling/generation and a model repository for persistence.
* Continuous delivery is achieved by building the generated Maven-ready projects with a build tool like Jenkins.
* Modifiability is addressed by the use of OSGi bundles and repositories, build-on-commit feature of build tools like Jenkins, and, 
in the near future, live updates with Equinox P2.
* Ease of consumption provided by Tycho generating binary packages for different operating systems and use of an embedded database (configurable). 
The installation process consists of download, unzipping, possibly adjusting config.ini, and starting ``eclipse.exe`` or ``eclipse`` executable.
* NFS is built on Java and OSGi and as such can use a wide spectrum of Java technologies and Java/OSGi componentry to integrate with external systems.
Integration between different systems built on NFS can be done in a variety of ways, including use of the Eclipse Communication Framework.   

The next "Why?" might be the "Why to prioritize these particular architectural qualities?". The short answer is "To simplify automation". 

### A longer answer
In the modern world most organizations use labor division and organize their activities into a set of interdependent processes which
include multiple participants - employees and third parties (customers, vendors), humans (employees, customers) and systems (internal systems, third-party B2B systems).
In the past such processes were manual, nowadays they are more and more automated, but the automation if far from being close to 100% in many
organizations. 

Each process can be associated with the following (partial) list of characteristics: 
* Volume - number of process executions during a specified period of time.
* Total cost of manual execution, which includes the execution itself, training, maintenance of process manuals, etc.
* Total cost of automated execution, which includes the execution per se, maintenance of hardware and software, electricity, etc.
* Cost of automation.
* Volatility and cost of change - how often the process changes and how much does it cost to change it.
* Variability and cost of variation - how the process varies between lines of business and/or regions/countries and how expensive it is to introduce a
new process flavor.

And for each process there is a surface in the multi-dimensional space of the above listed characteristics at which cost-effectiveness of manual
and automated process implementations are equal - the envelope of automation feasibility. Processes on one side of the surface get automated, while processes on the other remain manual or rudimentary automated.

For example, organization's operating processes, such as placing an order in and online store, have higher volume than management processes, 
such as selection of a new software component. Therefore, operating processes are typically more widely and deeply automated than management and
supporting processes.  
 
NFS' choice of priorities of architectural qualities has the goal of reducing the cost of automation and the cost and time of modification 
and variation in order to push the envelope to make automation feasible for more processes, especially workgroup and department level processes.       

## Documentation
* [Architecture](architecture)
* [Development Process](development_process)
* [Asynchronous processing](asynchronous_processing)
* [Tools](tools)
* [SCA](sca)
* Bundles
  * [CDO](cdo) - routes, converters, and object path resolvers for exposing CDO repository content over HTTP.
    * [H2](h2) - repository provider which uses [H2 database](http://www.h2database.com/html/main.html).
    * [JavaScript API](cdo.javascript.api) - this page describes JavaScript API generated for model elements by the routes from the CDO bundle.
    * [Form and model generators](cdo.form_and_model_generators) - helper classes which generate Bootstrap forms and AngularJS models from EClass and EOperation metadata and annotations.    
    * [Security](cdo.security) - model and helper classes for protecting access to repository objects at the application level.
    * xa
  * [Core](core) - foundation classes used by other bundles.
  * [Function](function) - API for functional programming, asynchronous/persistent function invocations, and orchestration of long-running asynchronous service interactions.
  * [HTML](html) - Java API for constructing HTML, including [Bootstrap](http://getbootstrap.com/) UI elements and single-page Web applications.
  * transaction 
  * [Web](web) - classes, interfaces and extensions for exposing application functionality over HTTP.
  * [WebTest](webtest) - a Web UI automated testing and documentation generation framework built on [Selenium WebDriver](http://www.seleniumhq.org/projects/webdriver/) and [JUnit](http://junit.org/). Take a look at a [sample report](http://www.nasdanika.org/examples/test-report/).
* [Windows authentication](windows_authentication)
* [Install as Windows Service](windows_service)
* [Connecting to the repository from Eclipse and Web UI](dual_connection)

## Resources
* p2 repository - ``http://www.nasdanika.org/server/repository``
* [API Docs](http://www.nasdanika.org/server/apidocs)
* [Archived repository](http://www.nasdanika.org/server/org.nasdanika.repository-0.1.0-SNAPSHOT.zip)
* Product binaries:
  * [Windows 64](http://www.nasdanika.org/examples/products/org.nasdanika.server-win32.win32.x86_64.zip)
  * [Linux x86 64](http://www.nasdanika.org/examples/products/org.nasdanika.server-linux.gtk.x86_64.zip)
* [Foundation Server presentation](http://www.slideshare.net/PavelVlasov2/nasdanika-foundation-server)
