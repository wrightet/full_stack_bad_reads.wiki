# Users
| Users      | data type         | constraints  |
| ------------- |:-------------:| -----:|
| `username`     | string        | null: false |
|`email`         | string        | optional: true |
| `password_digest`| string     |   null: false |
| `session_token` | string      |    null:false|
| `id`             | integer | null: false, primary key|
# Recommendations

|recommendations| data type |constraints |
|---------------|:----------:| ----------:|
|`user_id`        | integer  | null: false, foreign_key|
|`title`          | string   | null: false |
|`author`         | string  | null:  false|
| `genre`         | string   | optional |
|`id`            | integer  | null: false, primary_key|

# Books

|book| data type| constraints|
|----|:--------:|------------:|
|`title`| string | null: false|
|`author`|string| null: false|
|`category`| string| null: false|
|`read`| boolean| false|
|`currently_reading` | boolean| false|
|`want_to_read` | boolean| false|
|`recommended` | boolean | true|
|`recommendation_id`| integer| null: false, foreign_key|
|`id`           | integer | null: false, primary_key|
