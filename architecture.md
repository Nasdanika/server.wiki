
Architecture
========

![Architecture](Architecture.png)

## Logical
A system built on Nasdanika Foundation Server (NFS) contains a bundle (plug-in) which registers [RoutingServlet](web#concepts) and bundles which provide
routes either through extensions or services. If there is more than one routing servlet in the system, then routes shall be exposed through services
and service filters shall be used to bind routes to routing servlets.

Route-providing components/bundles may use services and extensions provided by other components/bundles to perform their operations, 
e.g. CDO server components. Repository elements can also expose routes. Components/bundles can access repository elements and vice versa.

An NFS system can be thought as a [PaaS](http://en.wikipedia.org/wiki/Platform_as_a_service) cloud for bundles/components and repository
elements with bundles/components/elements being micro-applications exposing their functionality to the outside world through routes. Such an system
can function as a multi-tenant [SaaS](http://en.wikipedia.org/wiki/Software_as_a_service) platform in which a new application is provisioned by
creating and configuring a new repository element and granting users access to it.

CDO server components use CDO repository components for storing models and CDOSessionInitializer components for registering packages, 
provided by model bundles, and performing other repository initializations, e.g. populating it with initial models.

The diagram below shows logical architecture of the [Examples Bank Application](https://github.com/Nasdanika/examples):

![bank_architecture](bank_architecture.png)

## Physical
Components in the system are packaged into one or more Eclipse products. Eclipse products can contain native launchers and be bundled with a JRE. 
It makes them self-contained units which can be easily installed into target execution environments - servers, cloud, or even [Raspberry Pi](http://eclipsesource.com/blogs/2013/05/02/java-equinox-and-eclipsert-on-the-raspberry-pi/) and 
a [smart bulb](https://wiki.eclipse.org/Zoodiscovery).

Sections below describe several packaging options. 

### Single product
#### Embedded database
With this option the repository database, CDO server, and other system components reside in the same product and the same JVM at runtime.
#### External database
In this case the CDO repository component is configured to connect to an external database, which results in two processing nodes at 
runtime - the server and the database, which can run on different machines.

### Two products
With this options the CDO Server and CDO Repository components can be packaged into one product, and the rest of the components into another. 
The server can use either embedded or external database. 

### Multiple products
If the system uses multiple CDO Server components, each of them can reside in its own product. Other components can be packaged into multiple products
and communicate with each other using [Eclipse Communication Framework](https://www.eclipse.org/ecf/) or other means.

## Configuration Management
Bundles' source code can be stored in one or more source repositories. Bundles can be grouped into features. Automated ([Tycho](https://www.eclipse.org/tycho/)/[Jenkins](http://jenkins-ci.org/))
or manual (Eclipse IDE) build process stores bundles to [P2](https://www.eclipse.org/equinox/p2/) or [Nexus](http://www.sonatype.com/nexus) repositories, from which they can be used to develop 
and build other bundles, and to package them into products, which also can be stored in Nexus repositories or published to web servers for further 
deployment to execution environments.
 
The diagram below depicts some relationships between bundles, products, and repositories:
 
![Configuration Management](configuration_management.png)
 
Bundle dependencies, components, services, extension points and extensions, and bundle and product versions are not shown for the sake of brevity.

### Sample scenario
In a global organization one team may be producing domain models containing core domain classes, e.g. Customer/Account/Transaction, another team may
be extending the core models to produce line-of-business specific classes, e.g. CreditCardAccount, and yet another team may extend CreditCardAccount
and add regional/country specifics. Each team would produce releases of bundles at their own pace and publish them to intranet repositories. The downstream team would
take a particular version of the upstream bundle to build an extension bundle based on it. Lowest level bundles would define factory extensions to
instantiate domain objects. Using this approach products for different lines of business/regions/countries can be declaratively assembled by specifying
which bundles/features to include into the product.  

 
