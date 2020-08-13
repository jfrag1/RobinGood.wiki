# Postgres Database Schema

## **`users`**

| **column name** | **data type** | **details** |
|:-----------------|:---------------:|:-------------|
| `id`            | integer       | not null, primary key |
| `username`      | string        | not null, unique, indexed |
| `password_digest` | string        | not null    |
| `session_token`  | string        | not null, unique, indexed |
| `buying_power` (in cents)  | integer       | not null |
| `created_at`    | datetime      | not null |
| `updated_at`    | datetime      | not null |

* index on `username, unique: true`
* index on `session_token, unique: true`


## **`assets`**

| **column name** | **data type** | **details** |
|:-----------------|:---------------:|:-------------|
| `id`            | integer       | not null, primary key |
| `company_name`  | string        | not null, unique, indexed |
| `ticker_symbol` | string        | not null, unique, indexed |
| `created_at`    | datetime      | not null |
| `updated_at`    | datetime      | not null |

* index on `company_name, unique: true`
* index on `ticker_symbol, unique: true`

## **`holdings`**

| **column name** | **data type** | **details** |
|:-----------------|:---------------:|:-------------|
| `id`            | integer       | not null, primary key |
| `user_id`      | integer       | not null, indexed, foreign key |
| `asset_id`      | integer       | not null, indexed, foreign key |
| `quantity`      | integer       | not null |
| `created_at`    | datetime      | not null |
| `updated_at`    | datetime      | not null |

* `user_id` references `users`
* `asset_id` references `assets`
* index on `[:owner_id, :asset_id], unique: true`
* entries with a quantity of 0 indicate that the asset is being watched, not owned