# Database Schema

## `users`

| Column Name      | Data Type | Details                   | 
|----------------- |-----------|---------------------------|
| `id`             | integer   | not null, primary key     |  
| `name`           | string    | not null, indexed, unique |
| `phone_number`   | string    | indexed, unique           | 
| `email`          | string    | not null, indexed, unique |  
| `session_token`  | string    | not null, indexed, unique |  
| `password_digest`| string    | not null                  | 
| `created_at`     | datetime  | not null                  |  
| `updated_at`     | datetime  | not null                  |

+ `has_many` products
+ `has_many` reviews
+ `has_one` cart
+ index on `username, unique: true`
+ index on `email, unique: true`
+ index on `session_token, unique: true`
+ index on `password_digest, unique: true`

## `products`

| Column Name      | Data Type | Details                        |  
|----------------  |-----------|--------------------------------|
| `id`             | integer   | not null, primary key          |    
| `product_name`   | string    | not null, indexed, unique      |    
| `description`    | text      | not null                       |
| `category`       | string    | not null                       |      
| `product_image`  | string    | not null                       |    
| `inventory`      | bigint    | not null                       |    
| `price`          | float     | not null, default value: 0.00  |    
| `seller_id`      | bigint    | not null, indexed, foreign key |   
| `created_at`     | datetime  | not null                       |  
| `updated_at`     | datetime  | not null                       | 

+ `belongs_to` seller
+ `has_many` reviews
+ `seller_id` references `users`
+ index on `product_name, unique: true`
+ index on `seller_id, unique: true, foreign_key: true`

## `carts`

| Column Name   | Data Type | Details                        |     
|-------------  |-----------|--------------------------------|
| `id`          | integer   | not null, primary key          |
| `user_id`     | bigint    | not null, indexed, foreign key | 
| `created_at`  | datetime  | not null                       |  
| `updated_at`  | datetime  | not null                       |   

+ `belongs_to` user
+ `user_id` references `users`
+ index on `user_id, unique: true, foreign_key: true`
   
## `cart_items`
| Column Name   | Data Type | Details                        | 
|-------------  |-----------|--------------------------------|
| `id`          | integer   | not null, primary key          |      
| `cart_id`     | bigint    | not null, indexed, foreign key |    
| `product_id`  | bigint    | not null, indexed, foreign key |    
| `quantity`    | bigint    | not null, default value: 1     |   
| `created_at`  | datetime  | not null                       |     
| `updated_at`  | datetime  | not null                       |   

+ `belongs_to` cart
+ `belongs_to` product
+ `cart_id` references `carts`
+ `product_id` references `products`
+ index on `cart_id, unique: true, foreign_key: true`
+ index on `product_id, unique: true, foreign_key: true`

  
## `reviews`

| Column Name   | Data Type | Details                        |   
|-------------  |-----------|--------------------------------|
| `id`          | integer   | not null, primary key          |  
| `product_id`  | bigint    | not null, indexed, foreign key |   
| `user_id`     | bigint    | not null, indexed, foreign key | 
| `rating`      | integer   | not null                       | 
| `review`      | text      |                                |
| `created_at`  | datetime  | not null                       |  
| `updated_at`  | datetime  | not null                       |   

+ `belongs_to` product
+ `belongs_to` user
+ `product_id` references `products`
+ `user_id` references `users`
+ index on `product_id, unique: true, foreign_key: true`
+ index on `username, unique: true, foreign_key: true`



