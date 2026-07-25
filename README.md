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

## Episode 02 — Is Laravel Too Magical?

- **Laravel's "magic" comes from PHP's metaprogramming hooks `__call` and `__callStatic`, which let a class intercept calls to methods that don't exist.**
  ```php
  class MagicDemo
  {
      public function __call(string $method, array $args): string
      {
          return "Instance call to {$method} with " . json_encode($args);
      }

      public static function __callStatic(string $method, array $args): string
      {
          return "Static call to {$method} with " . json_encode($args);
      }
  }
  ```

- **Use `__call` for instance calls and `__callStatic` for static calls — same dispatch pattern, different hook.**
  ```php
  $demo = new MagicDemo();
  $demo->anyMethod('arg1', 'arg2');            // instance call
  MagicDemo::anyStaticMethod('argA', 'argB');  // static call
  ```

- **A Facade is a proxy that uses `__callStatic` to forward static-looking calls to a real service instance resolved from the container.**
  ```php
  class Cache extends Facade
  {
      protected static function getFacadeAccessor(): string
      {
          return 'cache';
      }
  }
  ```

- **`getFacadeAccessor()` returns a container key; the parent `Facade` class resolves it and calls the method on that instance.**
  ```php
  // Simplified from Illuminate\Support\Facades\Facade::__callStatic
  $instance = static::getFacadeRoot();     // resolves 'cache' from the container
  return $instance->{$method}(...$args);   // calls CacheManager::get(), etc.
  ```

- **Calling `Cache::get('demo')` and resolving the repository from the container return the same object — the facade is only a convenience wrapper.**
  ```php
  Cache::put('demo', 'Laracasts', 60);

  $viaFacade    = Cache::get('demo');
  $viaContainer = app(Repository::class)->get('demo');
  // $viaFacade === $viaContainer
  ```

- **Hook into the container's `resolving()` event to log or inspect every binding that gets resolved during a request.**
  ```php
  public function boot(): void
  {
      $this->app->resolving(function (mixed $object) {
          if (! is_object($object)) {
              return;
          }
          File::append(
              storage_path('logs/resolving.log'),
              now() . ' resolving ' . get_class($object) . PHP_EOL
          );
      });
  }
  ```

- **Type-hint dependencies in a constructor and the container resolves them automatically — no manual `app()` lookup needed.**
  ```php
  class ResolveLogController
  {
      public function __construct(protected Repository $cache)
      {
          $this->cache->put('from-controller', 'value', 60);
      }

      public function __invoke(): string
      {
          return 'ok';
      }
  }
  ```

- **Static analysis tools (PHPStan, Psalm) and any PHP-aware IDE understand Laravel because its patterns are consistent and inspectable, not hidden.**
  ```bash
  vendor/bin/phpstan analyse
  ```

> **Takeaway:** Laravel's "magic" is deliberate PHP metaprogramming used to build clean, readable, maintainable APIs — not to hide what's happening.

## Episode 03 — Are Facades Just Global State?

- **A facade is a static proxy to an object living in the service container, not global state.**
  ```php
  class Cache extends Facade
  {
      protected static function getFacadeAccessor(): string
      {
          return 'cache';
      }
  }
  ```

- **`getFacadeAccessor()` returns a container key; `__callStatic` resolves it and forwards the call to the real instance.**
  ```php
  // Cache::get('key') resolves 'cache' from the container, then calls ->get('key') on it
  $instance = static::getFacadeRoot();
  return $instance->{$method}(...$args);
  ```

- **The facade, `app()`, and constructor injection all return the same object — compare `spl_object_id()` to prove it.**
  ```php
  Route::get('/facade-trace', function (CacheManager $injected) {
      return [
          'facade'   => spl_object_id(Cache::getFacadeRoot()),
          'instance' => spl_object_id(app('cache')),
          'injected' => spl_object_id($injected),
      ];
  });
  ```

- **Facades are testable because you can swap the underlying container binding during a test.**
  ```php
  $fake = new FakeCacheRepository(new FakeCacheStore());
  $this->app->instance('cache', $fake);
  ```

- **A fake cache store implements `Illuminate\Contracts\Cache\Store` (an interface, so use `implements`, not `extends`) and stores data in an in-memory array.**
  ```php
  class FakeCacheStore implements Store
  {
      protected array $data = [];

      public function get($key) { return $this->data[$key] ?? null; }
      public function put($key, $value, $minutes) { $this->data[$key] = $value; }
      // ...remaining Store contract methods
  }
  ```

