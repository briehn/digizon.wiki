# `users`

| column name  | data type | details  |
| ------------- | ------------- | ------------- |
| `id` | integer | not null, primary key  |
| `name` | string  | not null, indexed, unique |
| `email`  | string | not null, indexed, unique  |
| `password_digest`  | string    | not null  |
| `session_token`  | string    | not null, indexed, unique  |
| `created_at`  | datetime  | not null |
| `updated_at`  | datetime  | not null  |

**Notes**
* index on `username, unique: true`
* index on `email, unique: true`
* index on `session_token, unique: true`
* `has_one cart`
* `has_many reviews`

***

# `products`

| column name  | data type | details  |
| ------------- | ------------- | ------------- |
| `id` | integer | not null, primary key  |
| `name` | string | not null|
| `description` | text | not null|
| `category`  | string    | not null, indexed |
| `price` | float | not null |
| `created_at`  | datetime  | not null |
| `updated_at`  | datetime  | not null  |

**Notes**
* index on `category`
* `has_many reviews`

***

# `cart`

| column name  | data type | details  |
| ------------- | ------------- | ------------- |
| `id` | integer | not null, primary key  |
| `user_id` | integer | not null, indexed, foreign key |
| `product_id`| integer | not null, indexed, foreign key |
| `quantity` | integer | not null |
| `created_at`  | datetime  | not null |
| `updated_at`  | datetime  | not null  |

**Notes**
* index on `user_id`
* index on `product_id`
* `belongs_to products`
* `belongs_to user`
* `user_id` references `users`
* `product_id` references `products`

***

# `reviews`

| column name  | data type | details  |
| ------------- | ------------- | ------------- |
| `id `| integer | not null, primary key  |
| `author_id` | integer | not null, indexed, foreign key |
| `product_id` | integer | not null, indexed, foreign key  |
| `headline`  | text | not null  |
| `body`  | text | not null  |
| `rating` | integer | not null  |
| `created_at`  | datetime  | not null |
| `updated_at`  | datetime  | not null  |

**Notes**
* index on `author_id`
* index on `product_id`
* `author_id` references `users`
* `product_id` references `products`
* `belongs_to author`
* `belongs_to product`
