# User Management API Testing

## Project Overview
This project focuses on testing User Management APIs using Postman. It includes positive and negative API test scenarios with JavaScript assertions.

## Tools & Technologies
- Postman
- REST API
- JavaScript
- JSON
- GitHub

## API Base URL
https://jsonplaceholder.typicode.com

## Test Cases

| Test Case | Method | Endpoint | Purpose |
|---|---|---|---|
| TC01 - Get User | GET | /users/1 | Verify user details |
| TC02 - Create User | POST | /users | Verify user creation |
| TC03 - Update User | PUT | /users/1 | Verify user update |
| TC04 - Delete User | DELETE | /users/1 | Verify delete response |
| TC05 - Invalid User | GET | /users/999999 | Verify invalid user response |

## Testing Features
- HTTP status code validation
- Response body validation
- User ID validation
- Name and email validation
- Response time validation
- Positive and negative test scenarios

## How to Run
1. Download or clone this repository.
2. Open Postman.
3. Import the Postman Collection JSON file.
4. Open individual test cases.
5. Click Send.
6. Check the Test Results.

## Note
This project uses JSONPlaceholder, a fake online REST API for testing and learning. Create, update and delete operations do not permanently modify a real database.

## Author
Vivek Kuyte

GitHub: https://github.com/Vivekkuyte
