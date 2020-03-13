# Project Feather Testing Strategy Document Version 1.0

_Computer Science and Software Engineering Department_

_California Polytechnic State University_

_San Luis Obispo, CA USA_ 

January 13, 2020
## Credits
|Name|Date|Role|Version|
|------|------|--------------------|---------|
|Kristina Tran|January 13, 2020|Document Owner/Lead Author of _How to Report Issues_|1.0|
|Siriwan Sereesathien|January 13, 2020|Primary Author of _How to Set Up Tools_|1.0|
|Mirei Machiyama|January 13, 2020|Primary Author of _Key Participants_|1.0|
|Yash Satyavarpu|January 13, 2020|Primary Author of _Glossary_|1.0|
|Jacky An|January 13, 2020|Backend Worker|1.0|
|Kaishu Miyao|January 13, 2020|Primary Author of _Process and Strategies_|1.0|
## Revision History
| Name | Date | Reason for Changes | Version |
|------|------|--------------------|---------|
|Kristina Tran|January 13, 2020| Edited tools section |1.0|
|Siriwan Sereesathien|January 13, 2020| Initial Changes to Document|1.0|
|Mirei Machiyama|January 13, 2020| Initial Changes to Document|1.0|
|Yash Satyavarpu|January 13, 2020| Initial Changes to Document|1.0|
|Jacky An|January 13, 2020| Initial Changes to Document|1.0|
|Kaishu Miyao|January 13, 2020| Initial Changes to Document|1.0|
## Introduction
This document will highlight the testing strategies and tools used in testing the functionality of our frontend and backend systems. Refer to the Product Vision and Scope Document for additional information regarding Feather’s approach and objectives.
## Approach
The following section will describe the overall approach to verifying that the system meets its requirements and validates that the system meets its intended purpose. 
### Process and Strategies
***
Unit testing will occur during the development of both our frontend and backend systems. Integration testing will occur once we successfully pass unit testing and will need to test interactions between the frontend and backend systems. After that, we will conduct a QA analysis with overall manual testing and automated testing. Manual acceptance testing will be happening once the major features have been implemented. 
### Tools
***
XCTest will be the primary testing framework used for our Swift code. XCTest will also be used to perform UI testing on the Swift portion of our application. Xcode accessibility is limited, so those who can use Xcode should be aware of testing strategies involving Swift. Additionally, the backend work, which includes webscraping, will be tested with the PyUnit testing framework. Acceptance testing will be completed manually because the current tools available for acceptance testing do not work with our version of the app as we cannot bypass system notifications with those tools and most of our acceptance criteria go through such. Instead, we will be manually recording us testing our app. 
### How to Set Up Tools
***
XCTest is a built-in testing framework for Swift and XCode. The only necessary set up we have to do is to install the Firebase libraries on the machine. As for the PyUnit testing framework that we will have for our backend, just having Python 3 installed is all that’s necessary. 
### How to Report Issues
***
Participants will create an issue on our GitHub repository and mark it with a fix label. The participant will describe the issue as either a failure, non-conformity or enhancement and describe how to reproduce this issue. They will leave an additional label of failure, non-conformity or enhancement. The assignee will be determined by who was working closest to where the issue appears and the level of severity will be determined by: failure, non-conformity and enhancement (in that order). 
## Key Participants
The Feather team is largely broken down into three units. Kaishu Miyao and Jacky An have worked on the backend, which includes webscraping unit testing. Yash Satyavarpu and Kristina Tran specialized in the database and authentication processes. They will be responsible for testing the UI calls to the backend database as the integration test. Mirei Machiyama and Siriwan Sereesathien worked on the mobile app UI testing. The above units can assist with specific questions to other units as necessary. Two other people from external teams will also be performing manual testing on our app. 
## Glossary
* XCTest: Apple's framework to create and run unit tests, performance tests, and UI tests for an Xcode project. 
* PyUnit: the standard unit testing framework for Python 
* Firebase: Google’s service that provides a database and backend service for storing application data on the cloud 