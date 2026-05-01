# API Test Cases
This document describes the API test cases covered in the Postman collection.
 
## Users
| Test Case ID | Request Name | Method | Endpoint | Scenario | Expected Result |
|---|---|---|---|---|---|
| TC-001 | GET Users List | GET | /api/users?page=2 | Get a list of users | Status code is 200. Response contains data array. |
| TC-002 | GET Single User | GET | /api/users/2 | Get an existing user by ID | Status code is 200. Response contains user data with id, email, first_name, and last_name. |
| TC-003 | GET User Not Found | GET | /api/users/23 | Try to get a non-existing user | Status code is 404. Response body is an empty object. |
 
## Auth
| Test Case ID | Request Name | Method | Endpoint | Scenario | Expected Result |
|---|---|---|---|---|---|
| TC-004 | POST Register Successful | POST | /api/register | Register user with valid email and password | Status code is 200. Response body is a valid JSON object. |
| TC-005 | POST Register Missing Password | POST | /api/register | Try to register user without password | Status code is 400. Response contains error message. |
| TC-006 | POST Login Successful | POST | /api/login | Login with valid email and password | Status code is 200. Response contains successful login response. |
| TC-007 | POST Login Missing Password | POST | /api/login | Try to login without password | Status code is 400. Response contains error message. |
 
## CRUD
| Test Case ID | Request Name | Method | Endpoint | Scenario | Expected Result |
|---|---|---|---|---|---|
| TC-008 | POST Create User | POST | /api/users | Create a new user with name and job | Status code is 200. Response body is a valid JSON object. |
| TC-009 | PUT Update User | PUT | /api/users/2 | Fully update user data | Status code is 200. Response contains updated user data. |
| TC-010 | PATCH Partial Update User | PATCH | /api/users/2 | Partially update user job | Status code is 200. Response contains updated job value. |
| TC-011 | DELETE User | DELETE | /api/users/2 | Delete user by ID | Status code is 204. Response body is empty. |
 
## Validation Types
The Postman collection validates:
 
- HTTP status codes
- Response time
- JSON response structure
- Required response fields
- Positive scenarios
- Negative scenarios