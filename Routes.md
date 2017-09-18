# Routes
## API Endpoints

### ``` users ```
+ GET /api/users - returns the user information for the User Search feature, and for search preferences
+ POST /api/users - sign up
### ``` questions ```
+ GET /api/questions - returns an index of questions answered
+ POST /api/questions/:questionId - form for answering questions
### ``` messages ```
+ GET /api/messages - reads messages
+ POST /api/messages - sends messages

## Frontend Routes
+ /
+ /login
+ /signup
+ /browse
+ /users/:userId
+ /questions
+ /questions/questionId
+ /messages
