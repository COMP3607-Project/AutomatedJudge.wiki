## **Overview**
 The FeedbackReport class is responsible for generating a PDF report based on the feedback data collected for students. This documentation outlines the key functionalities and methods within the class.

## Introduction
The FeedbackReport class encapsulates the functionality required for generating PDF reports by combining essential components, such as the document structure, headers, and content. It utilizes the iText library for PDF generation.

## Fields
* document: An instance of the Document class from the iText library, representing the PDF document being generated.
* headers: An instance of the ReportHeader class, responsible for adding headers to the PDF document.
* content: An instance of the ReportContent class, providing the content, including tables and marks, for the PDF document.

## Constructor  
**Constructor Signature:** `public FeedbackReport(ReportContent content)`

This constructor creates a new FeedbackReport instance, initializing the document, headers, and content components. The ReportContent object passed as a parameter should contain the necessary feedback data.

## Methods
**Method Signature** : `public void generateDocument()`

Initiates the generation of a PDF document by creating an instance of the Document class and coordinating the addition of headers and content. The resulting document is saved with a filename derived from the original feedback file.
