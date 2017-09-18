# React Component Hierarchy
## Functional Component Hierarchy
+ Root
  + App
    + NavBar
    + Main Page
    + Footer
## NavBar
+ NavBar
  + Components:
    SessionButtonsContainer + SessionButtons
      State: session
## Questions
+ QuestionsIndexContainer + QuestionsIndex
  + Route: /#/questions
  + State: questions, users
  + Components:
    + QuestionIndexItem
      + State: questions[:id], users[:id], ui
+ QuestionFormContainer + QuestionForm
  + Route: /#/questions/new
  + State: errors.questionForm

## Users
+ UsersIndexContainer + UsersIndex
  + Route: /#/users/browse
  + Components:
    + UserIndexItem
      + State: users[:id], ui

+ SearchPreferencesContainer + UsersIndex
  + Route: /#/users/browse
  + Components:
    + UsersIndexItem
    + State: users[:id], ui
## Profile
+ ProfileContainer + Profile
  + Route:/#/users/:userId
  + State: questions, users
  + Components:
    + Profile
    + Detail
## Session
+ SessionFormContainer + SessionForm
  + Route: /#/login and ?#/signup
  + State: errors.login
## UsersSearch
+ UserSearchIndexContainer + UserSearchIndex
  + Route: /#/
  + State: ui
  + Components:
    + UserSearchIndexItem
    + State: none

  