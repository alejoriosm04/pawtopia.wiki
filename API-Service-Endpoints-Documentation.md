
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
    "id": 11,
    "name": "Taste of the Wild - Pacific Stream",
    "description": "Grain-free dog food with plenty of fresh salmon as the sole source of animal protein, with highly-digestible sweet potato and ideal even for more sensitive dogs. Made in the USA",
    "price": 18.19,
    "image": "https://storage.googleapis.com/pawtopia-bucket/6739267155d45.png",
    "category": "Food",
    "species": "Dog",
    "link": "http://pawtopia.sytes.net/products/11"
  },
  {
    "id": 12,
    "name": "Trixe Natura Small Pet House",
    "description": "Small pet hutch made from weather-resistent, varnished pine wood with a removable base tray. Ideal for use outdoors in a run.",
    "price": 69.98,
    "image": "https://storage.googleapis.com/pawtopia-bucket/67392989d64ba.png",
    "category": "Hutches",
    "species": "Small Pet",
    "link": "http://pawtopia.sytes.net/products/12"
  }
]
```

## Implementation Details

### Additional Information

#### Image Hosting

- All product images are uploaded to a Google Cloud Storage bucket named `pawtopia-bucket`.
- The images are **publicly accessible**, ensuring that users and clients can retrieve them without any authentication.

#### Direct Product Links

- The `link` attribute in the product data provides a direct URL to the product's page on the website.
- This allows for seamless navigation from the API data to the web interface for more detailed information.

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
```