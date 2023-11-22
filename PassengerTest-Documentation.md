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


These methods are used to test method & attribute naming conventions and types, behaviour and functionality of methods, expected abstractions and inheritance hierarchies of the student's submitted Passenger.java file.


## Method-Level 
**Methods**

The below methods are used to test the naming conventions and functionality of the student's submitted Passenger class. 
For each method there is no returned object nor any accepted parameters, however, the use of inherited attributes from the parent class, TestTemplate is used to track its grading, i.e. 
   * `boolean passed` is used to indicate whether a particular test condition is true and therefore the designated mark should be awarded.
   * `Class<?> testClass` is used to set the class type to Passenger to indicate the Passenger class is being tested.

Note: The inherited attribute `int passedTestMarks` is decremented for each test that fails, thereby determining the mark to be awarded for the "Passes JUnit Tests" section. 

A `Feedback` object is created at the end of each test, reflecting the appropriate feedback response and mark to be displayed from the test result.

***


* `public PassengerTest()`: The PassengerTest constructor creates an object passenger of type Passenger for use in the testing of the Passenger class. 

  The `Class<?> testClass` attribute is initialized to `Passenger.class`, indicating that the class currently being tested is the Passenger class. The `String className` attribute is initialized to "Passenger", indicating to the created Feedback objects that the feedback belongs to the Passenger class.

***

* `@Before public void init()`: This method reinitializes the requisite variables before each test annotated with `@Test`
```
response = "";
mark = 0;
declaredOnly = false;
passed = false;
field = null;
```

***

* `@Test public void testPassportNumberField()`: This method is used to test the use of proper naming convention and type (String) of the `passportNumber` field in the student Passenger class.  

***

* `@Test public void testFlightNoField()`: This method is used to test the use of proper naming convention and type (String) of the `flightNo` field in the student Passenger class.  

***

* `@Test public void testfirstNameField()`: This method is used to test the use of proper naming convention and type (String) of the `firstName` field in the student Passenger class.  

***

* `@Test public void testlastNameField()`: This method is used to test the use of proper naming convention and type (String) of the `lastName` field in the student Passenger class.  

***

* `@Test public void testNumLuggageField()`: This method is used to test the use of proper naming convention and type (int) of the `numLuggage` field in the student Passenger class.  

***

* `@Test public void testCabinClassField()`: This method is used to test the use of proper naming convention and type (char) of the `cabinClass` field in the student Passenger class.  

***

* `@Test public void testConstructor()`: Asserts that the passenger object attributes are initialized correctly with the provided parameters, i.e. `String passportNumber`, `String firstName`, `String lastName` and `String flightNo`. An assertation is made to ensure that the cabinClass and numLuggage attributes are randomly intialized, using the `assignRandomCabinClass()` method from the Passenger class and `getAllowedLuggage(char cabinClass)` method from the Flight class.

***

* `@Test public void assignRandomCabinCLassTest()`: Asserts that the cabin class attribute is randomly intialized to 1 of 4 classes, i.e. 'F', 'B', 'P' and 'E'.

***

* `@Test public void testToString()`: Asserts that the returned String accurately represents the Passenger object. 

***

* `private void checkRandom(String fieldName)`:

***

* `private void checkSet(Object expectedValue)`: This method is a helper method which retrieves the current value stored in the field variable once it is not null. This is done by making the field accessible and calling the field.get() method on the class it needs the value from and storing it in an Object variable called value. 


  If the value is null, this indicates that that the field being checked is not set to any value or does not exist. If the value is unequal to the expected value, this indicates the field being checked was not initialized with the value from the constructor. An appropriate response is added for each case.
