Tests v4.x Guidelines
---

Testing the different types of modules as follows:

### Java

Standard Java modules should be tested by utilizing JUnit 4.0.

Sample can be found [here](https://github.com/eclipse/dirigible/blob/master/modules/database/database-sql/src/test/java/org/eclipse/dirigible/database/sql/test/CreateTableTest.java)

### Guice

Guice framework is used for dependency injection. The unit test which require such functionality should extend the [AbstractGuiceTest](https://github.com/eclipse/dirigible/blob/master/modules/commons/commons-test/src/main/java/org/eclipse/dirigible/core/test/AbstractGuiceTest.java).

Sample can be found [here](https://github.com/eclipse/dirigible/blob/master/modules/core/core-generation-javascript/src/test/java/test/org/eclipse/dirigible/core/generation/javascript/JavascriptGeneratorTest.java)

### Facades

Facades are Java based modules, so that along with the above guidance here could be added a dependency to the external service, if any.

Samples:
* Without dependency can be found [here](https://github.com/eclipse/dirigible/blob/master/api/api-facade/api-io/src/test/java/org/eclipse/dirigible/api/v3/io/FilesFacadeTest.java)
* With mocked service can be found [here]()
* With built-in service can be found [here](https://github.com/eclipse/dirigible/blob/master/modules/database/database-derby/src/test/java/org/eclipse/dirigible/database/api/metadata/test/DatabaseMetadataHelperTest.java)

### Javascript API

Testing Javascript APIs is the most complex one.

1. First there should be written the Javascript test like is shown [here](https://github.com/eclipse/dirigible/blob/master/api/api-facade/api-tests/src/main/resources/http/v4/request/getMethod.js)
1. Second the test should be added to [AbstractApiSuiteTest](https://github.com/eclipse/dirigible/blob/master/api/api-facade/api-tests/src/main/java/org/eclipse/dirigible/api/v3/test/AbstractApiSuiteTest.java)
1. If needed some of the method should be mocked as shown [here](https://github.com/eclipse/dirigible/blob/1764987326103436348d4d92d6d6680c516bcccb/api/api-facade/api-tests/src/main/java/org/eclipse/dirigible/api/v3/test/AbstractApiSuiteTest.java#L317)
1. Run test suite from one of the test classes extending the AbstractApiSuiteTest like [GraalVMApiSuiteTest](https://github.com/eclipse/dirigible/blob/master/modules/engines/engine-javascript-graalvm/src/test/java/org/eclipse/dirigible/engine/js/graalvm/service/GraalVMApiSuiteTest.java)

The whole process can be done separately like it is done [here](https://github.com/eclipse/dirigible/blob/master/modules/engines/engine-javascript-graalvm/src/test/java/org/eclipse/dirigible/engine/js/graalvm/service/GraalVMCustomTest.java)

