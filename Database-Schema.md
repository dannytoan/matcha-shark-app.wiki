![Screen Shot 2022-07-05 at 3 41 20 PM](https://user-images.githubusercontent.com/96567728/177428951-bdb79854-400e-430d-a56d-339878b136c7.png)

##  `users`

| column name | data type | details |
| ------- | --- | --- |
| id | integer | not null, primary key |
| first_name | string(50) | not null |
| last_name | string(50) | not null |
| username | string(40) | not null |
| email | string(100) | not null, unique |
| hashed_password | string(20) | not null, BINARY |
| created_at | date | not null |
| updated_at | date | not null |

* index on `email, unique: true`


##  `products`

| column name | data type | details |
| ------- | --- | --- |
| id | integer | not null, primary key |
| inventory | integer | not null |
| product_name| string(50) | not null |
| price | float | not null |
| description | text | not null |
| overall_rating | float | nullable |
| created_at | date | not null |
| updated_at | date | not null |


##  `reviews`

| column name | data type | details |
| ------- | --- | --- |
| id | integer | not null, primary key |
| product_id | integer | not null |
| user_id| integer | not null |
| rating | int | not null |
| recommend | boolean | not null |
| content | text | not null |
| created_at | date | not null |
| updated_at | date | not null |


##  `category`

| column name | data type | details |
| ------- | --- | --- |
| id | integer | not null, primary key |
| category_name | string(50) | not null |

***

# BONUSES

## order_item
| column name | data type | details |
| ------- | --- | --- |
| id | integer | not null, primary key |
| order_history_id | integer | not null |
| qty | integer | not null |


## order_history
| column name | data type | details |
| ------- | --- | --- |
| id | integer | not null, primary key |
| user_id | integer | not null |
| date | timestamp | not null |
