## **Overview**
The PassengerTest class is a test class for the Passenger class, using the JUnit frameworks for testing.


## Class-Level

* 

What are the main methods?. Not all methods are of equal importance, certain methods do contain the key responsability of the class. If you point the reader to the main domain methods, she does not have to browse a list of getters and utility methods before grasping how to use the class.

Is the class abstract? (unless the class name contains "Abstract", see R1). This is especially important for dynamically typed language. There is also some added value in languages where the "abstract" concept (and keyword) exists, because the generated documentation may not keep this information. For instance, in Java, abstract class Output .... is translated, on the package summary page, to "Output provides way to output text (whether in the Console or in a File)" (without "abstract). For abstract classes and interfaces, referring to known subclasses or implementations is added value.

Who are the main clients of this class? This class is meant to be used by others. The class-level API doc is a good place to list the classes and methods that use this class. This is very much related to code samples.

How to use the class? (code sample). I do share the point of many authors [[8]](https://www.monperrus.net/martin/how-to-write-good-API-documentation#ref8)[[9]](https://www.monperrus.net/martin/how-to-write-good-API-documentation#ref9)[[11]](https://www.monperrus.net/martin/how-to-write-good-API-documentation#ref11), code sample is very important for quickly understanding and correctly using a class, class-level documentation is the perfect place for that. Writing good code sample is an art: it should be short, it should hide unimportant details, it should be well documented (see also [[11]](https://www.monperrus.net/martin/how-to-write-good-API-documentation#ref11)).

Other added value:
- whether the class is immutable
- whether the class can be used in a concurrent setting
- whether some alternative classes exist (and some hints on how to choose between them)
- whether the class takes part of a design pattern (if the class name does not suggest it, see R1)
- how to correctly subclass/implement the class (known as "subclassing directives", see [[2]](https://www.monperrus.net/martin/how-to-write-good-API-documentation#ref2), [[1]](https://www.monperrus.net/martin/how-to-write-good-API-documentation#ref1))

## Method-Level 
**Methods**




## Field-Level

**Fields**

