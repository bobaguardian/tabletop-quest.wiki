[Database Diagram](https://dbdiagram.io/embed/61d61e9f3205b45b73d8b7bf)

## `users`
| column name | data type | details |
|-------------|-----------|------------|
| id | integer | not null, primary key |
| username | varchar(25) | not null |
| email | varchar(255) | not null, unique |
| hashedPassword | STRING.BINARY | not null |
| createdAt | timestamp | not null |
| updatedAt | timestamp | not null |

## `products`
| column name | data type | details |
|-------------|-----------|------------|
| id | integer | not null, primary key |
| userId | integer | not null, foreign key |
| title | varchar(50) | not null |
| imageSrc | varchar | not null|
| description | text | not null |
| createdAt | timestamp | not null |
| updatedAt | timestamp | not null |
* `userId` references `users` table

## Starting here are tables for the bonus features

## `images`
* Refactor product: to display > 1 product image.

| column name | data type | details |
|-------------|-----------|------------|
| id | integer | not null, primary key |
| productId | integer | not null, foreign key |
| url | varchar | not null |
| createdAt | timestamp | not null |
| updatedAt | timestamp | not null |
* `productId` references `products` table

## `discussions`
| column name | data type | details |
|-------------|-----------|------------|
| id | integer | not null, primary key |
| userId | integer | not null, foreign key |
| productId | integer | not null, foreign key |
| discussion| text | not null |
| createdAt | timestamp | not null |
| updatedAt | timestamp | not null |
* `userId` references `users` table
* `productId` references `products` table

## `genres`
| column name | data type | details |
|-------------|-----------|------------|
| id | integer | not null, primary key |
| name | varchar(25) | not null |
| createdAt | timestamp | not null |
| updatedAt | timestamp | not null |

## `productGenreJoins`
| column name | data type | details |
|-------------|-----------|------------|
| id | integer | not null, primary key |
| productId | integer | not null, foreign key |
| genreId | integer | not null, foreign key |
| createdAt | timestamp | not null |
| updatedAt | timestamp | not null |
* `productId` references `products` table
* `genreId` references `genres` table

## `upvotes`
| column name | data type | details |
|-------------|-----------|------------|
| id | integer | not null, primary key |
| userId| integer | not null, foreign key |
| productId | integer | not null, foreign key |
| createdAt | timestamp | not null |
| updatedAt | timestamp | not null |
* `userId` references `users` table
* `productId` references `products` table
