# Database Schema

## Users
| Column Name     | Data Type     | Details                  |
| --------------- |:-------------:| ------------------------:|
| id              | integer       | not null, primary key    |
| email           | string        | not null, indexed, unique|
| password_digest | string        | not null, indexed        |
| session_token   | string	  | not null, indexed, unique|
| created_at      | datetime	  | not null                 |
| updated_at      | datetime	  | not null                 |

## Images
| Column Name     | Data Type     | Details                  |
| --------------- |:-------------:| ------------------------:|
| id              | integer       | not null, primary key    |
| image_url       | string        | not null                 |
| created_at      | datetime	  | not null                 |
| updated_at      | datetime	  | not null                 |


## Image Maps
| Column Name     | Data Type     | Details                  |
| --------------- |:-------------:| ------------------------:|
| id              | integer       | not null, primary key    |
| item_id         | integer       | not null, foreign key    |
| image_id        | integer       | not null, foreign key    |
| coords          | []string      | not null                 |

## Items
| Column Name     | Data Type     | Details                  |
| --------------- |:-------------:| ------------------------:|
| id              | integer       | not null, primary key    |
| item_image_url  | string        | not null                 |
| description     | string        | not null                 |
| price           | float         | not null                 |
| sizes           | []string      | not null                 |
| created_at      | datetime	  | not null                 |
| updated_at      | datetime	  | not null                 |

## Cart Items
| Column Name     | Data Type     | Details                        |
| --------------- |:-------------:| ------------------------------:|
| id              | integer       | not null, primary key          |
| user_id         | integer       | not null, foreign key, indexed |
| item_id         | integer       | not null, foreign key, indexed |
| size            | string        | not null                       |
| quantity        | integer       | not null                       |