## **Overview**
The LuggageManifestTest class is a test class for the LuggageManifest class, using the JUnit frameworks for testing.


## Class-Level

* The LuggageManifestTest class is called via the Test Suite Class Test Suite and therefore requires no individual instance for the required functionality. The below code showcases how the LuggageManifestTest class is referenced and utilized:
```
@RunWith(Suite.class)
@Suite.SuiteClasses({
      LuggageManagementSystemTest.class,
      PassengerTest.class,
      LuggageSlipTest.class,
      LuggageManifestTest.class,
      FlightTest.class
})
```

* This class is used with the Template design pattern as a subclass of the TestTemplate class.
* The main methods implemented are as follows:

   * `testSlips()`

   * `testCreateLuggageManifest()`

   * `testAddLuggage()`

   * `testGetExcessLuggageCost()`

   * `testGetExcessLuggageCostByPassenger()`

   * `testToString()`


These methods are used to test method & attribute naming conventions and types, behaviour and functionality of methods, expected abstractions and inheritance hierarchies of the student's submitted LuggageManifest.java file.


## Method-Level 
**Methods**

No change is made to the Automated Judge System or the student submission file. There is no returned object nor any accepted parameters, however, the use of inherited attributes from the parent class, TestTemplate is used to track its grading, i.e. 
   * `boolean passed` is used to indicate whether a particular test condition is true and therefore the designated mark should be awarded.
   * `Class<?> testClass` is used to set the class type to LuggageManifest to indicate the LuggageManifest class is being tested.

  A `Feedback` object is created reflecting the appropriate feedback response and mark to be displayed from the test result.

* `@Before public void init()`:

***

* `@Test public void testSlips()`: This method is used to test the use of proper naming convention and type (ArrayList<LuggageSlip>) of the `slips` field in the student LuggageManifest class.  


***

* `@Test public void testCreateLuggageManifest()`:
* `@Test public void testAddLuggage()`:
* `@Test public void testGetExcessLuggageCost()`: 
* `@Test public void testGetExcessLuggageCostByPassenger()`:
* `@Test public void testToString()`: 


## Field-Level
**Fields**
* `private LuggageManifest luggageManifest1`: 
