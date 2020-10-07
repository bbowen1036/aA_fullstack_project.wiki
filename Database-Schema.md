# Postgres Database Schema

## `users`

| column name       | data type | details                   |
| :---------------- | :-------: | :------------------------ |
| `id`              |  integer  | not null, primary key     |
| `username`        |  string   | not null, indexed, unique |
| `email`           |  string   | not null, indexed, unique |
| `password_digest` |  string   | not null                  |
| `session_token`   |  string   | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

- index on `username, unique: true`
- index on `email, unique: true`
- index on `session_token, unique: true`

## `products`

| column name  | data type | details                        |
| :----------- | :-------: | :----------------------------- |
| `id`         |  integer  | not null, primary key          |
| `name`       |  string   | not null, indexed, unique      |
| `price`      |  integer  | not null                       |
| `category_id`  |  integer  | not null, indexed, foreign key   |
| `description`  |  text  | not null                        |
| `created_at` | datetime  | not null                       |
| `updated_at` | datetime  | not null                       |

- index on `name, unique: true`
- `category_id` references `categories`

## `categories`
| column name | data type | constraints         |
|-------------|-----------|---------------------|
| id          | integer   | primary key, unique |
| category    | string    | not null            |
| created_at  | datetime  | not null            |
| updated_at  | datetime  | not null            |

## `email_subscriptions`

| column name | data type | constraints         |
|-------------|-----------|---------------------|
| id          | integer   | primary key, unique |
| name        | string    | not null            |
| email       | string    | not null            |
| created_at  | datetime  | not null            |
| updated_at  | datetime  | not null            |

## `shopping_carts`

| column name | data type | constraints                    |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| user_id     | integer   | not null, indexed, foreign key |
| product_id  | integer   | not null, indexed, foreign key |
| product_quantity | integer   | not null              |
| resolved    | boolean   | not null                       |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |

- `user_id` references `users`
- `product_id` references `products`
- index on `[:product_id, :user_id], unique: true`