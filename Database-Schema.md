# Database Schema

## `users`

| Column Name      | Data Type | Details                   | 
|----------------- |-----------|---------------------------|
| `id`             | integer   | not null, primary key     |  
| `username`       | string    | not null, indexed, unique | 
| `email`          | string    | not null, indexed, unique |  
| `session_token`  | string    | not null, indexed, unique |  
| `password_digest`| string    | not null                  | 
| `created_at`     | datetime  | not null                  |  
| `updated_at`     | datetime  | not null                  |

+ `has_many` products
+ `has_many` cart_items
+ `has_many` reviews

## `products`

| Column Name      | Data Type | Details                        |  
|----------------  |-----------|--------------------------------|
| `id`             | integer   | not null, primary key          |    
| `product_name`   | string    | not null, indexed, unique      |    
| `description`    | text      | not null                       |
| `category`       | string    | not null, indexed,             |      
| `product_image`  | string    | not null                       |    
| `inventory`      | bigint    | not null                       |    
| `price`          | float     | not null, default value: 0.00  |    
| `seller_id`      | bigint    | not null, indexed, foreign key |   
| `category_id`    | bigint    | not null, indexed, foreign key |  
| `created_at`     | datetime  | not null                       |  
| `updated_at`     | datetime  | not null                       | 

+ `belongs_to` seller
+ `belongs_to` category
+ `has_many` reviews

## `carts`

| Column Name   | Data Type | Details                        |     
|-------------  |-----------|--------------------------------|
| `id`          | integer   | not null, primary key          |
| `user_id`     | bigint    | not null, indexed, foreign key | 
| `created_at`  | datetime  | not null                       |  
| `updated_at`  | datetime  | not null                       |   

+ `belongs_to` user
   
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

  
## `reviews`

| Column Name   | Data Type | Details                        |   
|-------------  |-----------|--------------------------------|
| `id`          | integer   | not null, primary key          |  
| `product_id`  | bigint    | not null, indexed, foreign key |   
| `user_id`     | bigint    | not null, indexed, foreign key |   
| `created_at`  | datetime  | not null                       |  
| `updated_at`  | datetime  | not null                       |   

+ `belongs_to` product
+ `belongs_to` user



