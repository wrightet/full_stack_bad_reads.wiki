
| Users      | data type         | constraints  |
| ------------- |:-------------:| -----:|
| username      | string        | null: false |
| password_digest| string     |   null: false |
| session_token | string      |    null:false|
| 

|recommendations| data type |constraints |
|---------------|:----------:| ----------:|
|user_id        | integer  | null: false|
|title          | string   | null: false |
|author         | string  | null:  false|
| genre         | string   | optional |

|book| data type| constraints|
|----|:--------:|------------:|
|title| string | null: false|
|author|string| null: false|
|read| boolean| false|
|currently_reading | boolean| false|
|want_to_read | boolean| false|
|recommended | boolean | true|
|recommendation_id| integer| null: false|
