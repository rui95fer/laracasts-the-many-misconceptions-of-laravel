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

## Episode 06 — Is the Service Container Too Much?

- **Let the container resolve concrete constructor dependencies automatically so nested object graphs need no manual factory code.**
  ```php
  final class StripeGateway
  {
      public function __construct(
          private FileLogger $logger,
      ) {}
  }

  $gateway = app(StripeGateway::class);
  ```

- **Bind an interface to an implementation in `AppServiceProvider::register()` when consumers should depend on an abstraction.**
  ```php
  public function register(): void
  {
      $this->app->bind(Logger::class, FileLogger::class);
  }
  ```

- **Type-hint the interface in a consumer so changing the implementation does not require changing the consumer.**
  ```php
  final class StripeGateway
  {
      public function __construct(
          private Logger $logger,
      ) {}
  }
  ```

- **Register a singleton when every resolution should return the same object, such as an API client shared across an application.**
  ```php
  $this->app->singleton(ApiClient::class);

  $first = app(ApiClient::class);
  $second = app(ApiClient::class);

  assert($first === $second);
  ```

- **Use contextual binding when different consumers need different implementations of the same interface.**
  ```php
  $this->app
      ->when(StripeGateway::class)
      ->needs(Logger::class)
      ->give(FileLogger::class);

  $this->app
      ->when(PostController::class)
      ->needs(Logger::class)
      ->give(DatabaseLogger::class);
  ```

> **Takeaway:** The service container is not mandatory complexity — automatic resolution handles simple cases, while bindings, singletons, and contextual rules are available as the application grows.

## Episode 07 — Does Laravel Encourage Messy Architecture?

- **Controllers become hard to maintain when one method mixes validation, authorization, business rules, persistence, logging, and redirects.**
  ```php
  // Before: one method owns every step of publishing a post.
  public function store(Request $request): RedirectResponse
  {
      $data = $request->validate([
          'title' => ['required', 'string'],
          'body' => ['required', 'string'],
      ]);

      $user = auth()->user();
      // authorize, check title uniqueness, create, log, redirect
  }
  ```

- **Use a Form Request to move input validation into a dedicated class that Laravel injects into the controller.**
  ```php
  final class PublishPostRequest extends FormRequest
  {
      public function authorize(): bool
      {
          return true;
      }

      public function rules(): array
      {
          return [
              'title' => ['required', 'string'],
              'body' => ['required', 'string'],
          ];
      }
  }
  ```

- **Use an action or command for a business operation that has several rules but one clear purpose.**
  ```php
  final class PublishPost
  {
      public function handle(User $user, array $data): Post
      {
          if (! $user->is_author) {
              throw ValidationException::withMessages([
                  'author' => 'Only authors can publish posts.',
              ]);
          }

          if ($user->posts()->where('title', $data['title'])->exists()) {
              throw ValidationException::withMessages([
                  'title' => 'You already used this title.',
              ]);
          }

          $post = $user->posts()->create($data);

          Log::info('Post published', ['post_id' => $post->id]);

          return $post;
      }
  }
  ```

- **Keep actions independent of HTTP by returning models and throwing exceptions instead of returning redirects or responses.**
  ```php
  // The same action can run from a controller, queue, or console command.
  $post = $publishPost->handle($user, $data);
  ```

- **A lean controller should validate, delegate the action, and format the HTTP response.**
  ```php
  public function store(
      PublishPostRequest $request,
      PublishPost $action,
  ): RedirectResponse {
      $post = $action->handle(
          auth()->user(),
          $request->validated(),
      );

      return redirect()->route('posts.show', $post);
  }
  ```

- **Extracted Form Requests and actions are easier to test because each class has one focused responsibility.**
  ```php
  // The action can be tested without constructing an HTTP request or response.
  $post = app(PublishPost::class)->handle($user, $data);
  ```

> **Takeaway:** Laravel does not force messy architecture; Form Requests and actions give you built-in ways to keep controllers lean and reusable.

## Episode 08 — Does Laravel Hide Plain PHP?

- **Laravel applications can contain ordinary PHP classes with no framework base class, which keeps domain logic independent of Laravel.**
  ```php
  final class Money
  {
      public function __construct(
          public readonly int $cents,
          public readonly string $currency = 'USD',
      ) {}

      public function formatted(): string
      {
          return sprintf('%s %.2f', $this->currency, $this->cents / 100);
      }
  }
  ```

- **Store money in the currency's smallest unit and format it only when displaying it to avoid floating-point rounding problems.**
  ```php
  $price = new Money(2500);

  $price->formatted(); // USD 25.00
  ```

