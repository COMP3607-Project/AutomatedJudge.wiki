## **Overview**
The PassengerTest class is a test class for the Passenger class, using the JUnit frameworks for testing.


## Class-Level

* The PassengerTest class is called via the Test Suite Class Test Suite and therefore requires no individual instance for the required functionality. The below code showcases how the PassengerTest class is referenced and utilized:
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

   * `testPassportNumberField()`

   * `testFlightNoFIeld()`

   * `testfirstNameField()`

   * `testlastNameField()`

   * `testNumLuggageField()`

   * `testCabinClassField()`

   * `testConstructor()`

   * `assignRandomCabinCLassTest()`

   * `testToString()`


These methods are used to test method & attribute naming conventions and types, behaviour and functionality of 
methods, expected abstractions and inheritance hierarchies of the student's submitted Passenger.java file.


## Method-Level 
**Methods**
* `public PassengerTest()`: The PassengerTest constructor creates an object passenger of type Passenger for use in the testing of the Passenger class. 

The `Class<?> testClass` attribute is initialized to `Passenger.class`, indicating that the class currently being tested is the Passenger class. The `String className` attribute is initialized to "Passenger", indicating to the created Feedback objects that the feedback belongs to the Passenger class.

***

* `@Before public void init()`:


* `@Test public void testPassportNumberField()`: This method is used to test the use of proper naming convention and type (String) of the `passportNumber` field in the student Passenger class.  
No change is made to the Automated Judge System or the student submission file. There is no returned object nor any accepted parameters, however, the use of inherited attributes from the parent class, TestTemplate is used to track its grading, i.e. 
   * `boolean passed` is used to indicate whether a particular test condition is true and therefore the designated mark should be awarded.
   * `Class<?> testClass` is used to set the class type to Passenger to indicate the Passenger class is being tested.

  A `Feedback` object is created reflecting the appropriate feedback response and mark to be displayed from the test result.

***

* `@Test public void testFlightNoField()`: This method is used to test the use of proper naming convention and type (String) of the `flightNo` field in the student Passenger class.  
No change is made to the Automated Judge System or the student submission file. There is no returned object nor any accepted parameters, however, the use of inherited attributes from the parent class, TestTemplate is used to track its grading, i.e. 
   * `boolean passed` is used to indicate whether a particular test condition is true and therefore the designated mark should be awarded.
   * `Class<?> testClass` is used to set the class type to Passenger to indicate the Passenger class is being tested.

  A `Feedback` object is created reflecting the appropriate feedback response and mark to be displayed from the test result.
***

* `@Test public void testfirstNameField()`: This method is used to test the use of proper naming convention and type (String) of the `firstName` field in the student Passenger class.  
No change is made to the Automated Judge System or the student submission file. There is no returned object nor any accepted parameters, however, the use of inherited attributes from the parent class, TestTemplate is used to track its grading, i.e. 
   * `boolean passed` is used to indicate whether a particular test condition is true and therefore the designated mark should be awarded.
   * `Class<?> testClass` is used to set the class type to Passenger to indicate the Passenger class is being tested.

  A `Feedback` object is created reflecting the appropriate feedback response and mark to be displayed from the test result.
***

* `@Test public void testlastNameField()`: This method is used to test the use of proper naming convention and type (String) of the `lastName` field in the student Passenger class.  
No change is made to the Automated Judge System or the student submission file. There is no returned object nor any accepted parameters, however, the use of inherited attributes from the parent class, TestTemplate is used to track its grading, i.e. 
   * `boolean passed` is used to indicate whether a particular test condition is true and therefore the designated mark should be awarded.
   * `Class<?> testClass` is used to set the class type to Passenger to indicate the Passenger class is being tested.

  A `Feedback` object is created reflecting the appropriate feedback response and mark to be displayed from the test result.

***

* `@Test public void testNumLuggageField()`: This method is used to test the use of proper naming convention and type (int) of the `numLuggage` field in the student Passenger class.  
No change is made to the Automated Judge System or the student submission file. There is no returned object nor any accepted parameters, however, the use of inherited attributes from the parent class, TestTemplate is used to track its grading, i.e. 
   * `boolean passed` is used to indicate whether a particular test condition is true and therefore the designated mark should be awarded.
   * `Class<?> testClass` is used to set the class type to Passenger to indicate the Passenger class is being tested.

  A `Feedback` object is created reflecting the appropriate feedback response and mark to be displayed from the test result.

***

* `@Test public void testCabinClassField()`: This method is used to test the use of proper naming convention and type (char) of the `cabinClass` field in the student Passenger class.  
No change is made to the Automated Judge System or the student submission file. There is no returned object nor any accepted parameters, however, the use of inherited attributes from the parent class, TestTemplate is used to track its grading, i.e. 
   * `boolean passed` is used to indicate whether a particular test condition is true and therefore the designated mark should be awarded.
   * `Class<?> testClass` is used to set the class type to Passenger to indicate the Passenger class is being tested.

  A `Feedback` object is created reflecting the appropriate feedback response and mark to be displayed from the test result.

***

* `@Test public void testConstructor()`:
* `@Test public void assignRandomCabinCLassTest()`:
* `@Test public void testToString()`: 
* `private void checkRandom(String fieldName)`:
* `private void checkSet(Object expectedValue)`: 
