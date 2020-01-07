# Users
| Users      | Data Type         | Constraints  |
| ------------- |:-------------:| -----:|
| `username`     | string        | null: false, index |
|`email`         | string        | null: true |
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
|`id`           | integer | null: false, primary_key , index|

# Book Shelves
|Book Shelf| Data Type| Constraints|
|----------|:---------:|-----------:|
|`userId`| integer .  | null: false, foreign_key|
|`id`     | integer     | null: false, primary_key, index|
|`bookId`| integer .   | null: false, foreign_key|

# Reviews
|Review| Data Type | Constraints|
|------|:----------:| ----------:|
|`userId`| integer | null:false, foreign_key|
|`bookId`| integer | null: false, foreign_key|
|`id`| integer      | null:false, primary_key, index|
|`rating`|integer . | optional: true, inclusion: 1..5|
|`body` . | text .  | optional: true|
