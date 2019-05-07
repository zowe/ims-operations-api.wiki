The test cases are located in the **src/test/java** folder. The **zowe.mc.tests** packages contains the individual JUnit tests. The **MCSuiteTest.java** class is the test suite. Simply right click the test you want to run and select **Run As -> JUnit Test**. 

![test case image](https://github.com/imsdev/ims-operations-api/blob/master/wiki/testcases.png)

All test cases use the JUnit 5 test runner except for the MCSuiteTest.java class. Because JUnit 5 does not currently support test suites, MCSuiteTest.java uses the JUnit 4 test runner.

The IMS Connect connection information is located in the **TestProperties.java** class. Change the variables in this class to your IMS Connect configuration. 

![test properties](https://github.com/imsdev/ims-operations-api/blob/master/wiki/testproperties.png)

