# Database Schema

## `users`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `email`           | string    | not null, indexed, unique |
| `first_name`      | string    | not null, foreign key     |
| `last_name`       | string    | not null, foreign key     |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

+ index on `email, unique: true`
+ index on `session_token, unique: true`


## `packs` 
| column name         | data type | details                   |
|:--------------------|:---------:|:--------------------------|
| `id`                | integer   | not null, primary key     |
| `name`              | string    | not null                  |
| `pack_leader`       | integer   | not null                  |
| `members`           | array     | not null                  |
| `date`              | datetime  | not null                  |
| `[schedule]`        | array     | not null                  |
| `[expense]`         | array     | not null                  |
| `created_at`        | datetime  | not null                  |
| `updated_at`        | datetime  | not null                  |

+ has_many Schedules
+ has_many Expenses

## `schedules`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `pack_id`         | integer   | not null, foreign key     |
| `title`           | string    | not null                  |
| `description`     | string    | not null                  |
| `[event]`         | array     | not null                  |
| `date`            | datetime  | not null                  |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

+ index on `pack_id`
+ belongs to pack


## `events` 
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `title`           | string    | not null                  | 
| `description`     | string    |                           | 
| `address`         | string    |                           |
| `cost`            | float     | not null                  |
| `time`            | datetime  | not null                  |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |


## `recommendations` 
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `title`           | string    | not null                  | 
| `address`         | string    | not null                  |
| `time`            | datetime  | not null                  |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |


## `expenses` 
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `title`           | string    | not null                  | 
| `pack_id`         | integer   | not null                  |
| `spotter_id`      | integer   | not null                  |
| `chargee_ids`     | array     | not null                  |
| `category`        | string    | not null                  |
| `amount`          | float     | not null                  |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

+ index on `pack_id`
+ belongs to pack


## `photos` 
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `title`           | string    | not null                  | 
| `author_id`       | integer   | not null                  |
| `pack_id`         | integer   | not null                  |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

+ index on `author_id`
+ index on `pack_id`
+ belongs to author 
+ belongs to pack 


## `videos` 
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `title`           | string    | not null                  | 
| `author_id`       | integer   | not null                  |
| `pack_id`         | integer   | not null                  |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

+ index on `author_id`
+ index on `pack_id`
+ belongs to author 
+ belongs to pack 