# Backend Routes

## HTML
* `GET /` - `StaticPagesController#root`

## API Endpoints

`users`
* `GET /api/users`: Returns (Current) User Information
* `POST /api/users`: Sign Up
  * `cart`
    * `GET /api/users/:user_id/cart/:id`: Returns User Cart

`session`
* `POST /api/session`: Login
* `DELETE /api/session`: Logout

`products`
* `GET /api/products`: Returns All Products
* `GET /api/products/:product_id`: Returns Specified Product
* `GET /api/products/:product_id/reviews`: Returns All Reviews for Product
* `GET /api/products/:product_id/category`: Returns Product Category

`category`
* `GET /api/category/:id`: Returns a Category

`reviews`
* `POST /api/reviews`: Create a Review
* `PATCH /api/reviews/:id`: Update a Review
* `DELETE /api/reviews/:id`: Delete a Review

`cart`
* `POST /api/cart/:id`: Adds Item to Cart
* `PATCH /api/cart/:id`: Update Item(s) in Cart
* `DELETE /api/cart/:id`: Delete Item(s) in Cart
