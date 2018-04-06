Persistence Layer
---

The core runtime components of Dirigible are using a home-grown simplified framework for persistence. It includes two modules without dependencies to any other internal or external module, which makes them reusable even in non-Dirigible context:

* [SQL Builders](https://github.com/eclipse/dirigible/tree/master/modules/database/database-sql)
* [Persistence](https://github.com/eclipse/dirigible/tree/master/modules/database/database-persistence)