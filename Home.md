# Automated Judge System


## Introduction
### Project Overview
Welcome to our collaborative effort to design, develop, evaluate, and present an automated judge system for evaluating assignments submitted in Object Oriented Programming 1. The primary objective of our project is to streamline the assessment process for student assignments through the development of a Java-based software application. 

This application will accept a zipped file, following the naming convention "AssignmentX_Java_Programs.zip," where 'X' represents the assignment number. Within this zipped file, student submissions will adhere to the naming format: "StudentID_Name_AX.zip" and each of these subsequent zipped files will contain .java files from the student’s assignment named after the respective class.


### Meet Our Team
* Hailey Fritz - 816033647
* Zion Holder - 816033712
* Jason Balroop - 816033413
* Khadisha Clarke - 816032790
* Vanessa Aubin - 816031597
* Ishmael Jupiter - 816031011


## Analysis

### Major Requirements and Use Cases

**Major Requirements**

Input Data Handling: 

* The system should accept a zipped file containing zero or more student submissions, each represented as a zipped file.

File Extraction:

* The system should reliably extract files from zipped folders, maintaining the original hierarchical structure of student submissions during the extraction process.
* The system should accurately handle scenarios where a student submission consists of multiple files, ensuring correct recognition, evaluation, and feedback generation for each file.

Submission Files Testing:

* The testing process should align with the assignment rubric, ensuring that tests are designed to evaluate correctness and completeness according to the specified criteria.
* The testing process should assess critical Java components, including class signatures, state, access modifiers, constructors, methods, relationships, and optional abstractions in alignment with the assignment requirements.

Feedback Generation: 

* The system should generate feedback in PDF format, providing a thorough breakdown of tests passed or failed, marks for each and helpful responses.
* Each generated feedback PDF file should be customized to include essential information like student ID, name, filename, and assignment number for proper identification and review.
* The system should automatically place generated PDF feedback files in the respective submission folders, facilitating convenient access alongside the assignments.


**Use Cases**
***
* Use Case: Submit Assignments
 * Actor: Teacher
 * Description: Use case begins when the teacher submits a zipped folder containing individual zipped folders of student submissions. If the submissions adhere to the naming conventions then they are tested and reports are generated.
***
* Use Case: Validate Files
 * Actor: System
 * Description: The system validates the submitted files, checking for correctness, completeness, and adherence to specifications. If the files are validated then they are tested, if not an error is shown.
***
* Use Case: Iterate Through Files
 * Actor: System
 * Description: The system opens the initial zipped folder and unzips and checks each student folder within, one at a time. 
***
* Use Case: Test Student Submissions
* Actor: System
* Description: The validated test files undergo systematic testing by the system, assessing their correctness, completeness and overall adherence to assignment specifications.
***
* Use Case: Generate Report
* Actor: System
* Description: The system generates comprehensive PDF reports summarizing the outcomes of the assignment evaluations. Each report includes scores, detailed feedback, and pertinent information regarding the correctness and completeness of the submissions.
***
### Target students
The target students of this system, are those that are registered for the course Object-Oriented Programming I. 


## Design

### Design Patterns Used
_**Mediator Design Pattern for PDF Report Generation**_

The Mediator design pattern was used in the generation of the PDF document. The Feedback Class acts as the Mediator, managing the interaction between the all the different classes. Each Feedback object represents a response to a test ran when grading a student's assignment. Instead of these classes interacting directly with each other, they interact through the Feedback class, which handles the coordination and arrangement of the data in the final PDF document. This design promotes loose coupling and makes the system easier to understand, maintain, and extend.

_**Iterator Design Pattern for Traversing Folder Contents**_

The Iterator design pattern was used for handling the input files. To begin using the platform, the system must accept a zipped folder. This folder contains several individual zipped folders representing the assignment submissions of the students in the Object-Oriented Programming I class. This design pattern is used for iterating through each student's submmision, it allows for each folder to be retrieved without exposing the underlying implementations involved. This also allows for 2 of the 5 SOLID principles to be maintained, namely the Single Responsibility Principle and the Open/Closed Principle. 

_**Template Method Design Pattern for AutoTesting**_

The Template Method design pattern was used in the testing of student submissions. The TestTemplate class acts as a template for the subsequent concrete test classes, i.e. PassengerTest, LuggageSlipTest, LuggageManifestTest, LuggageManagementSystemTest and FlightTest. The TestTemplate class contains concrete methods that is utilized by all test classes. The template method, runTests() makes a call to the ClassTestSuite class which represents a Test Suite for all class tests, thereby allowing them all to run sequentially. This design pattern allows us to potential duplicate code, long method and large class code smells.



### Conformance to SOLID

_**PDF Report Generation**_

Single Responsibility Principle (SRP): The addTables method has a single responsibility - to add tables to the document. It does not concern itself with other tasks such as creating the document or saving it.

Open/Closed Principle (OCP): The addTables method is open for extension but closed for modification. More functionality can be added to the method without modifying its existing code. For example, more fields can be added to the Feedback class, and the addTables method will still work without any changes.

Dependency Inversion Principle (DIP): The addTables method depends on the abstraction (Feedback) rather than the details of how feedback is stored and retrieved.


