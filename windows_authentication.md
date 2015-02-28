Windows Authentication (NTLM)
========

To enable Windows authentication add the following plug-ins to the product feature or product definition:  
* com.github.dblock.waffle.jna
* com.sun.jna
* com.sun.jna.platform
* com.google.guava

Then add ``com.github.dblock.waffle.jna`` plugin as a dependency to the bundle which registers ``RoutingServlet``, or another
bundle as you see fit, and register ``NegotiateSecurityFilter`` or its subclass:
```xml
   <extension
         point="org.eclipse.equinox.http.registry.filters">
      <filter
            alias="/ntlm"
            class="org.nasdanika.webtest.hub.app.SecurityFilter">
         <init-param
               name="waffle.servlet.spi.NegotiateSecurityFilterProvider/protocols"
               value="NTLM">
         </init-param>
      </filter>
   </extension>
```

See 
* [WebTest Hub](https://github.com/Nasdanika/webtest-hub) for an example of setting up Windows Authentication (NTLM)
* [Waffle](https://github.com/dblock/waffle) for servlet configuration details.