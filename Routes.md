# Routes
## Frontend Routes
* `/ ` - photo roll
* `/demo` - landing page, includes demo text
* `/cart/:user_id`
* `/detail/:item_id`
* `/login`
* `/signup`

## HTML
* `GET` `/` `StaticPagesController#root`

## API Endpoints
### `images`
* `GET` `/api/images` - photo roll

### `users`
* `POST` `/api/users` - sign up

### `session`
* `POST` `/api/session` - login
* `DELETE` `/api/session` - logout

### `search`
* `GET` `/api/images` - return all image ids
* `GET` `/api/images?="search-term"` - return relevant image ids

### `item`
* `GET` `/api/items/:id` - return item information
* `POST` `/api/items/:id/cart` - add item to cart
* `DELETE` `/api/items/:id/cart` - remove item from cart

### `cart`
* `GET` `/api/cart` - return all items in cart
* `UPDATE` `/api/items/:id/cart - update item in cart