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
* `GET /api/products/:productId`: Returns Specified Product
* `GET /api/products/:productId/reviews`: Returns All Reviews for Product

`category`
* `GET /api/category/:id`: Returns a Category

`reviews`
* `POST /api/reviews`: Create a Review
* `PATCH /api/reviews/:id`: Update a Review
* `DELETE /api/reviews/:id`: Delete a Review

`cart`
* `GET /api/cart/:id`: Returns User Cart
* `POST /api/cart`: Adds Item to Cart
* `PATCH /api/cart/:id`: Update Item(s) in Cart
* `DELETE /api/cart/:id`: Delete Item(s) in Cart