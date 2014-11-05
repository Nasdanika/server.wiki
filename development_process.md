Development Process
========

### Workspace set-up
#### Install Nasdanika Workspace Wizard and Security Policy Editor
![Install Nasdanika Workspace Wizard and Security Policy Editor](install-wizard-and-policy-editor.png)

#### Install Maven Integration For Eclipse from Eclipse Marketplace
![Install m2e](m2e-eclipse-marketplace.png)

#### Generate workspace projects
Select File > New > Nasdanika > Nasdanika Application Workspace and click Next.

![Workspace Wizard](application-workspace-wizard.png)

On the General Information page enter application name, group id, and version:
![General Information Page](wizard-general-information.png)

For example:
![General Information Filled Out](wizard-general-information-filled-out.png)

Then click Next and select application projects to be generated:
![Application Projects](wizard-projects.png)

Depending on your development pipeline setup you may generate all projects at once or only some of them, e.g.
only UI driver projects or only the tests project. If the tests project is generated with the application project, 
it is generated as a fragment to the application project. Otherwise it is generated as an Eclipse application.

If the application project is selected then there is one more page to configure application components:
![Application configuration](wizard-components.png)

Depending on the architecture and modularity of the system the application project may include all the components
or only some of them.

Click Finish. After some processing the wizard will generate application projects.

#### Install Tycho m2e connectors
After project generation pom.xml files may have error markers on them if Tycho M2E connectors have not been installed.
Open one of pom.xml files and click on the error message, then click on "Discover new m2e connectors":
![m2e errors](m2e-errors.png)

Install Tycho Configurator:
![tycho configurator](tycho-m2e-connectors-marketplace.png)

#### Configure and set the Target Platform 
The workspace wizard generates a target platform project and file. Open the target platform file and click "Set as
Target Platform" link in the editor.
 
Sometimes, the platform fails to resolve. If you see error messages in the locations section, click on the location,
then click the Edit button, select features, depending on workspace configuration, and click OK.

![Edit target](edit-target.png)  

Select:
* CDO Runtime Bundles - if the application uses CDO.
* Nasdanika HTML/Bootstrap UI Builder - if the application uses [Nasdanika HTML](html) to build UI.
* Nasdanika Jetty Server Feature - if the application has HTTP interface, e.g. it registers RoutingServlet and has Web content.
* Nasdanika WebTest - if the application features UI tests and UI driver classes. 

Also [Examples](https://github.com/Nasdanika/examples) and [Examples Bank UI Driver](https://github.com/Nasdanika/examples-bank-ui-driver) can be used as
a reference or a template for workspace setup.

#### Plug-in projects
![workspace projects](workspace-projects.png)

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
Use the aggregator project/pom.xml to build the workspace with [Maven](http://maven.apache.org/) and [Tycho](https://www.eclipse.org/tycho/).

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