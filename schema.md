# Users
| Users      | Data Type         | Constraints  |
| ------------- |:-------------:| -----:|
| `first_name`     | string        | null: false |
| `last_name`     | string        | null: false |
|`email`         | string        | null: true, index |
| `password_digest`| string     |   null: false |
| `session_token` | string      |    null:false, index|
| `id`             | integer | null: false, primary key, index|

# Books

|Book| Data Type| Constraints|
|----|:--------:|------------:|
|`title`| string | null: false|
|`author`|string| null: false|
|`genre`| string| null: false|
|`read`| boolean| false|
|`currently_reading` | boolean| false|
|`want_to_read` | boolean| false|
|`id`           | integer | null: false, primary_key , index|

# Book Shelves
|Book Shelf| Data Type| Constraints|
|----------|:---------:|-----------:|
|`user_id`| integer   | null: false, foreign_key, index|
|`name` | `string` | null: false,
|`id`     | integer     | null: false, primary_key, index|
|`book_id`| integer    | null: false, foreign_key, index|

# Library
|Library| Data Type|Constraints|
|--------|:-------:| ---------:|
|`book_id`|integer|null: false, foreign_key, index|
|`shelf_id`|integer|null: false, foreign_key, index|
|`id`| integer| null: false, primary_key, index|


# Reviews
|Review| Data Type | Constraints|
|------|:----------:| ----------:|
|`user_id`| integer | null:false, foreign_key, index|
|`book_id`| integer | null: false, foreign_key, index|
|`id`| integer      | null:false, primary_key, index|
|`rating`|integer  | optional: true, inclusion: 1..5|
|`body`  | text  | optional: true|
