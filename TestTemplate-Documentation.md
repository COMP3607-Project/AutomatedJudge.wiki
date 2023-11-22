## **Overview**
The TestTemplate class is the main class used in the Template Design Pattern. 


## Class-Level

* The TestTemplate class is an abstract class that contains attributes inherited b the 5 subclasses, i.e. FlightTest, PassengerTest, LuggageSlipTest, LuggageManifestTest and LuggageManagementSystemTest. There is no instance required to be created in order to utilize this class as it only acts as a template. 
The template contains abstract methods which all subclasses must implement to adhere to the design pattern.

* The main methods implemented are as follows:

   * `protected void runFieldTest(Class<?> testClass, String fName, String mod,String typeJ,String typeN)`
   * `protected void checkMethod(String methodName, String genericReturnType, String normalReturnType, String normalParaTypes, Class<?>... classSum)`
   * `public static int getPassedTestsMark()`
   * `public static int getCleanCodeMarks()`
   * `public abstract void init()`
   * `public abstract void testToString()`


## Method-Level 
**Methods**

The below methods are used as helper methods in testing the naming conventions of class attributes and methods.

***

* `protected void runFieldTest(Class<?> testClass, String fName, String mod,String typeJ,String typeN)`:
* `protected Field getField(String fieldName)`:
* `protected void checkDeclaredOnly()`:
* `protected void checkExpectedField(String fieldName, String expectedField)`:
* `protected void checkMethod(String methodName, String genericReturnType, String normalReturnType, String normalParaTypes, Class<?>... classSum)`:
* `public static int getPassedTestsMark()`:
* `public static int getCleanCodeMarks()`:
* `public abstract void init()`:
* `public abstract void testToString()`:

## Field-Level
**Fields**
* `protected String response`:
* `protected int mark`:
* `protected boolean passed`:
* `protected boolean declaredOnly`:
* `protected String typeJavaName`:
* `protected String typeName`:
* `protected String modifier`:
* `protected String className`:
* `protected Field field`:
* `protected Object value`:
* `protected Passenger passenger`:
* `protected String fieldName`:
* `protected String expectedField`:
* `protected Class<?> testClass`:
* `protected static int cleanCodeMark`:
* `protected static int passedTestsMark`:
