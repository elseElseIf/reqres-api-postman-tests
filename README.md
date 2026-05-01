# Reqres API Postman Tests 
This is a portfolio project for API testing using Postman and the Reqres public REST API.
The goal of this project is to demonstrate basic API testing skills with Postman.
## Project Overview 
The project contains automated API tests for the Reqres public REST API. 
## Tools Used 
- Postman
- JavaScript 
- Git 
- JSON 
- WebStorm 
## Current Test Coverage 
### Users 
- GET users list 
- GET single user 
- GET user not found negative case 
### Auth
- POST Register Successful
- POST Register Missing Password
- POST Login Successful
- POST Login Missing Password
### CRUD
- POST Create User
- PUT Update User
- PATCH Partial Update User
- DEL Delete User
## Tested Checks 
- HTTP status codes 
- Response time 
- JSON response structure 
- Positive and negative scenarios 
## Environment Variables 
The project uses the following Postman environment variables:
| Variable | Description |
|---|---|
| baseUrl | Base URL for Reqres API |
| apiKey | API key for Reqres API |

### Before running the collection, replace apiKey with your own Reqres API key in Postman.
## Test Run Result
The full Postman collection was executed successfully.
![Postman Test Run](docs/screenshots/reqres-api-tests.jpeg)
![All Tests Passed](docs/screenshots/all-tests-passed.jpeg)