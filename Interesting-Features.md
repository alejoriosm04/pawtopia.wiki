### Filter products by category and related species

Allows users to filter products based on a specific category (e.g., food, toys) and related species (e.g., dogs, cats). This helps users find suitable products for their pet more efficiently.

- `ProductController (line 43 - 76).`
- `product/filter.blade.php (all file).`
- In multiple views you can access to the filters from the navbar.

### Generate recommendations for each pet

Offers personalized product recommendations based on the user’s pet type. This can include popular or suitable products according to the pet's species, brand, or category.

- `PetController.php (line 129 - 149).`
- `pet/recommendations.blade.php (all file).`

### Filter products by the brand name contained in the product name

Enables users to filter products that contain a specific brand name within the product name, making it easier to find items from a preferred brand.

- `ProductController (line 78 - 90).`
- `product/filter.blade.php (all file).`

### Favorites list for products

Users can add products to a favorites list, allowing them to save items for future purchases or quick reference.

- `UserController.php (line 131 -144).`
- `Services/FavoriteService.php (all file).`
- `In multiple views you can access to the favorite list from the navbar`