# API Backend Routes
## Products
* Any user can get a list of Products
  * `GET /api/products`

* A logged in user can create, update, and delete products that they created
  * `POST /api/products`
  * `PUT /api/products/:id`
  * `DELETE /api/products/:id`

* Any user can get a specific product
  * `GET /api/products/:id`

## Discussions
* Any user can get a list of all discussions of an associated product
  * `GET /api/products/:id/discussions`

* A logged in user can create, update, and delete discussions that they have posted
  * `POST /api/discussions`
  * `PUT /api/discussions/:id`
  * `DELETE /api/discussions/:id`
