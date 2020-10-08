# Backend Routes

## HTML

+ `GET /` `StaticPagesController#root`

## API Endpoints
---
### `users`
+ `POST /api/users` - sign up a new user
+ `GET /api/users` - returns the user information including unresolved shopping cart session
---
### `session`
+ `POST /api/session` - log in
+ `DELETE /api/session` - log out
---
### `categories`
+ `GET /api/categories` - index page for all categories
+ `GET /api/categories/:id` - show page for selected category
---
### `products`
+ `GET /api/products` - returns information for all products
+ `GET /api/products/:id` - returns all information for a specific product
---
### `email_subscriptions`
+ `POST /api/email_subscriptions` - subscribes user to mailing list 
+ `PATCH /api/email_subscriptions/:id` - edits user's mailing list information
+ `DELETE /api/email_subscriptions/:id` - removes user from mailing list
---
