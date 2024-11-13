[//]: # "Defina en esta página las reglas que usted considera esenciales de programación en su proyecto Laravel. Divida las reglas por categorías (reglas para controladores, para modelos, para vistas, para rutas, etc). Ejemplo de reglas esenciales: (i) nunca haga un “echo” en un controlador. (ii) Toda ruta debe estar asociada a un controlador. (iii) Toda vista debe extender del layout app. (iv) Todas las vistas deben ser Blade. (v) nunca abra y cierre php dentro de las vistas. Etc. Nota: Si un compañero envía un push que no siga las reglas definidas en las 2 páginas anteriores, remítalo a esa documentación."

## Laravel Project Style Guide

### Controllers
- **Return and parameter types**: Every method must declare return types, and parameters must specify their data types.
- **No `echo` or `dd()`**: Avoid using `echo` or `dd()` inside controller methods.
- **View data**: Use `$viewData` to pass information to views.
- **Session data**: Utilize session variables to send messages or alerts to the view.
- **Reusable Logic**: Keep your controllers focused on handling HTTP requests. Avoid placing complex or repetitive business logic directly within controllers. Instead, delegate this logic to dedicated classes, such as **service classes**, **repositories**, or **helper classes**. These classes can be reused across multiple controllers, making your code more modular and easier to maintain.
- **Single Responsibility**: Each controller should focus solely on handling a specific type of request related to a single resource or functionality. For example, a `UserController` should only contain methods related to user management (like `create`, `update`, `delete`, etc.). Avoid adding unrelated logic to a controller to keep it simple and focused, following the **Single Responsibility Principle**. This reduces complexity and makes controllers easier to test and modify.
- **Error handling**: Handle errors gracefully and return informative messages to users.
- **Translations**: Implement language files for any text output.

### Models
- **Attributes**: Define class attributes using proper documentation. Separate primitive and non-primitive attributes with a space.
  ```php
  /**
   * $this->attributes['id'] - int - contains the primary key
   * $this->attributes['name'] - string - contains the name
   * $this->orders - Order[] - contains associated orders
   */
  ```
- **No setters for IDs**: Avoid using setters for primary keys like `id`.
- **Getters for timestamps**: Always create getters for `created_at` and `updated_at`.
- **Relations**: Implement relationships using Eloquent’s `belongsTo`, `hasMany`, or `hasOne`.
- **Encapsulation**: Use accessors and mutators for processing field values.
- **Mass assignment**: Protect against mass assignment vulnerabilities using `$fillable` or `$guarded` attributes.

### Views
- **Blade templating**: Use `.blade.php` for all views. Avoid using raw PHP tags.
- **Getters**: Access object attributes via getters, e.g., `$pet->getId()`.
- **Layouts**: All views should extend `layouts.app`, except for admin views, which extend `layouts.admin`.
- **CSS**: Admin-specific styles belong in `admin.css`, and application-wide styles in `app.css`.
- **Use translations**: Display text using the `lang` function, except when content is extracted from a variable.

### Routes
- **Named routes**: Always use named routes to refer to them within views or controllers.
- **Controller association**: Each route must correspond to a controller method.
- **Simple URIs**: Use clear, concise, and descriptive URIs to make your API endpoints intuitive and easy to understand. For example, instead of `/getUserInfo`, use `/users/{id}` to represent retrieving user details by ID. Avoid including unnecessary verbs in the URI (e.g., use `/products` instead of `/getProducts`) since the HTTP method (GET, POST, etc.) already specifies the action. This approach improves readability and aligns with RESTful principles.
- **Consistent naming**: Ensure route and method names align for readability.

Here’s a simple example of Laravel routes:
  ```php
    Route::get('/home', 'App\Http\Controllers\HomeController@index')->name('home.index');
    Route::post('/login', 'App\Http\Controllers\AuthController@login')->name('auth.login');
    Route::get('/products/{id}', 'App\Http\Controllers\ProductController@show')->name('product.show');
  ``` 
This format uses string-based controller references.
