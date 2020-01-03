# Users
| Users      | Data Type         | Constraints  |
| ------------- |:-------------:| -----:|
| `username`     | string        | null: false |
|`email`         | string        | optional: true |
| `password_digest`| string     |   null: false |
| `session_token` | string      |    null:false|
| `id`             | integer | null: false, primary key|

# Books

|Book| Data Type| Constraints|
|----|:--------:|------------:|
|`title`| string | null: false|
|`author`|string| null: false|
|`category`| string| null: false|
|`read`| boolean| false|
|`currently_reading` | boolean| false|
|`want_to_read` | boolean| false|
|`review_id` .  | integer| null: false|, foreign_key|
|`id`           | integer | null: false, primary_key|

# Book Shelves
|Book Shelf| Data Type| Constraints|
|----------|:---------:|-----------:|
|`user_id`| integer .  | null: false, foreign_key|
|`id`     | integer     | null: false, primary_key|
|`book_id`| integer .   | null: false, foreign_key|

# Reviews
|Review| Data Type | Constraints|
|------|:----------:| ----------:|
|`user_id`| integer | null:false, foreign_key|
|`id`| integer      | null:false, primary_key|
|`rating`|integer . | optional: true, inclusion: 1..5|
|`body` . | text .  | optional: true|
