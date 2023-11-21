## **Overview**
The FeedbackReportTest class is a test class for the FeedbackReport class. This class uses the Mockito framework to create mock objects and spy on the FeedbackReport object, allowing it to verify that methods were called as expected. It also uses the JUnit framework to structure the tests and provide annotations like @Before and @Test.

## Method-Level 
**Methods**
* `@Before public void setUp()`: This method is annotated with @Before, meaning it's run before each test. It initializes the mock objects and the FeedbackReport object that is being tested.

* `@Test public void testGenerateDocument()`: This method is a test for the generateDocument method in the FeedbackReport class. It calls generateDocument and then verifies that it was called exactly once.


## Field-Level

**Fields**
* `@Mock private ReportContent content`: This field is a mock of the ReportContent class. It's used to simulate a ReportContent object for testing purposes.

* `private FeedbackReport feedbackReport`: This field represents the FeedbackReport object that is being tested.

