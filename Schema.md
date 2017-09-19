# Schema

 ## ``` users ```

| column name | data type | details |
| ----------- | --------- | ------- |
| id | integer | not null, primary key |
| username | string | not null, indexed |
| email | string | not null, indexed, unique |
| img_url | string | not null |
| profile_url | string | not null |
| instrument | string | not null |
| looking_for | string | not null |
| age | string | not null |
| gender | string | not null |
| 
| password_digest | string | not null |
| session_token | string | not null |
|created_at | datetime | not null |
|updated_at | datetime | not null |

 ## ``` profile ```

| column name | data type | details |
| ----------- | --------- | ------- |
| id | integer | not null, primary key |
| user_id | integer | not null |
| img_url | string | not null |
| about_me | string | not null |
| instrument | string | not null |
| gender | string | not null |
| age | integer | not null null |
| city | float | not null |
| looking_for | string | not null |
|created_at | datetime | not null |
|updated_at | datetime | not null |


 ## ``` questions ```

| column name | data type | details |
| ----------- | --------- | ------- |
| id | integer | not null, primary key |
| question_body | string | not null, indexed |
|created_at | datetime | not null |
|updated_at | datetime | not null |

 ## ``` answers ```

| column name | data type | details |
| ----------- | --------- | ------- |
| id | integer | not null, primary key |
| question_id | integer | not null |
| answer_text | string | not null |
|created_at | datetime | not null |
|updated_at | datetime | not null |

 ## ``` user_answers ```

| column name | data type | details |
| ----------- | --------- | ------- |
| id | integer | not null, primary key |
| question_id | integer | not null |
| user_id | string| not null |
|created_at | datetime | not null |
|updated_at | datetime | not null |

 ## ``` messages ```

| column name | data type | details |
| ----------- | --------- | ------- |
| id | integer | not null, primary key |
| conversation_id | integer | not null |
| user_id | string| not null |
|created_at | datetime | not null |
|updated_at | datetime | not null |