- **Use typed domain objects as both inputs and outputs when a calculation should preserve meaning such as the amount and currency.**
  ```php
  final class BillingCalculator
  {
      public function yearly(Money $monthly): Money
      {
          return new Money($monthly->cents * 12, $monthly->currency);
      }
  }
  ```

- **Let Laravel resolve plain class dependencies at the application boundary while keeping the calculation itself framework-independent.**
  ```php
  Route::get('/billing', function (BillingCalculator $calculator): array {
      $monthly = new Money(2500);
      $yearly = $calculator->yearly($monthly);

      return [
          'monthly' => $monthly->formatted(),
          'yearly' => $yearly->formatted(),
      ];
  });
  ```

- **Use a backed enum when a value has a fixed set of states and also needs a scalar value for storage or transport.**
  ```php
  enum PostStatus: string
  {
      case Draft = 'draft';
      case Published = 'published';
      case Archived = 'archived';
  }
  ```

- **Validate enum input with `Rule::enum()` before converting the validated string into a typed enum instance.**
  ```php
  use Illuminate\Validation\Rule;

  $validated = $request->validate([
      'status' => ['required', Rule::enum(PostStatus::class)],
  ]);

  $status = PostStatus::from($validated['status']);
  $isPublished = $status === PostStatus::Published;
  ```

- **PHP attributes let Laravel attach framework metadata to classes using a native language feature.**
  ```php
  use Database\Factories\PostFactory;
  use Illuminate\Database\Eloquent\Model;
  use Illuminate\Database\Eloquent\Attributes\UseFactory;

  #[UseFactory(PostFactory::class)]
  class Post extends Model
  {
  }
  ```

- **Closures are native PHP callables that Laravel can use directly as route handlers for small endpoints.**
  ```php
  Route::get('/health', function (): array {
      return ['status' => 'ok'];
  });
  ```

- **An invokable controller uses PHP's `__invoke()` method so Laravel can register the class itself as a route action.**
  ```php
  final class ResolveLogController
  {
      public function __invoke(): string
      {
          return 'ok';
      }
  }

  Route::get('/resolve-log', ResolveLogController::class);
  ```

> **Takeaway:** Laravel does not hide PHP; it gives you a large, readable codebase where modern PHP features solve real application problems.

## Episode 09 — Can Laravel Work with Modern Frontends?

- **Laravel is not limited to server-rendered Blade views; it also supports React, Vue, and Livewire frontends.**
  ```text
  Laravel frontend options: Blade, React, Vue, or Livewire
  ```

- **Choose a starter kit when creating an application to get a frontend setup that is ready to use.**
  ```bash
  laravel new modern-app
  # Choose None, React, Vue, or Livewire when prompted.
  ```

- **The React starter kit includes ready-to-use React components under `resources/js/components`.**
  ```tsx
  // resources/js/components/Welcome.tsx
  export default function Welcome() {
      return <h1>Welcome to Laravel</h1>;
  }
  ```

- **The Vue starter kit includes ready-to-use Vue components in the same frontend area, so you can start building without wiring everything yourself.**
  ```vue
  <!-- resources/js/components/Welcome.vue -->
  <template>
      <h1>Welcome to Laravel</h1>
  </template>
  ```

> **Takeaway:** Laravel supports modern frontend choices through starter kits, so you can choose the tools you prefer and start building without leaving the framework.

## Episode 10 — Is Laravel Secure by Default?

- **Protect state-changing Blade forms with `@csrf` because Laravel validates a CSRF token for web requests such as POST, PUT, PATCH, and DELETE.**
  ```blade
  <form method="POST" action="/profile">
      @csrf
      <input name="display_name">
  </form>
  ```

- **Use Blade's `{{ }}` syntax for user-controlled output because it HTML-escapes values and prevents injected JavaScript from executing.**
  ```blade
  <h1>Welcome, {{ $username }}</h1>
  ```

- **Use `{!! !!}` only for trusted, sanitized HTML because it intentionally disables Blade's escaping.**
  ```blade
  {!! $trustedHtml !!}
  ```

- **Hash passwords with `Hash::make()` before storing them and use `Hash::check()` when verifying a login attempt.**
  ```php
  $user->update([
      'password' => Hash::make($request->password),
  ]);

  $passwordMatches = Hash::check($request->password, $user->password);
  ```

- **Rate-limit sensitive routes with a named limiter to slow repeated requests such as login attempts.**
  ```php
  RateLimiter::for('login', function (Request $request) {
      return Limit::perMinute(5)->by($request->ip());
  });

  Route::post('/login', LoginController::class)
      ->middleware('throttle:login');
  ```

- **Whitelist mass-assignable model attributes so unexpected request fields cannot change protected columns.**
  ```php
  use Illuminate\Database\Eloquent\Attributes\Fillable;

  #[Fillable(['name', 'email'])]
  class User extends Model
  {
  }
  ```

