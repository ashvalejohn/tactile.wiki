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

## Image
| Column Name     | Data Type     | Details                  |
| --------------- |:-------------:| ------------------------:|
| id              | integer       | not null, primary key    |
| url             | string        | not null                 |
| created_at      | datetime	  | not null                 |
| updated_at      | datetime	  | not null                 |
- has_many image_maps

## Image Map
| Column Name     | Data Type     | Details                  |
| --------------- |:-------------:| ------------------------:|
| id              | integer       | not null, primary key    |
| image_id        | integer       | not null, foreign key    |
| map             | POJO          | not null, indexed        | <-- Pojo of objects and their corresponding items
| created_at      | datetime	  | not null                 |
| updated_at      | datetime	  | not null                 |
- has_many items
- belongs_to image

## Items
| Column Name     | Data Type     | Details                  |
| --------------- |:-------------:| ------------------------:|
| id              | integer       | not null, primary key    |
| image_map_id    | integer       | not null, foreign key    |
| item_type       | string        | not null, indexed        |
| description     | string        | not null                 |
| price           | float         | not null                 |
| detail_image_url| string        | not null                 |
| created_at      | datetime	  | not null                 |
| updated_at      | datetime	  | not null                 |
- belongs_to image_map

## Cart
| Column Name     | Data Type     | Details                        |
| --------------- |:-------------:| ------------------------------:|
| id              | integer       | not null, primary key          |
| user_id         | integer       | not null, foreign key, indexed |
| item_id         | integer       | not null, foreign key, indexed |
| size            | string        | not null                       |
| quantity        | integer       | not null                       |