HTML
====

[Nasdanika HTML](https://github.com/Nasdanika/server/tree/master/org.nasdanika.html) provides [Java API](http://www.nasdanika.org/server/apidocs/org/nasdanika/html/package-summary.html) for building HTML and 
[Bootstrap](http://getbootstrap.com/) markup and single page Web applications. 

An overview of the library concepts is available in this presentation - [Nasdanika HTML presentation](http://www.slideshare.net/slideshow/embed_code/34274148). 
Some code snippets in the presentation may be outdated. For up-to date information refer to [JavaDoc](http://www.nasdanika.org/server/apidocs/org/nasdanika/html/package-summary.html)
and sources which utilize the library:

Code | Description | Output
-----|-------------|---------
[AppRoute.java](https://github.com/Nasdanika/examples/blob/master/org.nasdanika.examples.bank.app/src/org/nasdanika/examples/bank/app/AppRoute.java#L41) | A route to test HTML generation. | [Snapshot](http://www.nasdanika.org/examples/test-report/screenshots/screenshot_-vfdnmm_AFTER.png)
[GuestImpl.home()](https://github.com/Nasdanika/examples/blob/master/org.nasdanika.examples.bank/src/org/nasdanika/examples/bank/impl/GuestImpl.java#L178) | Generates guest single page web application and home page. | [Snapshot](http://www.nasdanika.org/examples/test-report/screenshots/screenshot_-6wqb06_AFTER.png)
[CustomerImpl.home()](https://github.com/Nasdanika/examples/blob/master/org.nasdanika.examples.bank/src/org/nasdanika/examples/bank/impl/CustomerImpl.java#L238) | Generates authenticated customer single page web application and home page. | [Snapshot](http://www.nasdanika.org/examples/test-report/screenshots/screenshot_u2t189_AFTER_3.png)
[ReportGenerator](https://github.com/Nasdanika/server/blob/master/org.nasdanika.webtest/src/org/nasdanika/webtest/ReportGenerator.java#L115) | Generates WebTest report. | [WebTest report](http://www.nasdanika.org/examples/test-report/#router/main/content/summary.html) 

In the first three examples [HTMLFactory](http://www.nasdanika.org/server/apidocs/org/nasdanika/html/HTMLFactory.html) is obtained by adapting context, it makes code independent on factory configuration.
ReportGenerator explicitly instantiates and configures [DefaultHTMLFactory](http://www.nasdanika.org/server/apidocs/org/nasdanika/html/impl/DefaultHTMLFactory.html).      