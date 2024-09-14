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
