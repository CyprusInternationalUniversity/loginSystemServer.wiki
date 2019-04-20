# LoopBack core concepts
> An introduction to the most important concepts needed to understand LoopBack.

* Models
   - Built-in models
   - Custom models
   - Model relations
   - Model create, retrieve, update, and delete operations
* Application logic
   - Middleware phases
* Data sources and connectors
* LoopBack components

# Application logic
You can add custom application logic in several ways; you can:

* [Add application logic to models ](https://loopback.io/doc/en/lb3/Adding-logic-to-models.html) through [ remote methods](https://loopback.io/doc/en/lb3/Remote-methods.html) (custom REST endpoints),[ remote hooks](https://loopback.io/doc/en/lb3/Remote-hooks.html) that are triggered by remote methods, and [operation hooks](https://loopback.io/doc/en/lb3/Operation-hooks.html) that are triggered by model create, retrieve, update, and delete methods.
* Add boot scripts that run when the application starts.
* Define custom [ middleware](https://loopback.io/doc/en/lb3/Defining-middleware.html), similar to Express middleware.
You can add code to[ validate data](https://loopback.io/doc/en/lb3/Validating-model-data.html)before saving it to the model and back-end data store.

Middleware phases
Middleware refers to functions executed when HTTP requests are made to REST endpoints. Since LoopBack is based on [ Express](http://expressjs.com/), LoopBack middleware is the same as [Express middleware](http://expressjs.com/en/guide/using-middleware.html). However, LoopBack adds the concept of phases, to clearly define the order in which middleware is called. Using phases helps to avoid ordering issues that can occur with standard Express middleware.

See [Defining middleware ](https://loopback.io/doc/en/lb3/Defining-middleware.html) for more information

