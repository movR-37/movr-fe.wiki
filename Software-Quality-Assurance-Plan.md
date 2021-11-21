## Requirements 
We need to provide a plan for software quality assurance in the project wiki. This plan should define appropriate **test coverage criteria** you wish to achieve for the business methods implemented in the backend. Our test plan should document which **unit testing approaches** you used to achieve the target coverage criteria. The software quality assurance plan should also provide details if your team is using **any other means of quality assurance** (e.g. code reviews, coding conventions, static analysis tools, etc.).

## Test Coverage Criteria

All tests should cover every aspect of the application and the methods implemented so far:

**Test:** registerUser()

A User must have an email, name, password

Test Fails: null cases for all variables => FAIL

FAIL: an email that has already been used => FAIL
<h2></h2>



**Test:** Login()

Email Null => FAIL

Password Null => FAIL

Password doesn't match email => FAIL

Email doesn't exist => FAIL

Password matches email => PASS
<h2></h2>

 

**Test:** Logout()

Login a User then logout, check if user is still logged in.
<h2></h2>

**Test:** submitMoverReview()

String textual review, tutor email, date, start time, end time

submit NULL variables => FAIL

write a review and check that it shows up => PASS
<h2></h2>



## Test Plan

Tests will be written by the members who wrote the methods being tested. We have decided to aim for maximum test coverage for the methods that we used from our perspective as it reveals overlooked short-comings within our methods. Our goal is to test the software with the perspective of our use-cases in mind, we believe this method is the most effective in ensuring, not only, that we are building the application right, but that we are building the right application.

## Testing Method

For the quality assurance we decided to use the Unit Testing methods for each method. 
