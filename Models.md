The Basic model object Models are at the heart of LoopBack, and represent back-end data sources such as databases or other back end services (REST, SOAP, and so on). LoopBack models are JavaScript objects with both Node and REST APIs.

A key powerful feature of LoopBack is that when you define a model it automatically comes with a predefined REST API with a full set of create, read, update, and delete operations.  

The [Basic model object ](https://loopback.io/doc/en/lb3/Basic-model-object.html) has methods for adding [ hooks](https://loopback.io/doc/en/lb3/Operation-hooks.html) and for validating data. Other model objects all “inherit from” it. Models have an inheritance hierarchy, as shown at right: When you attach a model to a persistent data source it becomes a connected model with create, retrieve, update, and delete operations. LoopBack’s built-in models inherit from it.

![](https://loopback.io/images/9830550.png)

# Built-in models
Every LoopBack application has a set of predefined  [built-in models](https://loopback.io/doc/en/lb3/Using-built-in-models.html) such as User, Role, and Application, so you don’t have to create these common models from scratch.

# Custom models
You can [ define your own custom models](https://loopback.io/doc/en/lb3/Creating-models.html)specific to your application.  You can make your custom models[extend built-in models](https://loopback.io/doc/en/lb3/Extending-built-in-models.html) to build on the predefined functionality of [User](https://apidocs.loopback.io/loopback/#user),  [ Application](https://apidocs.loopback.io/loopback/#application), and other built-in models.

You can create LoopBack models in various ways, depending on what kind of data source the model is based on. You can create models:

* [With the LoopBack model generator.](https://loopback.io/doc/en/lb3/Using-the-model-generator.html)

* [From an existing relational database ](https://loopback.io/doc/en/lb3/Discovering-models-from-relational-databases.html) using model discovery. Then you can keep your model synchronized with the database using LoopBack’s [schema / model synchronization ](https://loopback.io/doc/en/lb3/Creating-a-database-schema-from-models.html) API.

* [By instance introspection](https://loopback.io/doc/en/lb3/Creating-models-from-unstructured-data.html) for free-form data in NoSQL databases or REST APIs.
All three of these methods create a[ Model definition JSON file ](https://loopback.io/doc/en/lb3/Model-definition-JSON-file.html) file that defines your model in LoopBack, by convention in a LoopBack project’s common/models directory; for example, common/models/account.json.

You can also create and customize models programmatically using the [ LoopBack API](http://apidocs.loopback.io/loopback/#loopback-createmodel), or by manually editing the [ model definition JSON file.](https://loopback.io/doc/en/lb3/Model-definition-JSON-file.html) In most cases, you shouldn’t need to use those techniques to create models, but you generally will use them to modify and customize models.
