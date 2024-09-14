[//]: # "Defina en esta página las reglas que usted considera esenciales de programación en su proyecto Laravel. Divida las reglas por categorías (reglas para controladores, para modelos, para vistas, para rutas, etc). Ejemplo de reglas esenciales: (i) nunca haga un “echo” en un controlador. (ii) Toda ruta debe estar asociada a un controlador. (iii) Toda vista debe extender del layout app. (iv) Todas las vistas deben ser Blade. (v) nunca abra y cierre php dentro de las vistas. Etc. Nota: Si un compañero envía un push que no siga las reglas definidas en las 2 páginas anteriores, remítalo a esa documentación."

## GitHub Repository Workflow Guidelines

### Branch Naming Convention

To maintain consistency and clarity, follow this branch naming format: `<github-username>/feature/<description>`

- **Description:** Use a short, descriptive name of what the branch is doing. Use hyphens `-` to separate words.

**Examples:**

* `johnsmith/feature/login-ui`
* `alexdev/feature/cart-issue`

### Branch Workflow

1. **Main Branch:**
   - `main`: This is the production branch. All stable and tested code goes here. Merges to `main` should only happen after thorough testing and approval.
2. **Development Branch:**
   - `dev`: This is the integration branch. Team members will merge their personal branches here for analysis, testing, and review before going to `main`.
3. **Feature Branches:**
   - Each member works on a personal branch derived from `dev`. After completing a task, the branch is merged into `dev`.
4. **Merge Process:**
   - When a feature/bugfix is ready, open a pull request (PR) to merge it into `dev`. The team will review, run tests, and ensure code quality.
   - Once all features are integrated and tested in `dev`, a final merge is done from `dev` to `main`.

### Commit Best Practices

#### Small, Atomic Commits:
Each commit should focus on a single task or change. Avoid bundling multiple unrelated changes into one commit.

#### Commit Message Structure:

- Use prefixes to indicate the type of change, followed by a clear description of the action.
- **Commit types (prefixes)**:
  - `fix:` for bug fixes.
  - `feat:` for new features.
  - `refactor:` for code changes that neither fix a bug nor add a feature.
  - `docs:` for documentation changes.
  - `style:` for formatting, missing semi-colons, etc. (no code change).
  - `test:` for adding or correcting tests.
  - `chore:` for maintenance tasks like updating dependencies or build processes.

##### Message Format:

   ```bash
   <type>: <action>
   ```

##### Example:
- `fix: Resolve cart total calculation issue`
- `feat: Add user login functionality`
- `refactor: Update login logic for better readability`

##### Use Imperative Mood:
- Example format: `<verb>: <action>`. Use a present-tense verb to describe what the commit does.

## Laravel Project Style Guide

### Controllers
- **Return and parameter types**: Every method must declare return types, and parameters must specify their data types.
- **No `echo` or `dd()`**: Avoid using `echo` or `dd()` inside controller methods.
- **View data**: Use `$viewData` to pass information to views.
- **Session data**: Utilize session variables to send messages or alerts to the view.
- **Reusable logic**: Avoid placing reusable logic inside controllers. Instead, delegate this logic to utility classes or services.
- **Single Responsibility**: Controllers should handle a specific concern of the application and avoid unnecessary complexity.
- **Error handling**: Handle errors gracefully and return informative messages to users.
- **Validation**: Use Laravel's form request validation or validate data at the beginning of the method.
- **Resourceful routing**: Follow Laravel's resourceful routing conventions for consistency.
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
- **Validation**: Declare data validation as static functions within the model.
- **No setters for IDs**: Avoid using setters for primary keys like `id`.
- **Getters for timestamps**: Always create getters for `created_at` and `updated_at`.
- **Relations**: Implement relationships using Eloquent’s `belongsTo`, `hasMany`, or `hasOne`.
- **Encapsulation**: Use accessors and mutators for processing field values.
- **Mass assignment**: Protect against mass assignment vulnerabilities using `$fillable` or `$guarded` attributes.

### Views
- **Blade templating**: Use `.blade.php` for all views. Avoid using raw PHP tags.
- **Getters**: Access object attributes via getters, e.g., `$pet->getId()`.
- **Partials**: Place common UI components like navbar, footer, and sidebar in the `layouts` folder.
- **Layouts**: All views should extend `layouts.app`, except for admin views, which extend `layouts.admin`.
- **CSS**: Admin-specific styles belong in `admin.css`, and application-wide styles in `app.css`.
- **Use translations**: Display text using the `lang` function, except when content is extracted from a variable.
- **Error handling**: Handle potential errors in views, offering alternative messages for null values.

### Routes
- **Named routes**: Always use named routes to refer to them within views or controllers.
- **Controller association**: Each route must correspond to a controller method.
- **Route grouping**: Organize route groups into separate files.
- **Simple URIs**: Use clear, concise, and descriptive URIs.
- **Consistent naming**: Ensure route and method names align for readability.

Here’s a simple example of Laravel routes:
  ```php
    Route::get('/home', 'App\Http\Controllers\HomeController@index')->name('home.index');
    Route::post('/login', 'App\Http\Controllers\AuthController@login')->name('auth.login');
    Route::get('/products/{id}', 'App\Http\Controllers\ProductController@show')->name('product.show');
  ``` 
This format uses string-based controller references.
