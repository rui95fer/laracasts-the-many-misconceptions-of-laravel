# The Many Misconceptions of Laravel

Course notes — one episode per `##` heading, lessons paired with code.

## Episode 01 — Is PHP Really That Bad?

- **Old PHP required manual `include`/`require` calls in every file, which made codebases messy and hard to maintain.**
  ```php
  include 'config.php';
  include 'database.php';
  require_once 'auth.php';
  ```

- **`register_globals` made every request parameter a global variable, so auth decisions could be flipped by a query string.**
  ```php
  if ($isAdmin) { // came from ?isAdmin=1 with zero validation
      grantAdminAccess();
  }
  ```

- **Old PHP encouraged concatenating user input into SQL strings, which made SQL injection trivial.**
  ```php
  $query = "SELECT * FROM users WHERE name = '$username'";
  $result = mysql_query($query);
  ```

- **Modern PHP uses Composer with PSR-4 autoloading, so classes are loaded automatically based on their namespace — no manual includes.**
  ```json
  {
      "autoload": {
          "psr-4": {
              "App\\": "app/"
          }
      }
  }
  ```

- **Classes use namespaces, scalar/nullable/union parameter types, and return types to give a clear contract to callers.**
  ```php
  public function charge(int $amount, ?string $currency = null): bool
  {
      // ...
  }
  ```

- **Use `PDO` prepared statements so user input is bound as a parameter, not interpolated into SQL.**
  ```php
  public function attempt(string $username, string $password): bool
  {
      $stmt = $this->pdo->prepare('SELECT * FROM users WHERE name = :name');
      $stmt->execute(['name' => $username]);
      $user = $stmt->fetch();
      if (! $user) {
          return false;
      }
      return password_verify($password, $user['password']);
  }
  ```

- **Static analysis tools like `phpstan` (or `psalm`) read your type hints and catch bugs before the code ever runs.**
  ```bash
  vendor/bin/phpstan analyse
  ```

> **Takeaway:** Modern PHP is a different language than 2005 PHP — Laravel exists because PHP evolved enough to support it.
