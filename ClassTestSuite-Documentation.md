## **Overview**
The ClassTestSuite is a test suite created using the JUnit frameworks for testing.


## Class-Level

The ClassTestSuite comprises the 5 main test classes, i.e. FlightTest, PassengerTest, LuggageSlipTest, LuggageManifestTest and LuggageManagementSystemTest. 

This test suite is called in the App.java class, which then executes the aforementioned tests. Bellow illustrates how the suite is called and executed:


```
 Result result = JUnitCore.runClasses(TestSuite.class);
```