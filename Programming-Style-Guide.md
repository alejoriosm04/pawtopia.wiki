## Laravel Pint

**Laravel Pint** is a code formatting tool for Laravel projects, designed to ensure your PHP code adheres to specific style guidelines. It is built on **PHP CS Fixer** and follows [**PSR-12**](https://www.php-fig.org/psr/psr-1/) coding standards, which are widely accepted in the PHP community. These rules ensure consistency in code style and structure.

### Purpose of Laravel Pint:
- **Code formatting**: Automatically adjusts your code to follow Laravel's style conventions.
- **Code quality**: Helps keep the codebase clean, consistent, and easy to read.

### When and Where to Use Laravel Pint:
- **Where**: Laravel Pint should be installed within **your project’s root directory**—the main folder of your Laravel project where the `composer.json` file is located. This directory contains your application files and is where Composer packages and dependencies are managed.
- **When**: Use Laravel Pint regularly, ideally as part of your development workflow. For example, you can run it:
  - Before committing code changes, to ensure consistent formatting across the codebase.
  - As part of continuous integration (CI) to enforce style rules automatically. In GitHub Actions, Laravel Pint is set up to run automatically on the `dev` and `main` branches to maintain code quality consistently.

### How to Install and Run Laravel Pint:
1. **Install**:
   Run the following Composer command in your project’s root directory:
   ```bash
   composer require laravel/pint --dev
   ```

2. **Run**:
   To apply Pint’s formatting rules, execute **in your project’s root directory**:
   ```bash
   ./vendor/bin/pint
   ```

> Laravel Pint helps maintain high-quality code with minimal effort, following industry-standard PSR-12 rules.