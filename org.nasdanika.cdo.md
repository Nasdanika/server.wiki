This bundle provides the following classes and interfaces:
* _**CDOSessionInitializer**_ - components which implement this interface are used by session provider components to initialize CDO sessions, e.g. register packages and load initial data, if the underlying repository is empty.
* **CDOSessionProviderComponent** - an OSGi component which connects to a CDO Server/repository and exposes CDOSessionProvider interface. This component may connect to a repository over TCP or JVM transports. It can be configured to use zero or more session initializers.
* **CDOSessionProviderServerComponent** - is a combination of **CDOSessionProviderComponent** and **ServerComponent** with the server component activated before the session provider component and deactivated after. 
* _**RepositoryProvider**_ interface shall be implemented by components which provide repositories for the **ServerComponent**
* **ServerComponent** exposes one or more CDO repositories over JVM or TCP transports.