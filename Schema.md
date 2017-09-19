# Schema

 ## ``` users ```

| column name | data type | details |
| ----------- | --------- | ------- |
| id | integer | not null, primary key |
| username | string | not null, indexed |
| email | string | not null, indexed, unique |
| img_url | string | not null |
| instrument | string | not null |
| looking_for | string | not null |
| age | string | not null |
| gender | string | not null |
| city | string | not null |
| password_digest | string | not null |
| session_token | string | not null |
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
| user_id | integer | not null |
| answer_id | integer | not null |
|created_at | datetime | not null |
|updated_at | datetime | not null |

 ## ``` messages ```

| column name | data type | details |
| ----------- | --------- | ------- |
| id | integer | not null, primary key |
| conversation_id | integer | not null |
| user_id | string| not null |
| message_body | string | not null |
|created_at | datetime | not null |
|updated_at | datetime | not null |

 ## ``` conversations ```

| column name | data type | details |
| ----------- | --------- | ------- |
| id | integer | not null, primary key |
| first_user_id | integer | not null |
| second_user_id | string| not null |
| messages | string | not null |
|created_at | datetime | not null |
|updated_at | datetime | not null |