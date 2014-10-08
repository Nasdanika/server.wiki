
Nasdanika Foundation Server
========

Nasdanika Foundation Server is a collection of OSGi/Equinox bundles for building (web) applications which operate on domain 
models residing in [CDO](https://www.eclipse.org/cdo/) repositories.  

## Bundles
* [CDO](cdo) - routes, converters, and object path resolvers for exposing CDO repository content over HTTP.
  * boxing
  * flow
  * h2
  * [Security](cdo.security) - model and helper classes for protecting access to repository objects at the application level.
  * xa
* [Core](core) - foundation classes used by other bundles.
* [Function](function) - API for functional programming and asynchronous/persistent function invocations.
* [HTML](html) - Java API for constructing HTML, including [Bootstrap](http://getbootstrap.com/) UI elements and single-page Web applications.
* transaction 
* [Web](web) - classes, interfaces and extensions for exposing application functionality over HTTP.
* [WebTest](webtest) - a Web UI automated testing and documentation generation framework built on [Selenium WebDriver](http://www.seleniumhq.org/projects/webdriver/) and [JUnit](http://junit.org/). Take a look at a [sample report](http://www.nasdanika.org/examples/test-report/).

## Resources
* p2 repository - ``http://www.nasdanika.org/server/repository``
* [API Docs](http://www.nasdanika.org/server/apidocs)
* [Archived repository](http://www.nasdanika.org/server/org.nasdanika.repository-0.1.0-SNAPSHOT.zip)
* Product binaries:
  * [Windows 64](http://www.nasdanika.org/examples/products/org.nasdanika.server-win32.win32.x86_64.zip)
  * [Linux x86 64](http://www.nasdanika.org/examples/products/org.nasdanika.server-linux.gtk.x86_64.zip)
* [Foundation Server presentation](http://www.slideshare.net/PavelVlasov2/nasdanika-foundation-server)

 
## Development process
### Set up
#### Plug-in projects
* Model
* Application
* Actor spec
* Page spec
* Actor implementation
* Page implementation
* Test - fragment or plugin, launch config
* Feature
* Parent
* Target platform
* Repository - products

#### Aggregator
Aggregator POM - options.

#### Jenkins job

### Variability (variation points)
Logical - bundles, repositories, workspaces.
Physical - CDO Server in a different process, OSGi remote services. 
multiple repos
initializer co-located with a model
live deployments


### Increment
* Model
* Generate
* Actor and page spec
* Add route methods,
  * use HTML, 
  * loading resources and scripts
* Actor and page impls
* Build/test/report generator