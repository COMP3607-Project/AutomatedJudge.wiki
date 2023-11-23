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
![](https://viewer.diagrams.net/?tags=%7B%7D&edit=_blank&layers=1&nav=1&title=Automated%20Judge%20System.drawio#R7Z1td5s6EoB%2Fjc9JP5DDO%2FhjXpo2u21vmqTttl%2F2YKPYtDa4GDfJ%2FfUrAcIgBoxjkJy92nP33iBjDOjRaDQzmhkZF8und7G3mn%2BMfLQY6ar%2FNDIuR7puObaL%2F0NanrMWw3XsrGUWB37Wpm4b7oK%2FUdao0dZN4KN13pY1JVG0SIJVtXEahSGaJpU2L46jx%2BppD9HCrzSsvBmq3AZpuJt6C1Q77VvgJ%2FOs1dWdbft7FMzm9Jc1e5x9svToyfmF13PPjx5LTcbbkXERR1GS%2FbV8ukAL8vboe%2Fl2%2Ffxt8eGX%2Fe5fn9e%2FvS%2Fn%2F77%2F9FXJLna1z1eKR4hRmLz40hdnd%2F%2B%2BfHz6sfxsvfPM67u%2Fzm%2B%2B0Ev%2F8Rab%2FH2NdHuBf%2BR8RZ44ec5fo%2F17Qx7zfOnFsyAcGWfq6qk4VJJohZvMtClBT4niLYIZOWuKbxjFuHV7BfzXLP9v%2BjuTuNZCG94%2BTdEqCaKQfoIfbsKejdtW2za9ctf6HxQnAWbhLLufy2Xg%2B%2BSz8%2FwGLxfogXwxwic%2BLNLOfQjwWzPOH6IwyWHW9Pz4ylsGCzIO3qPFH0QujD%2BYJ8sFOQn%2F%2BTgPEnS38qbkW494PJGPozj4G3%2FXoyd17EvaMfgB0FOJ5Lxv36FoiZL4GZ%2BSf6o4Tv6dZ9pAh%2BDjlnvNzNvmJebtvM3Lh9qsuPgWJ%2FxHTtQedBk1ut4%2BJSj017WOwo1nZLDjo8kimv7CLwo3XaV9calWXzN6CpL%2FkOZTKz%2F6np9E%2Fr58Kh8804MQP0%2FpS%2BTwO70eOdh%2BLT2i31snXpzQOwujENG20q393CxXd%2FmjFKfE0S90ES0iDP%2Bljx68TQrrdBP%2FQX7%2Bu41wHsjMOtrEU9TSLVYuhvHgRclu4YD8GWolsMwXZSlGCy8J%2FlSFMARYfrmbKMDPVtCsGZZaodnWGUizp8y%2FVhZ77JUsbceVsvdQu1JKfPGUnQbB%2B5sAzbwfq8lHV5nrN46qz78pul0bBbdoFcXJe%2BT5WDiyQ2H9GCwXXopRKoTyT7SS1CrEKotQKojPp%2FNg4X%2FwnqMN6V2M6%2FQXPaqzldKcSzp8q%2BUz7sg3c8hjtMbn3FAENabpo%2FdUOfGDt07yhmm0WHirdTApHiObNc6jJImW%2BUmg6NwOeSKU6Wga6YbvIfdhWhtn%2BBN76qLJw4BidmxXaVJMvSZkdceqC1kseg%2BXsjBgTg0wBR9OUk3pDP91FeVklzEj83TtDebiq%2Fy68yZmwoTBW%2BMODMLZh%2FScS3Pbcpu%2FB7M6186xxEMhgSZKvMTLCCE4rMhgTN%2BTdY7%2Fwa%2F8gghuC9%2F4BT7Wtsf4H3J6nFxEIX4WL0i7G2H8HhFBcBdZdU7aB%2FFuUHIw6Dd2cWH0MPnCt%2BwCuh0DwSIoTVdUPWYHXDcCitkr7%2FJ7QsSlotWwMOpYGAACC2%2BCFjfROkgVQOMyzs5l0NjV%2B1W8g3CO4iAZstutjt3uDtXrY6DX8eOq5Tnn5I0UB5zFgW0KFgf0wjUwPN%2FPqbiMppslSpUnP%2F%2FzTTaD%2FInwtSUyfJEZC0embh1QMmA%2BRLNI4nJcuGi6cF70Jl6%2BhHgpGOO5%2FPmTt0Q7yalbhiRLfFmyhLNUtx3lLN0lG%2Fzek%2BvwQYqgY8PGFY5Nk7EFv6oEActgaW05ZmuL5eb9Sa0thlsHzNbqgOnOUNYWo25toRPWZjtfnaeUpYLqCiF%2FknYtkUtncew9fwhwf%2Bm2tyQvPv1qcRJtZX0cGzkX9iLUjF4MORByw8k0acg52JCzf7dDhhyo24cy5Bjthpx8PpOWHO7yALLkcJUHJmTJAWcgrC3TieVkO8OoD8BiS04xApGCLD18kWqOA2GQmqHkrqrXnLyRms3rxA60GPHlrtFidE9edWaXXstl%2FpFxA1mH%2BHJTX%2BYXM15KjmTm2JiBTEN8mTGbZM1HL%2F4lgTkyYIp4GXHA1E3QhZChyy8JzXFBY3KERgu%2B3q%2FW1xPrt3%2F7GE2V79%2BjnwoNNizHtvozRO3K%2BJ3No1kUeou321bcE5vQT%2BNCST9sz%2FkQpbYX8sp%2BoiR5zg3H3iaJqi%2FU99bzIq6UHNx4SYJiAolG7iYNYS7F2OZ8VUNsK7Gu0SplhI11LduvNWK%2FfkkwbvaGmLDSl8W3wgPXgSE5MCbVzS2%2F1BZta%2BPqJRoCSesXMtxTq3otw3VPqaNkR4Rrus4qnZYP2%2BbbppakImIx39PReHtO6%2Fn4j%2BwWeo2SNetmdbpyzAxetWElPTfH7LlxNIYiwxrXRTPV48uiudAU%2B5%2FQ64Z0pTRxZ%2FP2dkaXc%2FcBc3cxng%2Fys0B8DKbvOXDIwTwzQmR0tEbuS0KGJQRyyfAlBF5CTvPYghIhTeEGEpFhEXFFI2JCbjvprN3LWbt%2Ft2tax34fyltrQT45YiuoKrEnjHSgokN6cXkLCtD3wVVSWJDPLXOxhSj2EkQ10RNpURLICeTr4MtJ88pYrolf1ZpYYYw%2BuluPZjRcYIO%2BMR5qSWzDS%2BLpwluvSah%2BJnnukhiPfil7DpI9Vh8rYhiPoUSPXVdmCR1J%2BlokGMLAABbCfMFw6uouAQML5zzMOZBrX%2B5UAGtfzlToIBV4Vl%2FhVyXnEpFwQCtkvnRYUBg7E2NIcMG9jeqqR1OyKBlAKBIqUzhU0tx2sLntBf3udOz3ocxt9i5z2wmVG6WlDB5WW3mSKbFpU%2Bb8TnWX6il04pLWOe6CBYgW5Lz0aY2IBzIjTqLYR7EyzXo%2Btdd58YmilNvfjOBMiOluQUTibNKZbwsvmQtD3NKwO77n25AzqnDwoahHzuDXlfhi50cB6Bupy4uEBIhy5AxJU2gshuSCTriSErGUOMIpqYdLFJTc45cjAREKiKEKB8RqBoRsyqCASGuiADoM4XQ0bfLCdNzmSzMpQsRCAmyGHwySqf6fq293F2P0Nnl6%2B3V5bnibJzCBPQNBad%2BDH3jLKPTv5ySHfWn7Q5YGnFYv0M3q66tuzyh2PIxK%2Bx2K3Q870o8X%2BcZL32pJP17vuIM2RtAopdrWi3Iq8BZPYJ2DAVJ%2Fu3RTMHWTa5pevUbX1N%2BGw1xJp1shduzYaN5icUBycBBfaLHFCd%2BXZc%2FXVX20R%2F789OgGxQF%2BUSTqZAiq6TaxnRDTiCsRCe1tJgu9woZ0dIW6qL9SDA%2BVsbL2l88eRBZa%2Bg2M7BY%2Ft1q94VTDI3pwAvcXlxbHSgkqNRkV%2B7W0l5E1VpmNYtrY6kQWP3EJLSib2cv3MDZBl26K7ADdflM2la%2FaqLt6sB%2BOO%2BmjKepq3O4UpZldhwu3tcnZfhm1ltF%2Bnf6kYVstFcBNgFcF4Qgy0ZPITOUxV47J4iWM4iWJqWwxygelhlJyneqRNyGLg2lSS7UDJN4BPekB0JY9RtZMjDb3aLnCHY9qA09g7Kmpjl5F7OnDA7KnYOyp74wn6v6iYI%2FYU00dM%2FWhLJpIrDS6HWjx5pg9rN7A0QOt8I2RDBk6bHHfKqg6r%2B270tHH0h4uPwVpmoQOGWYoEAtHOBbQmtlIn3W9RnnJo0kULRCZuCQcPOHQVOF0QAZBQoePpgv8vP5fISnhKBkRx4ghnBEoeowwkjyv0L%2B8P57c%2BSIYEVs0InobIhIPwXiMReNBMz%2FVVdPIDx4CFEs8xOFRFOwWhwe01YHgIfdVHgMflnA%2BoBoihA8sOoqiremfEg2%2BaLjC0WgyieUNBI2%2FJj%2FRVBo%2BOLNhaMLZgJwNheUjnFG146Y4lIjwRUS8zRTykBYzi9Q8BPMh3HiqN9nU0dMKzynIv9pqIJIRMW4X4Yw0GdjJlsl0d0fGR%2FZn1R9tXLHuZkkPV3qEG1d1yABfKyWULYaRF15EPvpY9efJbYjCKRJvf4X0GJCizOtHIlPSMh6So2PiSLihFjK0MAzI9BA997rV1f6qDdXrTebXeBOm%2Bm26%2BbCb%2BlJSeqrJIR6AnBLLyGezTBCPItD2Seb0FCaVLPE6UpP7KN1jjwEtZ4DI1%2B1vpFlYHDHi9aFGj9IcTX9dlmJbZLZggZwI13f0Js9SysnbspEHkDHMRFWxCUmshGFlC3do601eqRSrjyiZRyWelukxAFSa2TyY3qJkE4f3WA1iPs82Quz4%2BMaLPfJhrpB1UeNOT09HufP9brPkk0zpHzpESsMBGi2DDRHhPn29eSfQMAnDyK6mwvaxrqXLkNYP4WJbeDCBwTuJXZr%2BqWTVXUskjwpJh2cMw3f1h33z46t%2Ff60%2Fqv%2FVvEtLu4OWvlfRAqqmJmtZHHMtC3bTuWbSmNjdqWB6KGYBskWhZfKPb8K%2FgxVJXXjjkRvLrCiL%2BgZWKXsaZE%2F7QD7KchYwH%2FXpMOXj7wyKL4STL0mwCJJnCQdnOHiWtIDhqEc9pNno08kpL9O2LksPlbxs8u9LCQtnWHhWuoBhgRZ70q%2FY5Ffsqds717DoIe083O1NGQkzFfZEJornLQmgMo6cRQFkceeQKJ4osycyL%2Fw%2FhXOgDCVnziEPZG7z%2BfKDJVIusERAwrNqBgwJFNhAIFlEnp9XPSY2Qaw2S2%2BisHU4zxoT4D2bdUPN1n68paRhsZV79sLJeutRkvjww4dn9QkYn6bK2dMYeQm6Tkj57CimBNFjSQpvUnhWoIBJ2S9ZbZ4wNHUF0LZpEE%2BxbrPY4HsrpRJV6Xml41JqUbv6iuEUzIp6qqrlLMxpgz5qTcWMD9hsttvs4vTr23SlqrorQW7Z8ZHed885m1tXTeVcpuCJQnM25zdZ%2BDhqloWuSUod9koqi3x%2FaUrhgVDfT5HZLBqFo3S%2FHbP7TTFrSBnUKLlL2hY2k%2F7Fbd0sSmzogUzW2M8UXIzi1%2BNzsyBVX1rK97KU79%2FtXb1pQxnKrSYNfe6tP%2BEhT1VzmYJRjFjgWbYHBqTubR3Wah6WqKP5c1hDgjSg%2F%2F8SPxZNPFgyMwNjBQKXqacYNXX1VBwqac%2BemWkTYUbJSTgrlPEDiwhck8s8kP7pUEUAqhlQrywwoQ3bxQY89PDlJsCoWbFt83SIZouF7eNqzU%2B%2BzxvOhlT%2BiltHc%2B2%2Bev2Ztumy%2FqYbZRxws4zogYUHI2FKYuIhtXhkq8JSJRVyfOUtA5Je%2BfI9WvxB5KqjnVsCajUSHvSGGgn2xLbsIRdVzpiNaoQyOhXpRyuLqj5qJMCCY7%2BiN5NFRFbL5763nqcWp7zozaF2qvFoa6fSTvESd9RmpoKNSi%2BogAfZu%2Fbr%2F522KLpq3WmLoiJchC1KcVg01fELK%2BYobCEQzaTmOE7WKLs5ZuIfMxcSPxdWj0jgu5z8wMlvlzen8RXXWuT012X6M2m5t%2B3sBwTc8Z79oLATPrPfqygA1ypfWwvAtfhluMxoZq3Oq6kz01DnQq%2B13SgO9Vb2P6PpV3%2F7T%2B713Z9VfP7ofTaNmfZOqVs5W3cTSOfKUTtXNBrHVBRr7WpHL0KwDhGEIGHw3pXzL1dXb2%2F%2Fe3f94610suwCrDTSzDo7reP6KB0u4B3XDauEEx%2B%2FocsglsGZ%2Bxsg%2B%2BGC5%2F4m8I47WBGkH67nTu%2B6T6kHNxx4w9AuJbKySnfEbvO1lLfHVjOu5GIDTfGC61lmABImPXh6L8A7hgw2ecDuZcaIjPwXhwfXXVDgLTdtDsH9TipSEyhOfgSr63C1wTpYjLxlJneuQzatZi6IqjubZMS3SLp47j2CdVogaQjm5CJargJig4jCC5KHTCYReWULbcNgghgdusts5zrbGmqd3ZBE5MHDwPll4qINeRlyzd2HTDruZCIwJx22FsgFVd%2FdzjGwEV5FN%2B1cg%2BcjmRGAu2DgGdoICwbI0pL6MwkTJUZOAKVX0sKXFuELazCTTOa1xr0SVmjoMUvjVa7OYB0GSNE4ZAhs9lQyCrarp0IdjH3xVgNgV1oNiVkcbVb7LUCmURiiKe26UVEPei8PIN1k3FI0WFfdMaB6WD28rufwx83Pr%2Bjb7%2FHln%2BiDvvp9%2BeFcgZIrdHtbrW%2F%2FgNdVeRmWO9DLgCv7qLWHJ%2BEOdNjgwTePZlHoLd5uW5kIj%2B05H6JUnSZj7ydKkud8Ce9tkqg6Mmlwxzag4%2FuoFM8Bb9ndhqfkcqsakFLvrrbe3xl8eGhYBg3voOBXL9AQR1G7jFu9iqYx12kI7cAvynsunZbL3Ma7zX9mC1J2gZfGdoAv3hELmtMfaZWoKHKAlc4ExWSuJP2jpoFs%2B%2BFYjiiCc1DrfLi1GFuSZXcCd1%2FgNAbsfCNT0zCwqEHrhafbveLd2kGlaaUoIE1Sy9folzbVYWyqrXN%2B9xUNoKeYgFJn6swA6S%2FrvAw1OLjoXjEoDzGIgv0%2BWNG9cVO0QUWaSIvYgTn%2F9yfD6EjGcGUomsgIwiCR9coEomGLRsOpKx8ZGqTsJhEc5K192iwnKM6KlklaxNEyFk4L5HOjtFwtyB18iiQnojnRuuoiw4HS5IMhoDwE8Toh1ekkKcJJAfy5nElp0k0IKQtPgnIkoACh1JxBacr9T0DBGsqHzWzmzSQqwlHRgU2rnFFpipZOa8l7kyBMi5ZKVISjYopGRaNrY2FuLJ3mm80Se5CsEvvnn213O1Ty6ZZz7O7rmqhlFdmTjJ3OCpeTs8JkvQg2E7DWl7fCYH7HqfjL6vdltZ4%2FjAPCado8kIrLVGRspqUMEFJUihCVjmhR6TTVlsBTKe61Wy%2F0o%2BV2ds2NzZIYYWZnVTQxVMiCguU%2BysIvJSMiGRHum3DhvApprG4mUsphulhhJ%2FYAiYxIb5ZwZOo%2BiwKZO5Sc0NSLKnpa4T%2BQ%2F5WcKJkRyIxwz4U9rnU6j2Ver5GHu0O9bD6rJ9usrlL0TmunerCVyix2mM7vKUSRBlQOGqNoC8HrJTGKnRb6u8D9uVmu6MN58ZS2ZDdKDAPrueenX3%2FFmLtMiQ%2BrG%2Bf78tkeojhQzGHdmJ7bz%2B8WwUpGHb6eqMP80yLssDkK0TCACddkw3T7CzqqG%2BHTfdyL7MfTVCXZ31IbO0gbszuz0rJ1G2JjMGVsDCvwi60EyvgoiSQJCWdIoI3efCGBDQMlSDRJiWhKoARrXCkBq2IzEMhY9767XQNc%2FGC%2FDxbs3ljomlFjZbg7d5kARR9ynjqa%2FA4y3l00G8LVCrdJcNCA93SnjAwNEk6KcNXCbQqLKKmg15dpCg8JjHhgoLBDzsA0hR1WgJGkCCcFiDrkTEpTLHO6HpCECCcECLbiTEjbtggZk3ccmEARVpwxadtn9Rd%2BkkXk%2BSTPmATmKIABwq04L42bdnDOvfVfj2GRI0AyIowRIL6KMyNtQoWGbUpCxBECRFNxnnbqUqRDBF5WaaD4LJkH6zRSXEobcSyZPI21YKiD4P1XvCOn6j15UCwUjcQbOhZK02jxZeofZi7RUzCU67jQzwwaDAXkFM%2B9SB%2B9MHggk54MiBq9soAom0mjCaVlgyrp6jR1xSGCzvlsf%2Fu8%2BhH%2Fvn2%2BPf98s%2FgweVCB7LGleAZKWjWmgbbKafGgabEY4Aclc4No6WNWBGGRYQ0HhzXs3%2BtQMhSo13sobgF2epP%2FQLqtBYsDoKYFX3Gg1YPhtkty4ldaSz4E8gFUseDMh97Cx0WMvAQxKoXkRSAvUOUHzsC0ZfI78%2F2cFkmJSEqAuo%2BcKWmwBFfrgRJk3qHk7dMUrdc5OBeRFDFi4XGFw9Pgwu4Gz%2FlzEYwnORK5EtaEcySziBw7IyZHRuDt%2FYJrxPy%2FFiNymDxpevUCXXf6a6pTvY6mMlfqaa%2B%2FpmnsD7UnXCu%2BMGh2AFMsna%2B8ghGVLoP7uEzTqsDDJqToKymgZrnQ7zQyajhGy%2FkDOcXqqn%2B2XVv6wl6dLwwLwd3OMA2ar2mkSe8TtllfHGyzA2gyPUB%2F2pzZmZYW3xcIx1DKnAlFx0vn137Or727HXJ%2BQd0%2B2JZeU7q%2FjlQiQBn%2FuEoErdW%2FQQvPSEYEMgJl%2BOPMSJuP9BL%2FPwg9IpIlJgIxAUsTceakzZ74F56tA4mIUES6aiLDIaK2JQnIpptLL5HeUaGYQBWJOGPSVjhBBlocASRgLSLOkLQWI5IbM4%2BDE6gQEWdO2uqbXZCdVdehjMo5AlSgQiycUWlLDnAT41clg%2F2OBxiwDgtnYNp29L5DydkCdwOSQX%2FHQAtUkYUzLW2xoTLg5hggEW6RpfXyjquexksCcuqdJDLgphYpo1ev0DnixmAjbjTmSn1F3Bg8ShSa9ZX2VsXxwhla4t67e14naCnjE15ffILOlL2E4hOgckFFHuLeg06bFCbpi%2Bx36nM7s9ISncC1ktS4bZ2eiaDbjfQgiGQEciAMxQgoPdrW51KBPgJCIN%2FBUIRowdf71fp6Yv32bx%2BjqfL9e%2FSz2LDJV3%2FuJYNNl2riDYXCGe25xxhhTR8Poo%2Fr9tg6tQzXHI%2FVsWtZ1YpgimGeEvuOYxmGaumuy1y%2FQVvvSyvOH5oRNPaCjKxVBS779yZKCi0RCx519VQcKql8ODPTJiJ5lFyenBU68fYK%2BK9Z%2Ft%2F0dyYx%2BEOTKPZRrEwzOZXKOS8%2BUZRy%2B5v2C9OGopr03QYLC%2FoxfmET9iu4bbVtY4ZXY9gfIzxLEvAhBTpbMeQs6%2FnxlbcMFoSC92jxB5ELV0caKNjYZcLxaOAOU9HRATRwDRKQ9mBWKMN4DRIyl3%2BMGSL067Kvb1GHtYlUurScSdP09Wy02DunF7Mnx64W5KwX7LRaz69aGOrfZirhWWMmXcvQQtkQvNtnuIR2IOzlqd7mB%2F%2FgxT8ZaA3b6oTRoYPD1J1m2PtjVEi9Wm7qZ2kwqGZ5OJyOsQbXuv8NH9ygOMBvmCg%2BjDi3m1XblxDetnbcKdyHGgkvMABrFYL1fG9PZ9P03l%2FYNYHsmHB2TCCaQY3uzP3tMp33NzpF72ZWy3OIdqpp1ksGzeEbSQ9YavY341B36OsZkUUs0RDjpa890UIMIIxyslu3KS%2FEfPTgbdKFZseJDL8gOqAM2pCPKKM4Yzuk0qPn8hE7qPZDuwzs%2B5sAzbwfq8lHV5nrN46qz78p5jDrA2hjdXWKcBmVvEGg1i801senquuM6f8Yc4yrn47L%2FxsmR3HtcaoV2%2Bs2JJXd7105f5jh1SGBKEh%2FeXhUMC%2BNouowLHFum3qVc1UzXsJ5P4kFdvJPoyh28l%2B2glCLx6FjwnLGVSiYS3QeE7ZbzQ5Q1Pjof8GrX%2F3tP7nXd39W8fmj99k0Zto7hQ6GNtRmGJlVvffg6%2BXr52kUhmhKHQ%2B4rXtemu07rg48g%2FZTqUMtum%2BskgU6X4UdZNeCn%2B54zVo1TarTUmvvfDatEJXVMfBECtfQc5ZuWafVbCCKbo9PbcPWXdVUsYpk0SSOnMYZfXLA2F9Ywu%2BSjY%2FSx7jbTJbBeh1E4Ro2me8wj2c%2BQ8Y2Xtkh745Yn6I%2BqvkUM7Dm3or8zHQzIYCsc8RSSR%2FEeIxnG%2BVx35NBWYnQMXeb1fckrIP4ECcddCj0kr9Dp8ETU2Tk680JA1I2nAeGdbhYyPXNmp6PP3H1CYmxHAKuQr5UZ3%2BjNjEN5m%2BByYNiFo6GvFJVd8newezZVfY0wxINHxRTdWzwbYtxSAAPBFBzqxZW8dIP2qR5hAB65UhnCeLhs7BRtSBBolDXxjxJhAw3R0MiTckmwTsQPMOsgmfVDRMaXfBxibexhXiEm%2B3xk0VE9knstCZ8u37%2Btvjwy373r8%2Fr396X83%2Fff%2FqqAMaE1lTHO107Rn7Foa0OuBsYZyobgdqTDVuxDOaHdiQhVRy19QsHW7E%2Ff7qNz6a%2FnpTH77c3784DZflbgXPID27G1lRtVDJjq6djd5cZu9UJtNuN05ViUPoAEH9Xf9g3P77699f6o%2Fpfzbu0tLtCSokwdxcpwqkxTdPY3KJdDd4KE6uoOOwuoL3HyAGmOjC6W4z%2FvuRvLOOrdUB3mJDH1nDvrsiDLxgIkgGRz4qWHiCmDwryF7NH9kVJ6Sk6Vbln%2FYPRMQ%2Bd4Q9CZywCnaPrzv71K0tjJw82SKDrNORW3beKNh4PpKmxt2zn5rKud8acf7Cm1jas9l%2B24k%2FJMlVX1eLfhBqVLPKUzFVEztGc%2FIM9N6LsfZmDrnK26s8%2BXdugUizd21fIzgEr5F1bVJCGF80OtGQe247hbQd8bSX88iFfjAMmzlRxzRx0HmZDeBefVuvFIxTTXHfxdZ2bWwLSepf6rjE%2BxctV1dZUw9Isu2p8VkzLzMLGdMNRbdUyGe9u15wbLmPTMW21Eo5mdQsj3j8A26r6c%2Bgbao6nZr6gmPa4%2FcmMcesX9p1S8GEcEcG5PR3Ln%2FnHyEfkjP8B)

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


