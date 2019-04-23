
# Data sources and connectors

![](https://loopback.io/images/9830484.png)

LoopBack generalizes backend services such as databases, REST APIs, SOAP web services, and storage services as data sources.

Data sources are backed by connectors that then communicate directly with the database or other back-end service. Applications don’t use connectors directly, rather they go through data sources using the  [ DataSource](https://apidocs.loopback.io/loopback-datasource-juggler/#datasource) and  [PersistedModel](http://apidocs.loopback.io/loopback/#persistedmodel) APIs.

For this project, we are going to use [mongodb](https://www.mongodb.com). Please read more about MongoDB from [MongoDB page](https://github.com/CyprusInternationalUniversity/loginSystemServer/wiki/MongoDB) using sidebar. 