- **Prefer Eloquent or the query builder for user input because Laravel parameterizes the values for you.**
  ```php
  $users = User::where('email', $request->email)->get();
  ```

- **When raw SQL is necessary, use placeholders and bindings instead of interpolating request data into the query.**
  ```php
  $users = DB::select(
      'SELECT * FROM users WHERE email = ?',
      [$request->email],
  );
  ```

> **Takeaway:** Laravel provides strong security defaults, but developers must avoid disabling or bypassing those protections.

## Episode 11 — Are You Locked Into Laravel?

- **Keep domain logic in plain PHP classes when it does not need framework services, so it can move to another framework or no framework at all.**
  ```php
  final class BillingCalculator
  {
      public function yearly(Money $monthly): Money
      {
          return new Money($monthly->cents * 12, $monthly->currency);
      }
  }
  ```

- **Depend on standard PSR interfaces when they cover the service you need, so your code is not tied to Laravel's implementation.**
  ```php
  use Psr\Log\LoggerInterface;

  final class InvoiceService
  {
      public function __construct(
          private LoggerInterface $logger,
      ) {}
  }
  ```

- **Define application-owned interfaces and bind their implementations in the container when you want to choose or replace infrastructure.**
  ```php
  // AppServiceProvider.php
  $this->app->bind(Logger::class, FileLogger::class);
  ```

- **Type-hint your interface in application code so changing the concrete logger does not require changing its consumers.**
  ```php
  final class InvoiceService
  {
      public function __construct(
          private Logger $logger,
      ) {}
  }
  ```

- **Eloquent models are a real form of framework coupling because they inherit persistence, relationships, scopes, and other Laravel-specific behavior.**
  ```php
  use Illuminate\Database\Eloquent\Model;

  final class Invoice extends Model
  {
  }

  $invoice->save();
  ```

- **Use a repository as a boundary around Eloquent when portability is a hard requirement, accepting the extra abstraction and code.**
  ```php
  interface InvoiceRepository
  {
      public function find(int $id): ?Invoice;
  }

  final class EloquentInvoiceRepository implements InvoiceRepository
  {
      public function find(int $id): ?Invoice
      {
          return Invoice::find($id);
      }
  }
  ```

> **Takeaway:** Laravel is not a trap; it lets you choose between immediate productivity and the future extraction cost of framework coupling.

## Episode 12 — Is Laravel Only for Beginners?

- **Use Laravel Octane for high-throughput applications when bootstrapping the framework on every request becomes expensive.**
  ```bash
  composer require laravel/octane
  php artisan octane:install
  ```

- **Use Horizon when Redis-backed queues need a dashboard for monitoring jobs, metrics, failures, and retries.**
  ```bash
  composer require laravel/horizon
  php artisan horizon:install
  php artisan horizon
  ```

- **Use Pennant to roll out features gradually by user or by percentage instead of enabling them for everyone at once.**
  ```php
  use App\Models\User;
  use Illuminate\Support\Lottery;
  use Laravel\Pennant\Feature;

  Feature::define('new-api', fn (User $user) => Lottery::odds(1 / 4));

  if (Feature::for($user)->active('new-api')) {
      return $this->newApiResponse();
  }
  ```

- **Use Laravel Reverb to broadcast server-side events when clients need live updates without polling.**
  ```php
  use Illuminate\Broadcasting\Channel;
  use Illuminate\Contracts\Broadcasting\ShouldBroadcast;

  final class OrderShipped implements ShouldBroadcast
  {
      public function __construct(public int $orderId) {}

      public function broadcastOn(): array
      {
          return [new Channel('orders')];
      }
  }

  event(new OrderShipped(123));
  ```

- **Use a custom Eloquent cast when the database stores a primitive but application code should work with a value object.**
  ```php
  use App\ValueObjects\Money;
  use Illuminate\Contracts\Database\Eloquent\CastsAttributes;
  use Illuminate\Database\Eloquent\Model;

  final class MoneyCast implements CastsAttributes
  {
      public function get(Model $model, string $key, mixed $value, array $attributes): Money
      {
          return new Money((int) $value);
      }

      public function set(Model $model, string $key, mixed $value, array $attributes): int
      {
          return $value instanceof Money ? $value->cents : (int) $value;
      }
  }

  final class Invoice extends Model
  {
      protected function casts(): array
      {
          return ['total_cents' => MoneyCast::class];
      }
  }
  ```

> **Takeaway:** Laravel's smooth on-ramp does not make it beginner-only; its optional tools handle persistent workers, queue operations, gradual releases, real-time systems, and richer domain models.
