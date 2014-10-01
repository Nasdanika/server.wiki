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
  * ``getAllUsers()`` - Returns all users in the protection domain.
* References
  * ``unauthenticatedPrincipal`` - All security checks are performed against a principal. If a system user hasn't authenticated yet then unauthenticatedPrincipal is
  used for security checks. In Examples Guest is unauthenticated principal - it has its [home page](http://www.nasdanika.org/examples/test-report/screenshots/screenshot_-6wqb06_AFTER.png) with sign-in and sign-up functionality and
  a list of bank products.
  * ``superUsersGroup`` - Members of this group have all permissions in the system.
  * ``everyoneGroup`` - Any authenticated principal is an implicit member of this group.
    
  ## Principal
  Principal is an entity which can be authorized by the system to perform actions in the system, in particular on repository elements.
  
  ### User
  User is a principal which can be authenticated by the system using credentials.
  
  ### Group
  Groups allow to assign permissions to group members in one operation. 
  
  ## Action
  Action can be granted (allowed) or denied to a principal through a permission. 
  
  Actions can be scoped to particular classes (and their subclasses) and namespaces
  with ``targetClass`` and ``targetNamespaceURI`` attributes. 
  
  Actions can be associated with each other by implies/impliedBy relationship, e.g. ``read`` action may be implied by ``update`` action.
  An action can be grantable or not. Only grantable actions can be associated with permissions. In combination with implies/impledBy
  relationship it allows to have a fine-grained set of actions for authorizing access at code level (e.g. ``invoke`` on a particular operation)
  and group such actions together into coarse-grained grantable actions (roles). This approach makes the code independent of 
  higher level security concerns. I.e. there is no ``isUserInRole()`` method and actions may be moved between roles without having to
  change code, e.g. in one deployment of the system action ``sendMessageToEveryOne`` may be implied by ``Administrator`` role (grantable action)
  and in another by ``Power User`` role.
  
  Actions can be defined in a scope of one class, but govern access to objects contained by instances of this class. E.g. an action 
  defined for ``Customer`` may govern access to customer's accounts. It is done by using ``pathPatterns``. During permission checks AuthorizationHelper
  traverses target objects containment and builds a path. E.g. if ``Account`` is contained in ``Customer.accounts`` reference then action
  path checked at Account level would be ``/``, and at the Customer level it would be ``/accounts``. Action path is matched against 
  pathPatterns. If pathPatterns collection is empty it defaults to a singleton collection containing ``/``, i.e. it applies to its permission target.
  
  Actions can have a condition and properties used in condition evaluation. Condition is a JavaScript code. Action matches if its condition evaluates to
  true (or if it is empty). Condition code accesses the action properties through ``actionProperties`` variable, the target
  object through ``target`` variable. It also has access to environment variables passed to ``WebContext.authorize()`` method. 
  
  An example of use of conditional action - Action ``transfer`` on an account can be made conditional depending on on the transfer 
  amount and ``transfer`` actions with different thresholds can be granted to different principals.  
  
  ## ActionContainer
  
  ## Permission
  
  ## LoginPasswordProtectionDomain
  
  ## LoginPasswordHashUser
  
  
  ## AuthorizationHelper   