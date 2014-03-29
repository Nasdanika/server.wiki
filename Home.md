This repository contains Nasdanika open source components, mostly focused around [OSGi/Equinox](http://en.wikipedia.org/wiki/Equinox_OSGi), and [EMF/CDO](http://www.eclipse.org/cdo/)

* **[org.nasdanika.web](../tree/master/org.nasdanika.web)** is a web framework which operates with the concept of routes which can be bound to URL's and object-relative URL's. More information is available at [Web Routing Framework wiki page](http://www.nasdanika.com/wiki/doku.php?id=products:osgi:web:routing).
* **[org.nasdanika.transaction](../tree/master/org.nasdanika.transaction)** contains a component which exposes javax.transaction.TransactionManager and javax.transaction.UserTransaction interfaces. This component uses [Atomikos TransactionsEssentials](http://www.atomikos.com/Main/TransactionsEssentials), which is not included - download it from the vendor web site and put transactions-osgi-x.x.x.jar to the lib folder (create it).

### CDO Bundles
Nasdanika CDO bundles allow to declaratively assemble CDO server applications and to enroll CDO transactions into distributed JTA XA transactions.

* **[[org.nasdanika.cdo]]** bundle provides OSGi components for CDO repositories, servers, and repository initializers to register packages and load initial data.
* **[[org.nasdanika.cdo.h2]]** bundle contains a repository provider component for H2.
* **[[org.nasdanika.cdo.xa]]** enables CDO XA transactions to participate in JTA XA transactions.