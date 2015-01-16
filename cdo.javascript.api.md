CDO JavaScript API
========

The CDO bundle provides routes which generate JavaScript API to retrieve and modify model data. The API uses [RequireJS](http://requirejs.org/),
[Q](https://github.com/kriskowal/q), and [jQuery](http://jquery.com/).

Each model object is represented by a RequireJS module. Module's URL is model object's URL with ``.js`` extension, e.g. ``http://localhost:18080/router/transaction/elements/WebTestHub/L250.js``.
Model object's module exports a facade object with properties to access and modify object's attributes and references and functions to invoke object's operations.
JavaScript API generation for a model element (class, attribute, reference, or operation) can be suppressed by adding an annotation to the
model element with source  ``org.nasdanika.cdo:no-js``.

![no-js annotation](cdo.javascript.api.no-js.png)

Adding ``org.nasdanika.cdo:no-js`` suppresses API generation for all class features and operations, although a module for the class is still generated.

### Attributes
Model object attributes are generated in a facade as properties with getter and setter methods. The getter is generated if the context principal has ``read`` permission
for the attribute. The setter is generated if the attribute is changeable, and the context principal has ``write`` permission for the attribute.

### References
Model object references are generated in a facade as properties with getter and setter methods. The getter is generated if the context principal has ``read`` permission
for the reference. The setter is generated if the attribute is changeable, and the context principal has ``write`` permission for the reference.

#### Loading strategies
References can be loaded using 3 strategies - eager, lazy, and preload - and 2 sub-strategies - object or reference - for each strategy. Loading 
strategy for a reference is determined by the reference cardinality - one or many and can be customized using annotations.

##### Eager
###### Object
Eager object strategy is used if the reference is annotated with ``org.nasdanika.cdo:eager-obj``. 

![eager-obj](cdo.javascript.api.eager-obj.png)

With this loading strategy referenced elements are loaded before the referencing elements and reference getter returns either a facade for the 
referenced element if the reference cardinality is ``1``, or an array of facades for referenced elements if the reference cardinality is ``many``.

In the case of eager object circular references the getter may return a promise or some array elements may be promises. In this case use ``Q.when()`` to 
handle values and promises in a uniform way.

###### Reference
Eager reference strategy is used if the reference cardinality is ``1`` or if it is annotated with ``org.nasdanika.cdo:eager-ref``. 

With this loading strategy referenced elements paths are loaded with the module, but the elements are loaded on access. Property getter returns a promise of a facade if cardinality is ``1`` or
an array of functions returning promises of facades if cardinality is ``many``.

##### Lazy
###### Object
Lazy object strategy is used if the reference is annotated with ``org.nasdanika.cdo:lazy-obj``. 

With this loading strategy a list of referenced elements paths is loaded from the server on access. 
Referenced elements are loaded after the list of paths is loaded. The reference getter returns a promise for a referenced object facade if the reference cardinality is ``1``, 
or a promise for an array of facades of referenced elements if the reference cardinality is ``many``.

###### Reference
Lazy reference strategy is used if the reference cardinality is ``many`` or if it is annotated with ``org.nasdanika.cdo:lazy-ref``. 

With this loading strategy referenced elements paths are loaded on access and the elements are loaded on access. Property getter returns a promise of a facade if cardinality is ``1`` or
a promise of an an array of functions returning promises of facades if cardinality is ``many``.

##### Preload
###### Object
Preload object strategy is used if the reference is annotated with ``org.nasdanika.cdo:preload-obj``. 

This strategy is identical to lazy-obj. The only difference is that the module accesses reference's property before exporting the facade. 
Access of the property initiates asynchronous loading of referenced elements. This strategy can be used to improve application response time when
there is high probability that the reference will be accessed in one of next user interactions. For example, when account object is loaded there is
high probability that its ``currentStatement`` reference will be accessed and this reference can be configured as ``preload-obj``. 

###### Reference
Preload reference strategy is used if the reference is annotated with ``org.nasdanika.cdo:preload-ref``. 

This strategy is identical to lazy-ref. The only difference is that the module accesses reference's property before exporting the facade. 
Access of the property initiates asynchronous loading of the list of referenced elements paths. 

### Operations
TODO

### Custom facade definitions
Custom facade definitions can be added with ``org.nasdanika.cdo:facade-entries`` annotation. For each detail in the annotation a facade entry
is generated with the key and value taken from the annotation detail. The generation process iterates over supertypes and entries defined in
a subtype override entries defined in a supertype, which allow to implement client-side polymorphism.

### Example
```html
<html>
	<head>
		<title>Tests</title>
		<script src="/js/require.js"></script>
		<script>	
			require.config({
			    baseUrl: 'js',
			    paths: {
			        jquery: 'jquery-1.11.1.min'
			    }
			});
			require(["/router/transaction/elements/WebTestHub/L3.js"], function(hub) {
				var app = hub.applications[0]();
				console.log(app.name);
				app.testSessions.then(function (ts) {
					for (t in ts) {
						ts[t]().then(function (v) { console.log(v.title); }).done();						
					}
				}).done();
				
			});
		</script>
	</head>
	<body>
		Nothing.
	</body>
</html>
```

In this example ``L3`` model element is of type ``Hub`` with ``applications`` reference annotated with ``org.nasdanika.cdo:eager-obj``.
Application class has ``testSessions`` reference with cardinality ``many`` and default loading strategy ``lazy-ref``, i.e. its value is a promise
for an array of functions returning promises for test session facades.
