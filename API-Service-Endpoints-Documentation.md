
## API Documentation

### Introduction

This section provides detailed information about the available API endpoints for interacting with the `Product` resource.

### Endpoints

#### 1. Get All Products

**Endpoint**: `GET /api/products`  
**Description**: Fetch a list of all products.  

```bash
http://pawtopia.sytes.net/api/products
```
##### Example Response:

```json
[
    {
        "id": 1,
        "name": "Dog Food",
        "price": 20.99,
        "category": "Food",
        "created_at": "2024-11-14T12:00:00Z",
        "updated_at": "2024-11-14T12:00:00Z"
    },
    {
        "id": 2,
        "name": "Cat Toy",
        "price": 5.99,
        "category": "Toys",
        "created_at": "2024-11-14T12:00:00Z",
        "updated_at": "2024-11-14T12:00:00Z"
    }
]
```

#### 2. Get Product by ID

**Endpoint**: `GET /api/products/{id}`  
**Description**: Fetch a specific product by its ID.  

```bash
http://pawtopia.sytes.net/api/products/{id}
```

##### Example Response:

```json
{
    "id": 1,
    "name": "Dog Food",
    "price": 20.99,
    "category": "Food",
    "created_at": "2024-11-14T12:00:00Z",
    "updated_at": "2024-11-14T12:00:00Z"
}
```

### Implementation Details

#### Controller: `ProductApiController`

The `ProductApiController` is responsible for handling API requests related to products. It is located in the `app/Http/Controllers/Api` directory.

#### Methods:

1. **index()**:
   - Retrieves all products from the database.
   - Returns a JSON response using `ProductResource`.

2. **show($id)**:
   - Fetches a specific product by its ID.
   - Returns a JSON response using `ProductResource`.
   - Throws a `ModelNotFoundException` if the product does not exist.

#### Routes

The API routes are defined in `routes/api.php`:

```php
Route::get('/products', 'App\Http\Controllers\Api\ProductApiController@index')->name('api.product.index');
Route::get('/products/{id}', 'App\Http\Controllers\Api\ProductApiController@show')->name('api.product.show');
```