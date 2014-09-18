CDO Security
====

Model and helper classes for protecting access to repository objects at the application level.

![CDO Security Class Diagram](cdo.security_class_diagram.png)

## Protection domain
Root application classes shall implement this interface. E.g. in [Examples](http://www.nasdanika.org/examples/apidocs/) [SystemOfRecords](http://www.nasdanika.org/examples/apidocs/org/nasdanika/examples/bank/SystemOfRecords.html)
implements ``ProtectionDomain<LoginPasswordCredentials>``. Protection domain contains actions, but doesn't directly contain users and groups. There might be different
types of users stored in different parts of the model. E.g. the Examples there are two types of users - Guest and Customer. Groups can be
organized in application-specific manner, e.g. nested or contained in model elements other than the element implementing protection domain 
(for example Organization might be the root element/protection domain and groups might be contained in Organization Units).

* Operations
  * ``authenticate()`` - Authenticates credentials and returns an instance of user or null if authentication is successful.
  * ``clearPermissions()`` - Removes permissions associated with a particular object from the model. Call this method to avoid dangling references.
  * ``getAllUsers()`` - This method is used to iterate over users in the default implementation of  ``authenticate()`` method. In case of 
  large number of users this ``authenticate()`` may be overridden to do indexed search.
* References
  * ``unauthenticatedPrincipal`` - All security checks are performed against a principal. If a system user hasn't authenticated yet then unauthenticatedPrincipal is
  used for security checks. In Examples Guest is unauthenticated principal - it has its [home page](http://www.nasdanika.org/examples/test-report/screenshots/screenshot_-6wqb06_AFTER.png) with sign-in and sign-up functionality and
  a list of bank products.
  * ``superUsersGroup`` - Members of this group have all permissions in the system.
  * ``everyoneGroup`` - Any authenticated principal is an implicit member of this group.
  
  ## Action
  
  
  ## Permission
  
  ## Principal   