- **Assert on both the HTTP response and the fake store's internal data to confirm the facade used your fake.**
  ```php
  $this->get('/facade-test')->assertOk()->assertSee('Hello World');
  $this->assertSame('Hello World', $fake->getStore()->data['episode-3'] ?? null);
  ```

> **Takeaway:** Laravel's facades are syntax sugar over the service container — testable by design, not global state.

## Episode 04 — Is Eloquent Actually Slow?

- **Any ORM has overhead compared to raw SQL, but it's negligible — the real risk is the performance issues you can introduce by misusing the tool.**
  ```php
  Post::all();
  ```

- **The N+1 problem: fetch a list, then lazily access a relationship inside a loop, and you get one extra query per row.**
  ```php
  $posts = Post::all();           // 1 query

  foreach ($posts as $post) {
      echo $post->author->name;  // 1 query PER post → 100 extra queries
  }
  ```

- **Eager load relations with `with()` to fetch them in one additional query instead of one per record.**
  ```php
  // Before: 101 queries  →  After: 2 queries
  $posts = Post::with('author')->get();
  ```

- **Use `withCount()` to attach a relationship count via an efficient subquery — access it as the `posts_count` attribute, with no related models loaded.**
  ```php
  $authors = Author::withCount('posts')->get();

  foreach ($authors as $author) {
      echo $author->posts_count; // 10
  }
  ```

- **Eloquent hides nothing — wrap code in `DB::enableQueryLog()` then dump `DB::getQueryLog()` to see every query, its bindings, and its timing.**
  ```php
  DB::enableQueryLog();

  Post::with('author')->withCount('posts')->get();

  dd(DB::getQueryLog());
  // ['query' => 'select * from posts', 'bindings' => [], 'time' => 2.5, ...]
  ```

> **Takeaway:** Eloquent isn't slow — tools like `with()`, `withCount()`, and the query log let you write efficient, inspectable queries without dropping to raw SQL.

## Episode 05 — Can Laravel Scale?

- **Scaling can mean vertical resources, horizontal servers, throughput, or latency, so define the bottleneck before choosing a solution.**
  ```text
  Vertical scaling: more CPU or RAM on one server
  Horizontal scaling: more servers behind a load balancer
  Throughput: requests processed per second
  Latency: time required to complete one request
  ```

- **A synchronous request that fetches data, generates a PDF, and updates the database keeps a worker busy for the entire operation, reducing throughput.**
  ```php
  // The client waits for every expensive step.
  $report = Report::create();
  $data = ReportData::for($report);
  $report->update(['filename' => Pdf::generate($data)]);

  return $report;
  ```

- **Dispatch slow work to a queue when the client does not need it completed before the response.**
  ```php
  $report = Report::create();

  GenerateReport::dispatch($report);

  return response()->json(['report_id' => $report->id]);
  ```

- **Put the report's database and PDF work in the job's `handle()` method so a queue worker performs it outside the request.**
  ```php
  final class GenerateReport implements ShouldQueue
  {
      public function __construct(public Report $report) {}

      public function handle(): void
      {
          $data = ReportData::for($this->report);

          $this->report->update([
              'filename' => Pdf::generate($data),
          ]);
      }
  }
  ```

- **Run `php artisan optimize` during production deployment to cache configuration, events, routes, and views.**
  ```bash
  php artisan optimize
  ```

- **Use `Cache::remember()` for data that can tolerate a short delay, reducing repeated database work on read-heavy pages.**
  ```php
  $posts = Cache::remember('active-posts', 300, function () {
      return Post::where('active', true)->latest()->get();
  });
  ```

- **Use shared cache and session backends when scaling across servers, so a request can be handled by any application instance.**
  ```env
  CACHE_STORE=redis
  SESSION_DRIVER=redis
  ```

- **Laravel supplies queues, caching, sessions, and optimization commands, but infrastructure still must provision servers, workers, and load balancing.**
  ```text
  Laravel application: queues, cache, sessions, optimized routes/config
  Deployment: servers, queue workers, load balancing, shared services
  ```

> **Takeaway:** Laravel can scale; poor deployment and synchronous or uncached application design are the problems, not the framework.
