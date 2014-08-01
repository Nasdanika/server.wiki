WebTest
===

Nasdanika WebTest a Web UI automated testing and documentation generation framework built on [Selenium WebDriver](http://www.seleniumhq.org/projects/webdriver/) and [JUnit](http://junit.org/).

The framework provides JUnit test runner class and test suite runner classes which generate an [HTML report](http://www.nasdanika.org/examples/test-report/) with detailed screenshots after test/suite execution. Screenshots are collected transparently by intercepting invocations of test, actor, and page methods.  

The framework encourages separation of actor/page specification and implementation. Such separation enables parallelelization of development of tests and actor/page implementations. It also allows to write page/actor implementation-independent tests and run them against different implementations. 

The framework also provides several annotations which allow to customize test execution and report generation.  

## Concepts

Reference to Selenium page object wiki

## Usage scenarios

### Single application



### Software product lines

Consistent experience through reuse. 

Parallel development of tests/actor libs and page implementations against page specs.

Multiple page and actor libraries, independence of tests from implementations - services/extensions

### Integration
If WebServices/RESTful are not available - share you actor/page libs with your partners. 