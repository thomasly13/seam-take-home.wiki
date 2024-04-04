# Postgres Database Schema

## `posts`
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | bigint    | not null, primary key          |
| `title`              | string    | not null                       |
| `content`            | text      | not null                       |
| `author`             | string    | not null                       |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |

+ `has_many comments`

## `comments`
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | bigint    | not null, primary key          |
| `post_id`            | bigint    | not null, indexed, foreign key |
| `content`            | text      | not null                       |
| `author`             | string    | not null                       |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |

+ `post_id` references `posts`
+ index on `post_id`
+ `belongs_to posts`
