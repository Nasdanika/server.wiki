Development Process
========

### Set up
[Examples](https://github.com/Nasdanika/examples) and [Examples Bank UI Driver](https://github.com/Nasdanika/examples-bank-ui-driver) can be used as
a reference or a template for workspace setup.

#### Plug-in projects
* Model - one or more EMF projects which contains domain models and generated code, e.g. [org.nasdanika.examples.bank](https://github.com/Nasdanika/examples/tree/master/org.nasdanika.examples.bank) is a model plug-in. 
* Application - a plug-in which defines RoutingServlet extension and also can contain other extensions and component definitions, e.g. [org.nasdanika.examples.bank.app](https://github.com/Nasdanika/examples/tree/master/org.nasdanika.examples.bank.app).
The examples application contains definitions of the credit cards OSGi components, although these definitions could have been hosted by a different plug-in. Also, the session initializer could have been hosted by a different plug-in, e.g. co-located with the
model. 
* Automated acceptance testing 
  * UI driver (see Examples Bank UI Driver above and [WebTest](webtest)). In the Examples Bank UI Driver specifications and implementations are stored
  in the same repository. However, it is not a requirement and in a general case there may be multiple page and actor implementations for the same specification
  residing in their own repositories and having their own release cycles. Also the specification may span multiple bundles.
    * Specifications  
      * Actor, e.g. [org.nasdanika.examples.bank.ui.driver.actors](https://github.com/Nasdanika/examples-bank-ui-driver/tree/master/org.nasdanika.examples.bank.ui.driver.actors)
      * Page, e.g. [org.nasdanika.examples.bank.ui.driver.pages](https://github.com/Nasdanika/examples-bank-ui-driver/tree/master/org.nasdanika.examples.bank.ui.driver.pages)
    * Implementations
      * Actor, e.g. [org.nasdanika.examples.bank.ui.driver.actors.impl](https://github.com/Nasdanika/examples-bank-ui-driver/tree/master/org.nasdanika.examples.bank.ui.driver.actors.impl)
      * Page, e.g. [org.nasdanika.examples.bank.ui.driver.pages.impl](https://github.com/Nasdanika/examples-bank-ui-driver/tree/master/org.nasdanika.examples.bank.ui.driver.pages.impl)
  * Test - fragment or plug-in, launch configuration. See [org.nasdanika.examples.bank.app.tests](https://github.com/Nasdanika/examples/tree/master/org.nasdanika.examples.bank.app.tests) 
* Feature - grouping of application or UI Driver plug-ins, see [org.nasdanika.examples.feature](https://github.com/Nasdanika/examples/tree/master/org.nasdanika.examples.feature) and [org.nasdanika.examples.bank.ui.driver.feature](https://github.com/Nasdanika/examples-bank-ui-driver/tree/master/org.nasdanika.examples.bank.ui.driver.feature)
* Parent - contains parent POM, see [org.nasdanika.examples.parent](https://github.com/Nasdanika/examples/tree/master/org.nasdanika.examples.parent) and [org.nasdanika.examples.bank.ui.driver.parent](https://github.com/Nasdanika/examples-bank-ui-driver/tree/master/org.nasdanika.examples.bank.ui.driver.parent) 
* Target platform - target platform definition, see [org.nasdanika.examples.target](https://github.com/Nasdanika/examples/tree/master/org.nasdanika.examples.target). Set as the target platform in Eclipse.
* Repository - product(s) definition(s), see [org.nasdanika.examples.repository](https://github.com/Nasdanika/examples/tree/master/org.nasdanika.examples.repository) and [org.nasdanika.examples.bank.ui.driver.repository](https://github.com/Nasdanika/examples-bank-ui-driver/tree/master/org.nasdanika.examples.bank.ui.driver.repository) 

#### Aggregator
Aggregator POM lists modules to be built, see [Examples aggregator](https://github.com/Nasdanika/examples/blob/master/pom.xml) and [UI Driver Aggregator](https://github.com/Nasdanika/examples-bank-ui-driver/blob/master/pom.xml)

#### Security Policy Editor
Install Nasdanika CDO Security editor to edit security policy files.

#### CI job
It is recommended to store sources in a version control system and set up a Continuous Integration job or multiple jobs (say, build the UI Driver and then the application), e.g. using [Jenkins](http://jenkins-ci.org/).

### Increment
This section lists possible increment steps. Not all of them might be required or executed in the sequence in which they are listed, and some of them
may be performed in parallel - e.g. modification of actor/page/test methods and implementation of new functionality in the model. 
* Define acceptance tests for the increment, leave them empty - they will be marked as Pending in reports.
* Modify actor and page specifications.
* Implement acceptance tests in terms of specifications, annotate them as Pending until implementations are ready.
* Modify existing models or add new model plug-ins.
* Generate model classes.
* Modify generated classes if required, e.g. add route methods.
* Create/modify default security policy model.
* Add helper/service plug-ins.
* Modify actor and page implementations, remove Pending annotations from tests  
* Build the product, tests will be executed as part of the build.

![Increment](increment.png)