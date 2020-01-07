# Users
| Users      | Data Type         | Constraints  |
| ------------- |:-------------:| -----:|
| `username`     | string        | null: false |
|`email`         | string        | optional: true |
| `passwordDigest`| string     |   null: false |
| `sessionToken` | string      |    null:false|
| `id`             | integer | null: false, primary key|

# Books

|Book| Data Type| Constraints|
|----|:--------:|------------:|
|`title`| string | null: false|
|`author`|string| null: false|
|`category`| string| null: false|
|`read`| boolean| false|
|`currentlyReading` | boolean| false|
|`wantToRead` | boolean| false|
|`id`           | integer | null: false, primary_key|

# Book Shelves
|Book Shelf| Data Type| Constraints|
|----------|:---------:|-----------:|
|`userId`| integer .  | null: false, foreign_key|
|`id`     | integer     | null: false, primary_key|
|`bookId`| integer .   | null: false, foreign_key|

# Reviews
|Review| Data Type | Constraints|
|------|:----------:| ----------:|
|`userId`| integer | null:false, foreign_key|
|`bookId`| integer | null: false, foreign_key|
|`id`| integer      | null:false, primary_key|
|`rating`|integer . | optional: true, inclusion: 1..5|
|`body` . | text .  | optional: true|
