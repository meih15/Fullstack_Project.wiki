# Backend Routes

## `users`

+ `GET /api/users` - returns a list of users (for user search option)
+ `GET /api/users/:id` - returns a single user profile
+ `POST /api/users` - creates a new user
+ `PATCH /api/users/:id` - updates a user
+ `DELETE /api/users/:id` - deletes a user

## `session`
+ `GET /api/session` - returns the current user's session
+ `POST /api/session` - logs in a user
+ `DELETE /api/session` - logs out the current user

## `products`
+ `GET /api/products` - returns a list of products (filtered by params)
+ `GET /api/products/:id` - returns a single product
+ `POST /api/products` - creates a new product
+ `PATCH /api/products/:id` - updates a product
+ `DELETE /api/products/:id` - deletes a product

## `carts`

+ `GET /api/carts/:id` - returns a single cart


## `cart items`
+ `GET /api/cart_items` - returns a list of cart items
+ `GET /api/cart_items/:id` - returns a single cart item
+ `POST /api/cart_items` - creates a new cart item
+ `PATCH /api/cart_items/:id` - updates a cart item
+ `DELETE /api/cart_items/:id` - deletes a cart item

## `categories`
+ `GET /api/categories` - returns a list of categories
+ `GET /api/categories/:id` - returns a single category

## `reviews`
+ `GET /api/reviews` - returns a list of reviews
+ `GET /api/reviews/:id` - returns a single review
+ `POST /api/reviews` - creates a new review
+ `PATCH /api/reviews/:id` - updates a review
+ `DELETE /api/reviews/:id` - deletes a review