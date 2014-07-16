This repository contains Nasdanika open source components, mostly focused around [OSGi/Equinox](http://en.wikipedia.org/wiki/Equinox_OSGi), and [EMF/CDO](http://www.eclipse.org/cdo/)

* **[org.nasdanika.core](../tree/master/org.nasdanika.core)** is a framework for executing commands in a context, e.g. in CDO Transaction context, XA transaction context, HTTP request/response context or a mix of thereof.
* **[org.nasdanika.server](../tree/master/org.nasdanika.server)** contains a product definition for Nasdanika Foundation Server - a collection of Nasdanika bundles (excluding examples), their dependencies, and [Apache Felix Web Console](http://felix.apache.org/site/apache-felix-web-console.html). Binary distributions:
  * [Windows 64 bit](http://www.nasdanika.org/products/NasdanikaFoundationServer-20140330.zip)
* **[org.nasdanika.transaction](../tree/master/org.nasdanika.transaction)** contains a component which exposes javax.transaction.TransactionManager and javax.transaction.UserTransaction interfaces. This component uses [Atomikos TransactionsEssentials](http://www.atomikos.com/Main/TransactionsEssentials), which is not included - download it from the vendor web site and put transactions-osgi-x.x.x.jar to the lib folder (create it).
* **[org.nasdanika.web](../tree/master/org.nasdanika.web)** is a web framework which operates with the concept of routes which can be bound to URL's and object-relative URL's. More information is available at [Web Routing Framework wiki page](http://www.nasdanika.com/wiki/doku.php?id=products:osgi:web:routing).

### CDO Bundles
Nasdanika CDO bundles allow to declaratively assemble CDO server applications and to enroll CDO transactions into distributed JTA XA transactions.

* **[[org.nasdanika.cdo]]** bundle provides OSGi components for CDO repositories, servers, and repository initializers to register packages and load initial data.
* **[[org.nasdanika.cdo.h2]]** bundle contains a repository provider component for H2.
* **[[org.nasdanika.cdo.xa]]** enables CDO XA transactions to participate in JTA XA transactions.

![Components assembly](http://www.nasdanika.com/wiki/lib/exe/fetch.php?media=products:cdo:components.png)

### Examples
* **[org.nasdanika.examples.bank](../tree/master/org.nasdanika.examples.bank)** bundle contains a bank model which is used by the bank application. The model provides SystemOfRecord, Product, Customer, Account, Statement, Transaction and other classes.
* **[org.nasdanika.examples.bank.app](../tree/master/org.nasdanika.examples.bank.app)** is a sample banking web application built on Nasdanika CDO/Web components.

### TODO
