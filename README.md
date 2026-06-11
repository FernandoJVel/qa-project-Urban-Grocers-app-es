# URBAN GROCERS API TESTING

## Description

This project validates the requirements 
related to the Kit Name creation feature 
through API testing. To execute the tests, 
a new customer account must first be created 
in order to obtain a valid authentication token.
Once the token is generated, the subsequent test
scenarios can be executed to verify the kit 
creation functionality and its associated business 
rules.

## Main Files
````
configuration.py:  
Contains the service URL and configuration 
settings required for API requests.
````

````
sender_stand_request.py:  
Includes methods responsible for sending
API requests to the application endpoints.
````

````
create_kit_name_test.py:  
Contains the automated test cases used to
validate kit name 
creation requirements and expected responses.
````

````
data.py:  
Stores request payloads, test data, and 
expected values used during test execution.
````

## Prerequisites
- Before running the 
tests, complete the following steps:
  1. Replace the URL_SERVICE value in the 
  configuration.py file with the latest 
  service URL.
  2. Install the Python Requests package.


## Technologies and Testing Techniques Used
### Programming Language
- Python:  
Primary language used to develop
automated API tests.

### Frameworks and Libraries
- Requests:  
Used to send HTTP requests and 
validate API responses.


- Pytest:  
Used for test execution,
assertions, and reporting.

## Testing Approaches
- API Testing:  
Validates endpoint functionality,
request handling, and response behavior.


- Functional Testing:  
Verifies that business requirements
are correctly implemented.


- Regression Testing:  
Ensures that existing functionality 
continues to work after changes.


- Positive and Negative Testing:  
Validates both expected behavior 
and error handling scenarios.


## Test Coverage
- The automated tests validate:
  * Kit name creation functionality
  * Request and response validation
  * Authentication token usage 
  * Input data verification
  * Error handling and validation messages

## Best Practices Implemented
- Clear Test Structure:  
Well-organized and maintainable test architecture.


- Reusable Test Data:  
Centralized test data management for easier maintenance.


- Descriptive Naming Conventions:  
Meaningful function, variable, and test names.


- Modular Design:
Separation of configuration, test data, request
methods, and test cases.


- Readable and Scalable Code:  
Project structure designed to support future 
test expansion and maintenance.
