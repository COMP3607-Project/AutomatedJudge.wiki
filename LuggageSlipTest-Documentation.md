## **Overview**
The LuggageSlipTest class is a test class for the Passenger class, using the JUnit frameworks for testing.


## Class-Level

* The LuggageSlipTest class is called via the Test Suite Class Test Suite and therefore requires no individual instance for the required functionality. The below code showcases how the LuggageSlip class is referenced and utilized:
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

   * `testPassengerField()`

   * `luggageSlipIDCounterField()`

   * `luggageSlipIDField()`

   * `labelField()`

   * `hasOwnerTest()`

   * `testConstructor()`

   * `testOverloadedConstructor()`

   * `testToString()`


These methods are used to test method & attribute naming conventions and types, behaviour and functionality of methods, expected abstractions and inheritance hierarchies of the student's submitted LuggageSlip.java file.


## Method-Level 
**Methods**
* `public LuggageSlipTest()`: The LuggageSlipTest constructor create objects passenger of type Passenger, flight of type Flight and luggageSlip and luggageSlip1 of type LuggageSlip for use in the testing of the LuggageSlip class. 

  The `Class<?> testClass` attribute is initialized to `LuggageSlip.class`, indicating that the class currently being tested is the 
LuggageSlip class. The `String className` attribute is initialized to "LuggageSlip", indicating to the created Feedback objects that the feedback belongs to the Passenger class.

***

* `@Before public void init()`:

***

* `@Test public void testPassengerField()`: This method is used to test the use of proper naming convention and type (Passenger) of the `owner` field in the student LuggageSlip class.  
No change is made to the Automated Judge System or the student submission file. There is no returned object nor any accepted parameters, however, the use of inherited attributes from the parent class, TestTemplate is used to track its grading, i.e. 
   * `boolean passed` is used to indicate whether a particular test condition is true and therefore the designated mark should be awarded.
   * `Class<?> testClass` is used to set the class type to LuggageSlip to indicate the LuggageSlip class is being tested.

  A `Feedback` object is created reflecting the appropriate feedback response and mark to be displayed from the test result.

***

* `@Test public void luggageSlipIDCounterField()`: This method is used to test the use of proper naming convention and type (int) of the `luggageSlipIDCounter` field in the student LuggageSlip class.  
No change is made to the Automated Judge System or the student submission file. There is no returned object nor any accepted parameters, however, the use of inherited attributes from the parent class, TestTemplate is used to track its grading, i.e. 
   * `boolean passed` is used to indicate whether a particular test condition is true and therefore the designated mark should be awarded.
   * `Class<?> testClass` is used to set the class type to LuggageSlip to indicate the LuggageSlip class is being tested.

  A `Feedback` object is created reflecting the appropriate feedback response and mark to be displayed from the test result.

***

* `@Test public void luggageSlipIDField()`: This method is used to test the use of proper naming convention and type (String) of the `luggageSlipID` field in the student LuggageSlip class.  
No change is made to the Automated Judge System or the student submission file. There is no returned object nor any accepted parameters, however, the use of inherited attributes from the parent class, TestTemplate is used to track its grading, i.e. 
   * `boolean passed` is used to indicate whether a particular test condition is true and therefore the designated mark should be awarded.
   * `Class<?> testClass` is used to set the class type to LuggageSlip to indicate the LuggageSlip class is being tested.

  A `Feedback` object is created reflecting the appropriate feedback response and mark to be displayed from the test result.

***

* `@Test public void labelField()`: This method is used to test the use of proper naming convention and type (String) of the `label` field in the student LuggageSlip class.  
No change is made to the Automated Judge System or the student submission file. There is no returned object nor any accepted parameters, however, the use of inherited attributes from the parent class, TestTemplate is used to track its grading, i.e. 
   * `boolean passed` is used to indicate whether a particular test condition is true and therefore the designated mark should be awarded.
   * `Class<?> testClass` is used to set the class type to LuggageSlip to indicate the LuggageSlip class is being tested.

  A `Feedback` object is created reflecting the appropriate feedback response and mark to be displayed from the test result.

***

* `@Test public void testConstructor()`:
* `@Test public void testOverloadedConstructor()`:
* `@Test public void hasOwner()`: 
* `@Test public void testToString()`:
* `private void checkSet(Object expectedValue, Object thisClass)`: 

## Field-Level

**Fields**

* `private Flight flight`:


* `private LuggageSlip luggageSlip`: 


* `private LuggageSlip luggageSlip1`: 