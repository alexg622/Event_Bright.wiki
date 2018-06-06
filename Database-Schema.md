
## `Users` 
| column name     | data type | details                              |
|-----------------|-----------|--------------------------------------|
| `id`              | integer   | null: false, add index, unique: true |
| `email`           | string    | null: false, add index, unique: true |
| `first_name`      | string    | null: false                          |
| `last_name`       | string    | null: false                          |
| `password_digest` | string    | null: false                          |
| `session_toke`    | string    | null: false, add index, unique: true |
| `updated_at`      | datetime  | null: false                          |
| `created_at`      | datetime  | null: false                          |
|                 |           |                                      |
- index on `email`, unique: true
- index on `session_token`, unique: true


## `Tickets`
| column name | data type | details                             |
|-------------|-----------|-------------------------------------|
| `id`          | integer   | null: false, primary key            |
| `user_id`     | integer   | null: false, add index, foreign key |
| `event_id`    | integer   | null: false, add index, foreign key |
| `updated_at`  | datetime  | null: false                         |
| `created_at`  | datetime  | null: false                         |
- `user_id` references user
- `event_id` references event
- index on `user_id`
- index on `event_id`


## `Categories`
| column name | data type | details                              |
|-------------|-----------|--------------------------------------|
| `id`          | integer   | null: false, primary key             |
| `type`        | string    | null: false, add index, unique: true |
| `image_url`   | string    | null: false                          |
| `updated_at`  | datetime  | null: false                          |
| `create_at`   | datetime  | null: false                          |
- index on `type`, unique: true


## `Events`


| column name | data type | details                              |
|-------------|-----------|--------------------------------------|
| `id`          | integer   | null: false, primary key             |
| `title`       | string    | null: false, add index, unique: true |
| `img_url`     | string    | null: false                          |
| `start_time`  | datetime  | null: false                          |
| `end_time`    | datetime  | null: false                          |
| `address`     | string    | null: false                          |
| `city`        | string    | null: false                          |
| `zipcode`     | string    | null: false                          |
| `price`       | float     | null: false                          |
| `details`     | text      | null: false                          |
| `user_id`     | integer   | null: false, add index, foreign key  |
| `created_at`  | datetime  | null: false                          |
| `updated_at`  | datetime  | null: false                          |
- `user_id` references the user that created the event
- index on `user_id`


## `Tags`
| column name | data type | details                  |
|-------------|-----------|--------------------------|
| `id`          | integer   | null: false, primary key |
| `event_id`    | integer   | null: false, add index   |
| `category_id` | integer   | null: false, add index   |
| `created_at`  | datetime  | null: false              |
| `updated_at`  | datetime  | null: false              |
- `event_id` references event 
- `category_id` references category 
- index on `event_id` 
- index on `category_id` 

## `Bookmarks` 
| column name | data type | detials                  |
|-------------|-----------|--------------------------|
| `id`          | integet   | null: false, primary key |
| `user_id`     | integer   | null: false, add index   |
| `event_id`    | integer   | null: false, add index   |
| `created_at`  | datetime  | null: false              |
| `updated_at`  | datetime  | null: false              |
- `user_id` references user
- `event_id` references event 
- index on `user_id` 
- index on `event_id`