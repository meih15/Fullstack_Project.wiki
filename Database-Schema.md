# Database Schema

## Users

| Column Name     | Data Type | Details                   | 
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |  
| username        | string    | not null, indexed, unique | 
| email           | string    | not null, indexed, unique |  
| session_token   | string    | not null, indexed, unique |  
| password_digest | string    | not null                  | 
| created_at      | datetime  | not null                  |  
| updated_at      | datetime  | not null                  |

+ has_many products
+ has_many cart_items
+ has_many reviews

## Products

| Column Name    | Data Type | Details                        |  
|----------------|-----------|--------------------------------|
| id             | integer   | not null, primary key          |    
| product_name   | string    | not null, indexed, unique      |    
| description    | text      | not null                       |     
| product_image  | string    | not null                       |    
| inventory      | bigint    | not null                       |    
| price_cents    | integer   | not null, default value: 0     |  
| price_currency | string    | not null, default: USD         |   
| seller_id      | bigint    | not null, indexed, foreign key |   
| category_id    | bigint    | not null, indexed, foreign key |  
| created_at     | datetime  | not null                       |  
| updated_at     | datetime  | not null                       | 

+ belongs_to seller
+ belongs_to category
+ has_many reviews

## Carts

| Column Name | Data Type | Details                        |     
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| user_id     | bigint    | not null, indexed, foreign key | 
| created_at  | datetime  | not null                       |  
| updated_at  | datetime  | not null                       |   

+ belongs_to user
   
## Cart Items
| Column Name | Data Type | Details                        | 
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |      
| cart_id     | bigint    | not null, indexed, foreign key |    
| product_id  | bigint    | not null, indexed, foreign key |    
| quantity    | bigint    | not null, default value: 1     |   
| created_at  | datetime  | not null                       |     
| updated_at  | datetime  | not null                       |   

+ belongs_to cart
+ belongs_to product

## Categories

| Column Name  | Data Type | Details                        |     
|--------------|-----------|--------------------------------|
| id           | integer   | not null, primary key          |
| category     | bigint    | not null, indexed, foreign key | 
| created_at   | datetime  | not null                       |  
| updated_at   | datetime  | not null                       |   

+ has_many products
   

## Reviews

| Column Name | Data Type | Details                        |   
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |  
| product_id  | bigint    | not null, indexed, foreign key |   
| user_id     | bigint    | not null, indexed, foreign key |   
| created_at  | datetime  | not null                       |  
| updated_at  | datetime  | not null                       |   

+ belongs_to product
+ belongs_to user