_**Input Data Handling**_

Single Responsibility Principle (SRP): The Iterator pattern helps to separate the concerns of iteration and the data structure used to store the student submissions. Managing the traveral of elements within a collection adheres to this principle. It encapsulates the logic for iterating over the collection into a single iterator object, this being FolderIterator. Having a separate class, UnzipUtility, tasked with unzipping the submitted zipped folder and another class for determining if the java files compile, FileCompilationChecker also support this principle.

Open/Closed Principle (OCP): The Iterator pattern also follows the OCP by allowing the addition of new iterators without modifying the underlying collection or the iteration logic. For this sytem one iterator was used, FolderIterator but defferent iterators can be added without changing the existing code that uses the iterators. 


_**AutoGrading**_

Open/Closed Principle (OCP): The Template Method design pattern adheres to the Open/Closed principle since concrete methods in the TestTemplate class are open for extension in it's subclasses but cannot be modified. Therefore, any subclass that extends the TestTemplate method can use the concrete method's behaviour and further extend it within it's own class.

### Class Diagram
![](https://github.com/COMP3607-Project/AutomatedJudge/blob/16c156037c2dcbeab6048aa4c4d3cd9bf902665f/Automated%20Judge%20System.drawio.png)

## Implementation

### How to Run
To run this autograder system, staff members, such as the course lecturer or assignment marker, will submit one zipped folder containing several individual zipped folders. These internal zipped files represent each student's submssion and holds their respective java program files. The system then iterates through each submission. When it does this, the student's java files are evaluated to determine the correctness of the program code based on the assignment's specification. After all the files that a student submitted are evaluated, a PDF formatted report is generated to document the test cases that the program successfully passed and those that failed. This report provides relevant and constructive feedback as well as an overall score for the assignment.  

### Setup Requirements
* Student submissions must adhere to package configurations i.e. containing the `package comp3607project` import statement. 
* The zipped folder containing the submissions of all students must not contain an unzipped inner folder. Each individual submission must be easily retrieved upon unzipping this folder.


## Testing and Evaluation

### Test Cases and Suites
_**Test Suite**_ 
* [**ClassTestSuite**](https://github.com/COMP3607-Project/AutomatedJudge/wiki/ClassTestSuite-Documentation)

_**Test Cases**_ 
* [**TestTemplate**](https://github.com/COMP3607-Project/AutomatedJudge/wiki/TestTemplate-Documentation)


* [**PassengerTest**](https://github.com/COMP3607-Project/AutomatedJudge/wiki/PassengerTest-Documentation)
   * init()
   * testPassportNumberField()
   * testFlightNoField()
   * testfirstNameField()
   * testlastNameField()
   * testNumLuggageField()
   * testCabinClassField()
   * testConstructor()
   * assignRandomCabinClassTest()
   * testToString()
   * checkRandom(String fieldName)
   * checkSet(Object expectedValue)


* [**LuggageSlipTest**](https://github.com/COMP3607-Project/AutomatedJudge/wiki/LuggageSlipTest-Documentation)
   * LuggageSlipTest()
   * init()
   * testPassengerField()
   * luggageSlipIDCounterField()
   * luggageSlipIDField()
   * labelField()
   * testConstructor()
   * testOverloadedConstrctor()
   * hasOwnerTest()
   * testToString()
   * checkSet(Object expectedValue, Object thisClass)


* [**LuggageManifestTest**](https://github.com/COMP3607-Project/AutomatedJudge/wiki/LuggageManifestTest-Documentation)
   * init()
   * testSlips()
   * testCreateLuggageManifest()
   * testAddLuggage()
   * testGetExcessLuggageCost()
   * testToString()
   * testGetExcessLuggageCostByPassenger()


* [**FlightTest**](https://github.com/COMP3607-Project/AutomatedJudge/wiki/FlightTest-Documentation)
   * init()
   * testFlightNo()
   * testDestination()
   * testOrigin()
   * testFlightDate()
   * testManifest()
   * testConstructor()
   * testCheckInLuggage()
   * testPrintLuggageManifest()
   * testToString()
   * testGetAllowedLuggage()

* [**LuggageManagementSystemTest**](https://github.com/COMP3607-Project/AutomatedJudge/wiki/LuggageManagementSystemTest-Documentation)
   * init()
   * testSystemRun()
   * testToString()

* [**FeedbackReportTest**](https://github.com/COMP3607-Project/AutomatedJudge/wiki/FeedbackReportTest-Documentation)
   * testGenerateDocument()

* [**ReportContentTest**](https://github.com/COMP3607-Project/AutomatedJudge/wiki/ReportContentTest-Documentation)
   * testAddFeedback()
   * testAddTableHeaders()
   * testAddTables()

* [**ReportHeaderTest**](https://github.com/COMP3607-Project/AutomatedJudge/wiki/ReportHeaderTest-Documentation)
   * testAddHeader()

[Detailed Documentation Breakdown](https://github.com/COMP3607-Project/AutomatedJudge/wiki/Documentation-Breakdown)

### Demo Video Link
https://youtu.be/OfYywtDmZT0

