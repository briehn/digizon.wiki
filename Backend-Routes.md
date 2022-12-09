# Backend Routes

## HTML
* `GET /` - `StaticPagesController#root`

## API Endpoints

`users`
* `GET /api/users`: Returns (Current) User Information
* `POST /api/users`: Sign Up

`session`
* `POST /api/session`: Login
* `DELETE /api/session`: Logout

`products`
* `GET /api/products`: Returns All Products
* `GET /api/products/:product_id`: Returns Specified Product
* `GET /api/products/:product_id/reviews`: Returns All Reviews for Product
* `GET /api/products/:product_id/category`: Returns Product Category

`reviews`
* `POST /api/reviews`: Create a Review
* `PATCH /api/reviews/:id`: Update a Review
* `DELETE /api/reviews/:id`: Delete a Review

`cart`
* `GET /api/cart/:user_id`: Returns User Cart
* `POST /api/cart/:user_id`: Adds Item to Cart
* `PATCH /api/cart/:user_id`: Update Item(s) in Cart
* `DELETE /api/cart/:user_id`: Delete Item(s) in Cart
