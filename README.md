# Sourced::Component

Configuration as a tree of typed components, with dependencies and a managed lifecycle.

Every node in the tree is a `Sourced::Component`. A node can declare a type, be implemented with dependencies and lifecycle hooks (`prepare`, `build`, `start`, `stop`, `teardown`), and have subcomponents of its own. Libraries declare their own root components; applications mount them under a namespace, and implement or override their subcomponents.

```ruby
require 'sourced/component'

App = Sourced::Component.new

# 1. Declare what the component has, and the types values must satisfy
App.declare('db.url', String) { 'sqlite://app.db' } # with a default implementation
App.declare('db', DB)

# 2. Implement components, with dependencies and lifecycle hooks
App.component!('db', ['db.url']) do
  build { |url| DB.new(url) }
  start { |db, _context| db.connect }
  teardown { |db| db.disconnect }
end

# 3. Boot
App.start!

# 4. Read values, or inject them into your classes
App['db'] # => #<DB ...>

class Repo
  include App.inject('db')
end
Repo.new.db # => #<DB ...>

# 5. Shut down
App.teardown!
```

## Installation

Add the gem to your application's Gemfile:

```ruby
gem 'sourced-component'
```

Requires Ruby 3.2+. Types are [Plumb](https://github.com/ismasan/plumb) types.

## Declaring components

`#declare(key, type = Any, description: nil, &default)` adds a typed node to the tree. Values are parsed through the declared type when they're built, so a component that builds the wrong thing fails the boot.

```ruby
T = Sourced::Component::T # Plumb::Types

App.declare('logger', T::Interface[:info, :debug])
App.declare('settings.retries', Integer)
App.declare('cache', T::Interface[:get, :set].nullable) # optional, by type
App.declare('anything')                                 # Any
```

A block is a default implementation: a singleton built once, with no dependencies. It can be replaced with `#component!` or `#component`.

```ruby
App.declare('logger', T::Interface[:info]) { Logger.new($stdout) }
```

### Descriptions

A description says what a component is for. It's read back from the node, `#tree` and `#graph`, so an app can generate documentation, or a CLI, from its own configuration.

```ruby
App.declare('vault', Vault, description: "A secure vault for this app's secrets")

App.node('vault').description # => "A secure vault for this app's secrets"

App.graph.components.each { |c| puts "#{c[:key]}\t#{c[:type_name]}\t#{c[:description]}" }
```

It's `nil` for namespaces and components declared without one. Re-declaring a component in [`#reconfigure`](#re-configuring-a-booted-tree) replaces its description, or clears it if none is given, without recycling the component.

### Nested keys

Dot-separated keys build the tree. Missing intermediate segments are created as *namespaces*: nodes without a type or an implementation, which are skipped by the lifecycle.

```ruby
App.declare('sourced.db.logger', Logger)
# App
# └── sourced        (namespace)
#     └── db         (namespace)
#         └── logger (Logger)
```

A component can keep declaring under the nodes it created, and can give a namespace it created a type later, so it becomes a component with a value of its own:

```ruby
App.declare('db.url', String) { 'sqlite://app.db' }
App.declare('db', DB) # 'db' was a namespace, now it's a component too
App.component!('db', ['db.url']) { build { |url| DB.new(url) } }
```

Declaring a key twice raises `DeclarationOverrideError`.

## Implementing components

`#component!(key, deps = [], provider = nil, &block)` implements a declared node as a singleton, with a block of lifecycle hooks or a [provider](#providers). Dependencies are keys of other components, and their values are passed to `build`, in order.

```ruby
App.component!('db', ['db.url', 'logger']) do
  prepare { require 'sequel' }                   # before anything is built
  build { |url, logger| Sequel.connect(url, logger:) } # returns the component's value
  start { |db, context| }                        # after everything is built
  stop { |db| }                                  # when it's stopped, and on shutdown, in reverse order
  teardown { |db| db.disconnect }                # once, on shutdown, after stop
end
```

`start` and `stop` pair up, and can run more than once for the same value when a component is [stopped and started again by key](#deferred-components-and-starting-and-stopping-by-key). `teardown` runs once, when the root is torn down.

All hooks are optional. Hooks can also be any callable, and the block can take the DSL as an argument instead of being evaluated in it:

```ruby
App.component!('clock') { build(-> { Time }) }
App.component!('db', ['db.url']) { |c| c.build { |url| DB.new(url) } }
```

Implementing a node again replaces its implementation (the last one wins), including declared defaults. Dependencies can be declared after the component that uses them: they're resolved when the component is prepared.

### Singleton and dynamic components

- `#component!` implements a singleton: built once on `#build!`, and memoized.
- `#component` implements a dynamic component: built on every read, ex. a per-request value. Dynamic components take the same deps and hooks, and still go through `prepare`, `start` and `teardown`, with a `nil` value.

```ruby
App.declare('request_id', String)
App.component('request_id') { build { SecureRandom.uuid } }

App['request_id'] # => "8d1c..."
App['request_id'] # => "f30a..."
```

### Configs

`#config!` and `#config` are shortcuts for components that only have a build step. The block builds the value, and gets the dependencies' values:

```ruby
App.config!('foo.bar') { 10 }                                # singleton
App.config!('with.deps', ['sourced.db']) { |db| Foo.new(db) } # singleton, with deps
App.config('now') { Time.now }                               # dynamic: built on every read
```

They're the same as:

```ruby
App.component!('with.deps', ['sourced.db']) { build { |db| Foo.new(db) } }
App.component('now') { build { Time.now } }
```

A class that injects its own dependencies can be implemented from them, without repeating the list: see [`#factory`](#factory).

### Aliases

`#alias(key, target)` implements a declared node as an alias of another component: reading it reads the target. It's useful to wire one library's component to another's:

```ruby
App.mount('sourced', Sourced)
App.mount('sidereal', Sidereal)
App.alias('sidereal.store', 'sourced.store') # sidereal uses sourced's store
```

It's like `App.config!('sidereal.store', ['sourced.store']) { |store| store }`, with a few differences:

- An alias follows its target's mode: an alias of a singleton is memoized, so it's the same object as the target, and an alias of a dynamic component is built on every read.
- An alias has no hooks. The target runs its own lifecycle, and the alias is a dependent like any other: it starts after the target, and waits for it if it's [deferred](#deferred-components-and-starting-and-stopping-by-key).
- The target's value is parsed through the alias' declared type, so a type mismatch raises `Plumb::ParseError` naming the alias.
- The target is a key relative to the implementing component, like any dependency. Wildcards aren't allowed (`ArgumentError`), and an alias of a namespace raises `MissingDependencyError` on `#prepare!`.

Aliases show their mode as `alias` in [`#tree`](#tree) and [`#graph`](#graph), with the target as their dependency.

### Wildcard dependencies

A dependency ending in `.*` depends on every component directly under that key, so components can be registered under a namespace without listing them anywhere else. Its value is a hash of their values, by key segment:

```ruby
App.declare('reactors.foo', Foo) { Foo.new }
App.declare('reactors.bar', Bar) { Bar.new }

App.declare('runner', Runner)
App.config!('runner', ['logger', 'reactors.*']) do |logger, reactors|
  Runner.new(logger, reactors) # reactors => { 'foo' => <Foo>, 'bar' => <Bar> }
end
```

- The components under the key are dependencies like any other: they're prepared, built and started before the component that depends on them, and torn down after it.
- Wildcards are resolved on `#prepare!`, once the tree is locked, so components declared after the dependent are included.
- Only direct children are included. Nested namespaces are skipped (`reactors.nested.deep` isn't included), but implemented components are included even if they have children of their own.
- If nothing is under the key, the value is an empty hash.
- Like other dependencies, wildcards are [relative to the implementing component](#dependencies-are-relative-to-the-implementing-component).
- The wildcard can only be the last segment: `reactors.*.foo` and `reactors.f*` raise `ArgumentError`.
- A library can let the applications that mount it register components under one of its namespaces: see [Extension points](#extension-points).

### Providers

Instead of a block, `#component!` and `#component` take a provider that implements the component. A provider is either:

- **a callable**, called with the dependencies' values as the build step:

  ```ruby
  class DBFactory
    def self.call(url) = DB.new(url)
  end

  App.component!('db', ['db.url'], DBFactory)
  App.component!('clock', -> { Time })                # no dependencies
  App.component('request_id', -> { SecureRandom.uuid }) # dynamic
  ```

- **or an object with `#builder_for(node)`**, which returns that callable for the node it's implementing. Use it for providers that need to know about the node, ex. its `type` or `path`. `Sourced::Component::ENVProvider` is one:

  ```ruby
  App.component!('user.email', Sourced::Component::ENVProvider.new('USER_EMAIL'))
  App.component!('user.info', Sourced::Component::ENVProvider.new(/^USER_/, :downcase))
  App.component!('everything', Sourced::Component::ENVProvider) # all variables
  ```

The callable (the provider itself, or what `#builder_for` returns) can also implement any of `#prepare`, `#start(value, context)`, `#stop(value)` and `#teardown(value)`, which become the component's other lifecycle hooks. Hooks it leaves out are skipped, so plain lambdas only build. A provider can supply a whole lifecycle:

```ruby
class PoolProvider
  def self.builder_for(node) = new(node)

  def initialize(node) = @node = node
  def call(url) = Pool.new(url, name: @node.path) # build
  def start(pool, _context) = pool.connect
  def teardown(pool) = pool.close
end

App.component!('db.pool', ['db.url'], PoolProvider)
```

Provided values are parsed through the declared type, like any other. Passing both a provider and a block raises `ArgumentError`, and so do a provider that responds to neither `#call` nor `#builder_for`, and a `#builder_for` that doesn't return a callable.

### ENV components

`#env` implements singleton components built from ENV variables. Values are decoded into each declared type with [`Plumb::Codec::Forms`](https://github.com/ismasan/plumb), the codec for string input (`'3000'` → `3000`, `'true'` → `true`, `'1977-11-29'` → a `Date`). It maps ENV variables, or regexes matching them, to component keys:

```ruby
# ENV: USER_EMAIL=me@example.com USER_NAME=Ismael USER_DOB=1977-11-29 APP_PORT=3000

App.declare('user.email', T::Email)
App.declare('app.port', Integer)
App.declare('user.info', T::Data[name: String, dob: Date])

# Single variables
App.env('USER_EMAIL' => 'user.email', 'APP_PORT' => 'app.port')

# Variables matching a regex, collected into a hash and decoded into a struct
App.env(:downcase, /^USER_/ => 'user.info')

App.start!
App['user.email'] # => "me@example.com"
App['app.port']   # => 3000
App['user.info']  # => #<User name="Ismael" dob=1977-11-29>
```

| Call | Reads |
| --- | --- |
| `env('USER_EMAIL' => 'user.email')` | the `USER_EMAIL` variable |
| `env(/^USER_/ => 'user.info')` | variables matching the regex, into a hash, with the match removed: `USER_NAME` → `NAME` |
| `env(:downcase, /^USER_/ => 'user.info')` | the same, with modifiers applied to the names: `USER_NAME` → `name` |
| `env('user.info')` | all variables, into a hash |
| `env(:downcase, 'user.info')` | all variables, with modifiers |

- **Collecting into a hash:**
  - The matched part is removed from each name, then modifiers are applied (only `:downcase` so far). Names left empty are skipped.
  - The hash is decoded into the declared type, and variables that aren't attributes are ignored. Keys come out as the type expects them: symbols for `Data` structs, `Hash[name: …]` schemas and `Hash[Symbol, …]` maps, and strings for `Hash[String, …]` maps and string-keyed schemas.
  - **The declared type must take a hash:** a `Hash` schema or map, or a `Data` struct, including nullable ones, ones with defaults, or unions with a hash branch. This is checked when `#env` is called, so `env(/^USER_/ => 'user.email')` with a `String` type raises `ArgumentError` right away, suggesting a single variable instead.
- **Modifiers only apply when collecting** with a regex, or all variables. Using one with a single variable raises `ArgumentError`, and so does an unknown modifier.
- **Prefer a regex to collecting everything.** ENV is shared by the whole process, so `env(:downcase, 'user.info')` would read a `user` or `home` attribute from the system's `USER` or `HOME`.
- **One call can map several sources,** ex. `env(:downcase, /^USER_/ => 'user.info', /^APP_/ => 'app.settings')`. Every source, key and type is checked before any component is implemented.
- **ENV is read on `#build!`,** not when `#env` is called.
- **Keys are relative to the component** `#env` is called on, like `#component!`. An app can implement a mounted library's components from ENV: `App.env('DB_URL' => 'my_lib.db.url')`.
- **Untyped components** (declared without a type, so `Any`) get raw strings: the variable's value, or a hash of them with string keys.
- **Missing or invalid variables fail the build** with `Sourced::Component::ENVProvider::Error` (a `Plumb::ParseError`) naming the component and each variable. Values are left out of the message, since ENV often holds secrets. Use a nullable type, an optional attribute or a default if a variable may be absent.

  ```
  invalid ENV for user.email: USER_EMAIL is missing

  invalid ENV for user.info:
    USER_DOB is invalid: Must match /\A\d{4}-\d{2}-\d{2}\z/
    email is missing from ENV variables matching /^USER_/
  ```

  If a missing attribute matches a variable in a different case, the message suggests `:downcase`.

Under the hood, `#env` implements components with [`ENVProvider`](#providers), which can also be used directly, ex. for a dynamic component that reads ENV on every read: `App.component('flag', Sourced::Component::ENVProvider.new('FLAG'))`.

See [examples/env.rb](examples/env.rb).

## Reading values

`#[]` reads a component's value by key, once the component is built.

```ruby
App['db']
App['settings.retries']
App.node('db')       # the node itself, a Sourced::Component
App.declared?('db')  # => true
```

Reads don't lock, and raise:

- `NotBuiltError` before the component is built
- `UndeclaredComponentError` for unknown keys, or for namespaces, which have no value

Values stay readable after teardown.

## Lifecycle

The root component drives the lifecycle of the whole tree. Each step runs the matching hook of every component, in dependency order (dependencies first), and moves every component to a new status:

| Method | Does | Status |
| --- | --- | --- |
| `#prepare!` | Checks the tree (see below), sorts components by dependency, runs `prepare` hooks | `:prepared` |
| `#build!` | Builds singletons and parses their values through their types | `:built` |
| `#start!(context = Thread.current)` | Runs `start` hooks with `(value, context)` | `:started` |
| `#teardown!` | Runs `stop` hooks on started components, then `teardown` hooks, with `(value)`, in reverse order | `:torn_down` |

Each step runs the ones before it if needed (`#start!` prepares and builds), and is idempotent. `#teardown!` is a no-op unless the component is started. `:torn_down` is terminal: `#start!` on a torn down component raises `TornDownError`.

```ruby
App.boot_status          # => :started, the root's status
App.node('db').status    # => :started, a component's status
App.ordered_nodes        # components in dependency order, once prepared
```

`#prepare!` raises:

- `UnimplementedComponentError` for declared components without an implementation, listing every one
- `MissingDependencyError` for dependencies that aren't declared, or that are namespaces without an implementation
- `CircularDependencyError` for dependency cycles

Once prepared, the tree is locked: declaring, implementing or mounting anything raises `LockedComponentError`.

### Long-running components

`start` hooks run while holding the root's lock, so components that do long-running work (workers, servers, pollers) should spawn a thread or fiber and return. The context passed to `#start!` (the current thread by default) can be used to spawn work in a particular place, ex. an Async task.

```ruby
App.declare('worker', Worker)
App.component!('worker', ['db']) do
  build { |db| Worker.new(db) }
  start { |worker, _context| worker.start } # spawns a thread and returns
  teardown { |worker| worker.stop }         # signals the thread, and joins it
end

App.start!
trap('TERM') { Thread.main.raise(Interrupt) }
begin
  sleep # components run in their own threads
rescue Interrupt
ensure
  App.teardown!
end
```

Components that depend on others start after them and are torn down before them, so a producer that depends on a worker never pushes work to a stopped worker. See [examples/tree.rb](examples/tree.rb).

### Deferred components, and starting and stopping by key

`#defer(key)` makes the root's `#start!` skip a component, along with every component that depends on it, directly or not, since they can't start before it. Start it by key instead, when it should run, and stop it by key when it shouldn't, any number of times, ex. workers that only run while their process holds a leader lock:

```ruby
App.defer('sourced.dispatcher')
App.start!(task) # everything but the dispatcher, and whatever depends on it

elector.on_promote { App.start_component!('sourced.dispatcher', task) }
elector.on_demote { App.stop_component!('sourced.dispatcher') }
```

Starting and stopping follow the dependency graph:

- **`#start_component!(key, context = Thread.current)`** starts any of the component's dependencies that aren't running, in dependency order, then the component, then the components depending on it that aren't running, once all their dependencies are. A no-op for a component already running.
- **`#stop_component!(key)`** stops every running component that depends on it, directly or not, in reverse dependency order, then the component. Its own dependencies keep running. Each one runs its `stop` hooks and keeps its value, so it can be started again: the value must support it.
- **`#restart_component!(key, context = Thread.current)`** stops, then starts.

```
db <- store <- dispatcher <- monitor

App.stop_component!('dispatcher')   # stops monitor, then dispatcher
App.start_component!('dispatcher')  # starts dispatcher, then monitor
```

- **A component stopped by key stays stopped** until it's started by key: starting one of its dependencies again doesn't start it, nor does the root. The components its stop stopped start again with it. A deferred component is the same, until its first start.
- **Statuses:** a deferred component is `:built` until it's started. A stopped one is `:stopped`. `#tree` and `#graph` show both, and which components are deferred.
- **Keys are relative to the component** the methods are called on, like `#component!`, and the root must be started, or starting: a `start` hook can start a deferred component, ex. right away when its process is already leader. Before that they raise `NotStartedError`, and `TornDownError` once the root is torn down.
- **Deferring belongs to the node,** not to its implementation, so implementing a deferred component again keeps it deferred. Any component can defer a node below it, like implementing one, ex. an app deferring a mounted library's component. Like declaring and implementing, it's only allowed before the tree is prepared.
- **If a `start` hook raises,** the components that call started are stopped again, in reverse order, and the error is re-raised. The rest of the tree is left as it was, and the root stays started.
- **If `stop` hooks raise,** every component is still stopped, and the first error is re-raised.
- **`#teardown!`** runs `stop` on the started components and `teardown` on all of them, deferred or stopped ones included.

### Recycling components

`#recycle_component!(key, context = Thread.current)` runs a component's whole lifecycle again, from the top: it stops the component if it's running, tears it down, drops its value, then prepares and builds it from scratch. This is for class reloaders and the like — a file changes, and the components built from it are recycled.

```ruby
App.recycle_component!('sourced.store', task)
App.recycle_components!('sourced.store', 'repos.users', context: task) # several at once
App.recycle!(task)                                                     # the whole tree
```

- **Every component is left in the status it was in before.** A started one is started again with `context`, and one that was only built stops at built. Nothing changes the root's own status.
- **The components depending on it are recycled too**, directly or not: their values were built from its old value, so they're stale. Its own dependencies are left alone, running.
- **A component that was stopped by key, or deferred, comes back `:built` and still held.** Its fresh value has never run, so it waits to be started by `#start_component!`, exactly as it was waiting before.
- **Order:** down in reverse dependency order, dependents first, then up in dependency order, one stage at a time — every affected component is prepared before any is built, as when the root boots.
- **Keys are relative to the component** the method is called on, like `#component!`. Only the root can `#recycle!` the whole tree.
- **Hooks:** a started component runs `stop` then `teardown` on the way down, and `prepare`, `build` and `start` on the way back up. A component that wasn't running only runs `teardown`.
- **Events:** `root.recycling` and `root.recycled` wrap the operation, and each component publishes its usual stage events, so a reloader can follow along. As with `#teardown!`, the `stop` hooks of a started component run under its `components.tearing_down` event.

```
db <- store <- dispatcher

App.recycle_component!('store')   # tears down dispatcher, then store
                                  # then builds store, dispatcher, and starts both again
                                  # db keeps running, with the same value
```

- **If a `stop` or `teardown` hook raises,** every affected component is still torn down and its value dropped, and the first error is re-raised before anything is prepared again. They're left `:open`, with no value: reading one raises `NotBuiltError`.
- **If a `prepare`, `build` or `start` hook raises,** the component is left where it got to and the error is re-raised, along with the components the recycle hadn't reached: `:open` or `:prepared` with no value, where reading one raises `NotBuiltError`, or `:built` with the value it just built for them.
- **Recycling again recovers, however it failed.** Each component remembers the status the first recycle meant to restore, until one completes, so a retry puts it back even when its own status no longer says it was running: a component a failed `start` left `:built` is started again, not left behind. A reloader can just retry on the next save.
- **The root must be built, or started.** Before that there's nothing to recycle, and it raises `NotBuiltError`; once the root is torn down, `TornDownError`. Recycling while the root is booting raises `LockedComponentError`: mid-`#start!` there's no settled status to go back to.
- **No code is reloaded.** Recycling re-runs the hooks a component was implemented with; it doesn't re-implement it. The tree is locked once prepared, so a class captured in a provider (`App.component!('store', Store)`) stays captured — only a block that resolves the constant when it builds (`build { Store.new }`) picks up a reloaded class.

### Re-configuring a booted tree

`#reconfigure(key, context = Thread.current)` re-declares one branch of the tree from scratch while it's running. The block declares the branch's new contents, and whatever it doesn't declare is removed. This is for file watchers: rescan a directory, re-register every file, and removal is a consequence of not declaring a key rather than an operation of its own.

```ruby
App.reconfigure('reactors') do |reactors|
  files.each { |f| reactors.declare(f.key) }                        # idempotent: these are kept
  changed.each { |f| reactors.component!(f.key, f.deps, &f.hooks) } # these recycle
end
```

| In the block | Before | Result |
| --- | --- | --- |
| declared, not re-implemented | existed | kept, untouched: same value and status |
| declared and re-implemented | existed | recycled |
| declared with another type | existed | recycled |
| declared | new | prepared, built, and started if the root is started |
| not declared | existed | torn down and removed |

- **Re-declaring is idempotent**, so a component whose declaration didn't change keeps its value and status, and runs no hooks. Only the ones the block re-implements, re-types or declares for the first time are recycled (see above), along with everything depending on them.
- **Components elsewhere in the tree are recycled if their dependencies changed**, which is how a `config('runner', ['reactors.*'])` picks up an added or removed reactor: its memoized value listed the old ones.
- **Nothing runs any hooks until the whole new declaration set has been validated.** A block that raises, a missing dependency, a cycle, a declaration with no implementation, or dropping a component something still depends on: each leaves the tree exactly as it was, still running. A broken file save is the normal case in a dev loop, so recovering from it is the point.
- **Components stopped by key stay stopped**, and deferred ones stay deferred. Re-declaring doesn't start anything that wasn't running.
- **Several branches at once:** given an Array of keys, `#reconfigure` re-declares them together, and the block gets a handle per branch. They're validated as one set, so a component can move from one branch to another, along with whatever depends on it, which one branch at a time couldn't do without dropping a component that's still depended on.

  ```ruby
  App.reconfigure(%w[users accounts]) do |users, accounts|
    users.declare('register')
    accounts.declare('open')
  end
  ```

- **Keys are relative to the branch**, and the block declares through the component `#reconfigure` was called on, so ownership comes out exactly as plain declaration would. The branch must be a namespace, and the tree is locked for anything outside the block as usual.
- **Removed components are `:removed`**, which is terminal. They're gone from `#index`, `#tree` and `#graph`, so reading them by key raises `UndeclaredComponentError` — and anything still holding the node itself, ex. a class that injected it, raises `RemovedComponentError` rather than reading a dead value.
- **Nested keys work the same**, since dotted keys build the tree. A namespace left with nothing under it is removed too, pruned bottom-up: dropping `billing.deep.x` leaves neither `deep` nor `billing` behind.
- **A component that keeps declared children reverts to a namespace** instead of being removed. That's the `billing.rb` → `billing/` refactor: it's torn down and loses its implementation, but stays as the parent of its new children. Collapsing it back the other way re-implements it and removes the children.
- **An open tree** reconfigures as plain declaration: nothing is built yet, so nothing is torn down or recycled, and `#prepare!` validates the whole set when it boots.
- **Events:** `root.reconfiguring` and `root.reconfigured` wrap the operation, with `components.removed` for each removal and the usual stage and recycling events in between.
- **No code is reloaded**, as with recycling: the block supplies the new implementations, and a class captured in a provider is only re-captured if the block passes it again.

```ruby
App.reconfigure('reactors') do |reactors|
  reactors.declare('audit')              # kept, still running
  reactors.declare('billing.invoices')   # kept
  reactors.component!('billing.invoices', [], NewImpl)  # ... but re-implemented, so recycled
  # 'billing.payments' isn't declared: torn down and removed
end
```

### Components from a directory

`#from_dir(glob, root: Dir.pwd, namespace: nil, on_error:)` declares components from the Ruby files matching a glob, autoloaded by a [Zeitwerk](https://github.com/fxn/zeitwerk) loader, and re-declares them when the loader reloads.

The loader is configuration for the whole tree, set on the root, either when it's created or later, while it's open:

```ruby
App = Sourced::Component.new(loader:) # or App.loader = loader

App.from_dir('lib/**/*.rb')
```

- **It's optional**, and only `#from_dir` needs it: calling it on a tree without a loader raises `MissingLoaderError`. Zeitwerk isn't a dependency of this gem: bring your own loader (2.6.13+), or anything with `#cpath_expected_at(path)` and `#on_setup(&block)`.
- **Mounted components use their root's loader**, so a library's component can call `#from_dir` once it's mounted. Setting it on a mounted component, or mounting a component that has its own, raises `SubcomponentError`.
- **It can't be replaced** once `#from_dir` registered with it (`ArgumentError`), or once the tree is prepared (`LockedComponentError`).

Each file's key is its path relative to `root`, prefixed with `namespace`. The constant Zeitwerk expects in the file declares its components with `.__install_component`, which gets the component DSL scoped to that key:

```ruby
# lib/queries/users/search.rb => 'lib.queries.users.search'
class Queries::Users::Search
  include App.inject('db', 'logger')

  def self.__install_component(c) = c.declare(self).factory(self)
end
```

That's the usual case, a class declared as its own type and built with [`#factory`](#factory), so the components it injects are its dependencies. `Sourced::Component::Installable` defines it:

```ruby
class Queries::Users::Search
  include Sourced::Component::Installable
  include App.inject('db', 'logger')
end
```

A class defining its own `.__install_component` keeps it, and subclasses install as themselves. A base class that's only there to be subclassed opts out with `__abstract_component!`, which its subclasses don't inherit:

```ruby
class Queries::Base
  include Sourced::Component::Installable
  include App.inject('db')
  __abstract_component!
end

class Queries::Users::Search < Queries::Base; end # 'lib.queries.users.search'
```

`c['name']` scopes it to a key under the file's, so a file can declare several components:

```ruby
# lib/integrations/sourced.rb => 'lib.integrations.sourced.logger', 'lib.integrations.sourced.store'
module Integrations::Sourced
  def self.__install_component(c)
    c['logger'].declare(Logger) { Logger.new($stdout) }
    c['store'].declare(Store).config!([c['logger'].key, 'db']) { |logger, db| Store.new(logger, db) }
  end
end
```

- **The declarer** has `declare(type = Any, &default)`, `component!`, `component`, `config!`, `config`, `alias`, `factory` and `defer`, which take the same arguments as the component's, without the key, and return the declarer. `#key` is its key.
- **Dependencies are relative to the component `#from_dir` was called on**, like the keys of `#inject`, so siblings are referenced by their full key (`c['logger'].key`).
- **Constants that don't respond to `.__install_component` are skipped**, and so are files the loader ignores.
- **Files are loaded on the root's `#prepare!`**, not by `#from_dir`, so the components they inject are declared by then. The loader must be set up before that. If a file raises, none of the directory's components are left declared, so booting again after fixing it works.
- **`#install_dirs!` loads them earlier**, on the open tree, for an app that loads classes injecting them before it prepares the tree, ex. with Zeitwerk's `#eager_load`. The tree stays open, and `#prepare!` skips the sources already installed. It's for the root, and raises `LockedComponentError` once the tree is prepared:

  ```ruby
  App.from_dir('system/**/*.rb', root: 'system')
  loader.setup
  App.install_dirs!   # declares 'users.create', from system/users/create.rb
  loader.eager_load   # so a class elsewhere can inject 'users.create' as it loads
  ```
- **Files can inject each other's components**, whichever loads first. While `#from_dir` loads files, injecting a key that isn't declared yet is resolved once every file has declared its components, and one that's still missing raises `UndeclaredComponentError` (on a reload, rolling it back). Everywhere else, injecting an undeclared key raises straight away.
- **Keys:** `App.from_dir('app/queries/**/*.rb', root: 'app/queries', namespace: 'queries')` keys `app/queries/users/search.rb` as `queries.users.search`. A glob without wildcards is a directory's own `.rb` files.
- **A whole directory, without its name:** with `root:` set to the directory scanned and no `namespace:`, each top-level directory is a branch of its own:

  ```ruby
  App.from_dir('system/**/*.rb', root: 'system')
  # system/users/create.rb   => 'users.create'
  # system/queries/search.rb => 'queries.search'
  ```

  The branches are the top-level directories with files that install components, and reloads re-declare all of them at once, so directories can be added and removed. Top-level directories whose files install nothing are left alone, along with anything else declared under them. A file directly in `system/` that installs components raises `ArgumentError`: a component at the root of the tree can't be re-declared by a reload.
- **On reload**, the branch above the glob's first wildcard (`lib` above), or each top-level directory's, is [reconfigured](#re-configuring-a-booted-tree) from the reloaded constants: every component the files declare is recycled with its new class, along with its dependents, components whose file is gone are removed, and new ones are added. A wildcard dependency on the branch (`'lib.queries.users.*'`) picks the changes up.
- **A failed reload leaves the tree as it was**, still running, and is published as `root.failed`. It's not raised: it happens inside Zeitwerk's `on_setup`, and raising there would leave the loader unable to reload again. It's passed to `on_error` instead (by default, a warning), which mustn't raise either, and the next reload retries.
- **Branches can't overlap:** each `#from_dir` reconfigures its whole branch, so two whose branches nest raise `ArgumentError`, wherever in the tree they were registered. One rooted at the directory it scans overlaps any other. The branch must be a namespace with no mounted components, like any reconfigured branch.
- **`#from_dir` is for open trees**, and raises `LockedComponentError` once the tree is prepared, including inside a `#reconfigure` block.
- **The loader keeps each tree's reload hook**, since Zeitwerk can't remove `on_setup` callbacks. After teardown it does nothing, but a long-lived loader shared by many trees, ex. in tests, keeps them all in memory: give each tree its own loader.
- **`#on_dir_load` hears of every constant a directory's files define**, whether it installs components or not, so code that keeps its own record of some kind of class, ex. a registry of handlers, can follow the same scan and the same reloads:

  ```ruby
  App.on_dir_load do |source, constants|
    handlers.replace(constants.select { |c| c.is_a?(Class) && c < Handler })
  end
  ```

  It's called with the source and the constants, in file order, each time a source installs or reloads its files and the tree is reconfigured, so not for a reload that left the tree as it was. Listeners are set on the root, before the sources install (after, it raises `ArgumentError`, as the listener would miss what they loaded), and run in the order they were added. What one raises propagates from `#install_dirs!` or `#prepare!`, or goes to `on_error` on a reload. The tree is reconfigured either way.
- **Classes outside the directory aren't re-declared.** A component elsewhere that captured a reloaded class in a provider keeps the old one: see [recycling](#recycling-components).

### Signal handlers

The lifecycle methods, and anything else that takes the root's lock (declaring, implementing and mounting components, `#recycle_component!` and friends, `#reconfigure`, `#graph`, `#tree`), can't be called from a `trap` block: Ruby doesn't allow locking a `Monitor` in trap context, so they raise `ThreadError: can't be called from trap context` and nothing is torn down. Reading values doesn't take the lock.

Instead, have the trap wake up the main thread, and tear down from there, as in the example above:

```ruby
# Don't: raises ThreadError, and the components keep running
trap('TERM') { App.teardown! }

# Do: interrupt the main thread, and tear down in its ensure block
trap('TERM') { Thread.main.raise(Interrupt) }
```

Any other way out of trap context works too, ex. pushing to a `Queue` or writing to a self-pipe that a thread waits on.

### Forked processes

`#prepare!` resolves dependencies, computes the boot order and runs the `prepare` hooks, but builds no values. That makes it the point to fork from: the parent holds no connections, sockets or threads, and each child builds and starts its own.

```ruby
App.prepare!                 # once, in the parent: requires, validation, dependency order

workers.times do
  fork do
    App.build!
    App.start!(task)         # this process' own values, from here on
    ...
  end
end
```

- **Don't fork a built or started tree.** Threads don't survive `fork`, so a long-running component would report `:started` in the child with nothing running, and file descriptors *do* survive, shared: the child and the parent would write to the same connection. Tearing down or recycling in the child would then run `stop` and `teardown` hooks on resources the parent still owns.
- **Fork from the main thread**, with no lifecycle call in flight. The root's `Monitor` is copied as-is, so forking while another thread holds it leaves the child's copy locked forever.
- **A reconfigured branch comes up to where the tree already is**, and no further: on a prepared tree its new components are prepared but not built, so children forked afterwards build them for themselves. Deferring lowers that ceiling to `:built`, it never raises it.
- **Everything else is per-process.** `#recycle_component!` and `#reconfigure` act on one process' tree, in memory, with no coordination between them: a file watcher has to run in each process that should react to it, as `ActiveSupport::FileUpdateChecker` and Zeitwerk do. Driving one from a signal has the `trap` restriction above, since it takes the root's lock.

### Errors while starting and tearing down

- If a `start` hook raises, the components already started are torn down in reverse order, the component is left `:torn_down`, and the error is re-raised.
- If `stop` or `teardown` hooks raise, every component is still torn down, exactly once, and the first error is re-raised. This holds for anything they raise, `Interrupt` included: a signal handler interrupting the shutdown can't leave part of the tree running, and the root still ends `:torn_down`. A component whose hooks already ran is never torn down again, so `#teardown!` is safe to call once more after one failed.

## Mounting components

A library can declare its components in its own root component, with default implementations:

```ruby
module MyLib
  def self.component
    @component ||= Sourced::Component.new.tap do |s|
      s.declare('logger', T::Interface[:info]) { Logger.new($stdout, progname: 'my_lib') }
      s.declare('store', Store)
      s.component!('store', ['logger']) { build { |logger| MemoryStore.new(logger:) } }
    end
  end
end
```

An application mounts it under a namespace with `#mount(key, mountable)`, which attaches the library's root component as a branch of the app's tree. The app reads its components under the namespace, and can implement (or re-implement) them:

```ruby
App.declare('db', DB) { DB.new }
App.mount('my_lib', MyLib.component)

# Override the library's store, with the app's db
App.component!('my_lib.store', ['db']) { build { |db| DBStore.new(db) } }

App.start!
App['my_lib.store']    # => #<DBStore ...>
MyLib.component['store']  # => the same object
```

Mounted components aren't copied. The tree is made of the same node objects, so the library reads the app's overrides through its own keys, ex. from classes that only know about `MyLib.component`.

Keys can be nested (`App.mount('libs.my_lib', MyLib.component)`), components can mount other components, and a mounted component can keep declaring components: every ancestor indexes them.

### Mountables

`#mount` takes anything that implements `#to_component`, returning a `Sourced::Component`. Components implement it, returning themselves, and a library can implement it so apps mount the library itself:

```ruby
module MyLib
  def self.to_component = component
end

App.mount('my_lib', MyLib.component)
```

`#mount` raises `ArgumentError` for objects that don't respond to `#to_component`, or whose `#to_component` doesn't return a `Sourced::Component`.

`#component!` and `#component` mount components too: given anything that implements `#to_component`, they're an alias to `#mount`.

```ruby
App.component('my_lib', MyLib) # same as App.mount('my_lib', MyLib)
```

Mounting takes no provider or block, so passing either along with a component raises `ArgumentError`.

### Dependencies are relative to the implementing component

Dependency keys are resolved from the component that called `#component!` (or `#component`):

- The library's `component!('store', ['logger'])` depends on `my_lib.logger`.
- The app's `component!('my_lib.store', ['db'])` depends on the app's `db`.

So a library's implementations can only depend on components in its own tree, and an application wires library components to its own components by overriding them.

### Ownership

Components own their declarations and the sub-trees under them. Any component can implement any node below it, but can only declare under nodes it declared itself:

```ruby
App.declare('my_lib.extra', String)
# => Sourced::Component::OwnershipError: my_lib is owned by my_lib: declare it there. This component can only implement it
```

The root of the tree owns the lifecycle. Booting a mounted component directly (`MyLib.component.start!`) raises `SubcomponentError`: boot the root.

`#mount` raises if the component (what `#to_component` returns) is already mounted somewhere, is the root of the tree it's being mounted into, isn't open, or if the key is taken.

### Extension points

Ownership is checked against the component `#declare` is called on, not against the code calling it. So an application can add a declaration to a library's tree by declaring it through the library's own component, ex. a reactor that the library collects with a [wildcard dependency](#wildcard-dependencies):

```ruby
module MyLib
  def self.component
    @component ||= Sourced::Component.new.tap do |c|
      c.declare('runner', Runner)
      c.config!('runner', ['reactors.*']) { |reactors| Runner.new(reactors) }
    end
  end

  # The one place where applications add to MyLib's tree
  def self.reactor(name, type = Reactor) = component.declare("reactors.#{name}", type)
end

App.mount('my_lib', MyLib.component)
MyLib.reactor('emails')                                     # declared in MyLib's tree, so reactors.* includes it
App.component!('my_lib.reactors.emails', ['mailer']) do     # implemented by the app, with the app's deps
  build { |mailer| EmailsReactor.new(mailer) }
end
```

This should be the exception. A library owns its declarations because only the library knows what to do with them: it decides which components exist, what type they have, and what depends on them. An application declaring arbitrary keys in a library's tree is relying on the library's internals, and can break when they change. So:

- Only declare under namespaces that a library documents as extension points, like `reactors` above, and leave everything else to the library.
- Prefer a method that the library provides for it (`MyLib.reactor`) over calling `#declare` on its component directly. The library then decides the key and type, and can change how it stores them.
- Implement the declared components from the application, so they can depend on the application's components. Implementations given to the library's component resolve their dependencies from the library's tree.
- Declare before the root is prepared. Once it's prepared, the whole tree is locked, including mounted components.

## Dependency injection

`#inject(*keys)` builds a module that injects components into a class, as keyword arguments to `#initialize` with readers. Each one defaults to the component's value, read when the object is instantiated.

```ruby
class Dispatcher
  include App.inject('logger', 'my_lib.store')

  def dispatch(event)
    store.append(event)
    logger.info("dispatched #{event}")
  end
end

Dispatcher.new.store                   # => App['my_lib.store']
Dispatcher.new(store: FakeStore.new)   # any dependency can be passed explicitly, ex. in tests
```

- Kwargs are named after the last segment of each key (`'my_lib.store'` => `store`). A hash gives them custom names: `App.inject('my_lib.store' => 'st')`.
- Keys are relative to the component `#inject` is called on: `App.node('my_lib').inject('store')`.
- Injections compose: a class can include several, and keep its own `#initialize` (positional and keyword arguments are passed through). Subclasses inherit them.
- Values are read on instantiation, so classes can be defined before the component is built, and dynamic components give each object a fresh value. Instantiating before the component is built raises `NotBuiltError`.
- Injecting an undeclared key raises `UndeclaredComponentError`, and injecting two components under the same name raises `ArgumentError`.
- Injections never overwrite methods: including one raises `InjectionError` if the class already has a method with an injected name, defined in the class or inherited, including private ones like `Kernel#format`. Inject under another name instead: `App.inject('logger' => 'app_logger')`. Methods defined after the include are the class' own, and replace the reader as usual.

Injectors hold on to the nodes themselves, so a library's classes can inject from the library's own root component, and get the overrides of the application that mounts it:

```ruby
module MyLib
  class Dispatcher
    include MyLib.component.inject('store')
  end
end

App.mount('my_lib', MyLib.component)
App.component!('my_lib.store', ['db']) { build { |db| DBStore.new(db) } }
App.start!

MyLib::Dispatcher.new.store # => #<DBStore ...>, the app's override
```

### `.__component_deps`

Including an injector also defines `.__component_deps` on the class: every component injected into it, including the ones injected into its ancestors, as the key it's registered under mapped to the name it's injected as.

```ruby
class Foo
  include App.inject('logger', 'repos.users' => 'customers')
end

Foo.__component_deps # => { "logger" => :logger, "repos.users" => :customers }
```

- **Keys** are the ones components are **registered** under, never the names they're injected as. **Values** are those names, as symbols, so they can go straight into keyword arguments.
- Inherited dependencies are included, the superclass' first, each class' own in the order they were injected. A component injected twice is listed once, under the name closest to the class: a subclass injecting `'logger' => 'app_logger'` over its parent's `'logger'` reports `:app_logger`.
- Keys are paths from the root of the component's tree, so they follow mounting. `MyLib::Dispatcher` above reports `{ "store" => :store }` while the library is standalone, and `{ "my_lib.store" => :store }` once the app mounts it at `my_lib`: the key the app would use to read it.
- An alias (see `#alias`) is listed under its own key, not its target's.
- A class defining its own `def self.__component_deps` keeps it: unlike the injected readers, this one is never overwritten.
- `Sourced::Component::Injector.deps_for(klass)` returns the same hash for any class or module, which is useful when an injector is included into a module rather than directly into a class: the module gets `.__component_deps`, but classes including it don't.

### `#factory`

Keys and values line up with a component's dependencies and its constructor's keyword arguments, so `#factory(key, constructor)` implements a declared component from a class that injects:

```ruby
class Dispatcher
  include App.inject('logger', 'repos.users' => 'customers')
end

App.declare('dispatcher', Dispatcher)
App.factory('dispatcher', Dispatcher)   # Dispatcher.new(logger:, customers:)
```

which is the same as writing out what the class already declares:

```ruby
deps = Dispatcher.__component_deps      # { "logger" => :logger, "repos.users" => :customers }
App.config('dispatcher', deps.keys) { |*values| Dispatcher.new(**deps.values.zip(values).to_h) }
```

- **The injected components become the component's dependencies**, so it's built after them and [`#graph`](#graph) shows the edges.
- **Values are passed to the constructor**, so each dependency is read once per build. The injector takes the keyword arguments it's given instead of reading the components itself, which matters for a dynamic dependency: the instance and the build see the same value.
- **It's dynamic**, like `#config`: a new instance on every read. For one instance, built once, use `App.config!('dispatcher', deps.keys) { ... }` with the block above.
- **Any class works.** One that injects nothing is built with `new` and no arguments, and so has no dependencies. One that needs positional arguments doesn't fit: `#factory` only passes keywords.
- **Inherited injections are included**, since `.__component_deps` includes them.
- **Declare the key first.** `#factory` implements an existing declaration, and the built instance is parsed through its declared type like any other value.
- **Keys are paths from the root of the injector's tree** (see above), so call `#factory` on that root. Calling it on a component mounted inside that tree resolves them relative to itself instead, and `#prepare!` then raises `MissingDependencyError`.

## Inspecting the tree

```ruby
App.index.keys
# => ["db", "my_lib", "my_lib.logger", "my_lib.store"]

App.node('my_lib.store')
# => #<Sourced::Component my_lib.store Store (singleton, started)>

node = App.node('my_lib.store')
node.path            # => "my_lib.store"
node.key             # => "store"
node.parent          # => the my_lib component
node.root            # => App
node.owner           # => the component that declared it
node.type            # => the declared type
node.description     # => what it's for, as given to #declare. nil if not described
node.implementation  # => deps, mode (:singleton, :dynamic or :alias) and the implementing component
node.dep_nodes       # => the components it depends on, wildcards included. See #graph for keys
node.children        # => { segment => Component }
node.namespace?      # => no type and no implementation
node.removed?        # => whether a #reconfigure dropped it from the tree
```

### `#tree`

Returns a `Sourced::Component::Tree` of the components under a component: how components are nested, which components are mounted, and who declared and implemented each one. (`#graph`, below, shows how components depend on each other instead.)

```ruby
puts App.tree
```

```
(root)
├── db DB (singleton, started)
├── my_lib [mounted]
│   ├── logger Interface[info] (singleton, started)
│   └── store Store (singleton, started) implemented by (root)
└── cache
    └── redis String (singleton, started)
        └── pool Integer (not implemented, open)
```

- **Mounted components** are marked `[mounted]`, and namespaces (no type, no implementation) are shown by their key alone.
- **`implemented by`** marks components implemented by a component other than the one that declared them, ex. an app overriding a library's component. `(root)` is the root of the tree.
- **Called on a mounted component,** it renders only the tree under it: `MyLib.component.tree`.

`tree.root` is a `Tree::Node`, with `#children`, and `tree.to_h` returns nested hashes:

```ruby
tree = App.tree
tree.status # => :started, the root's status
tree.root.children.map(&:key) # => ["db", "my_lib", "cache"]

store = tree.root.children[1].children[1]
store.key          # => "store"
store.path         # => "my_lib.store"
store.type         # => the declared type
store.type_name    # => "Store"
store.description  # => as given to #declare. nil if not described
store.namespace    # => false
store.mounted      # => false, true for mounted components
store.implemented  # => true
store.mode         # => :singleton
store.status       # => :started
store.owner        # => "my_lib", the full path of the component that declared it (nil for the root)
store.implementer  # => nil, the full path of the component that implemented it (nil for the root)
store.overridden?  # => true: implemented by a component other than its owner
store.children     # => []
```

`Tree#to_mermaid` returns a top-down [Mermaid](https://mermaid.js.org) flowchart of the tree:

```ruby
puts App.tree.to_mermaid
```

```mermaid
flowchart TD
  n0{{"(root)"}}:::component
  n1["db<br/>DB<br/><i>singleton, started</i>"]:::started
  n2{{"my_lib"}}:::component
  n3["logger<br/>Interface[info]<br/><i>singleton, started</i>"]:::started
  n4["store<br/>Store<br/><i>singleton, started</i><br/><i>implemented by (root)</i>"]:::started
  n5("cache"):::namespace
  n6["redis<br/>String<br/><i>singleton, started</i>"]:::started
  n7["pool<br/>Integer<br/><i>not implemented</i>"]:::unimplemented
  n0 --> n1
  n0 --> n2
  n2 --> n3
  n2 --> n4
  n0 --> n5
  n5 --> n6
  n6 --> n7
  classDef started fill:#dcfce7,stroke:#16a34a
  classDef unimplemented fill:#fef9c3,stroke:#ca8a04,stroke-dasharray:4 3
  classDef namespace fill:#ffffff,stroke:#a1a1aa
  classDef component fill:#fafafa,stroke:#18181b,stroke-width:2px
```

- **Edges point from each node to its children.**
- **Components** (the root of the tree, and mounted components) are hexagons, and **namespaces** are rounded and plain.
- **Components** are drawn like in `Graph#to_mermaid`: singletons are rectangles, dynamic components are rounded, colored by status, and unimplemented ones are yellow and dashed. Components implemented by another component say which one.

### `#graph`

Returns a `Sourced::Component::Graph` describing the components under a component, useful for tooling, visualisation or debugging. Components are listed by their full path from the root, in dependency order once the tree is prepared, and in declaration order before that. Namespaces without an implementation are left out.

```ruby
graph = App.graph
graph.status     # => :built, the root's status
graph.components # => an array of hashes, one per component

graph.to_h
# {
#   status: :built,
#   components: [
#     {
#       key: 'my_lib.store',                 # full path from the root
#       type: <Plumb type>,                  # the declared type
#       type_name: 'Interface[append]',      # readable version of it
#       description: 'Where events go',      # as given to #declare. nil if not described
#       implemented: true,
#       mode: :singleton,                    # :singleton, :dynamic or :alias. nil if not implemented
#       status: :built,
#       deps: ['db'],                        # full paths of the components this one depends on
#       missing: [],                         # deps that aren't declared, or are namespaces without an implementation
#       dependents: ['app'],                 # components in the graph that depend on this one
#       provider: <provider>                 # the provider, or the block of #config!/#config. nil for blocks of hooks
#     },
#     ...
#   ]
# }
```

It's a graph rather than a tree, since several components can share a dependency. Each component lists both `deps` and `dependents`, so you can walk the graph in either direction. Dependencies are resolved from the component that implemented each component, so an app's override of a library component lists the app's dependencies.

Calling `#graph` on a mounted component describes only the components under it, ex. `MyLib.component.graph` lists `my_lib.*`. Their `deps` can point outside it (to an app's components, through its overrides), and `dependents` only include components in that graph.

### Mermaid diagrams

`Graph#to_mermaid` returns a [Mermaid](https://mermaid.js.org) flowchart of the dependency graph, which GitHub, many docs tools and editors render natively.

```ruby
puts App.graph.to_mermaid
```

```mermaid
flowchart LR
  c0["db<br/>DB<br/><i>singleton, started</i>"]:::started
  c1["my_lib.logger<br/>Interface[info]<br/><i>singleton, started</i>"]:::started
  c2["my_lib.store<br/>Interface[append]<br/><i>singleton, started</i>"]:::started
  c3(["request_id<br/>String<br/><i>dynamic, started</i>"]):::started
  c0 --> c2
  classDef started fill:#dcfce7,stroke:#16a34a
```

- **Arrows point from each dependency to the components that depend on it,** which is the order they're built and started in.
- **Each node shows** the full path, the declared type, and the mode and status.
- **Shapes:** singletons are rectangles and dynamic components are rounded.
- **Nodes are colored by status.** Declared but unimplemented components (yellow) and dependencies that aren't declared (red) have dashed borders, so problems that `#prepare!` would reject are visible in the diagram. In a mounted component's graph, dependencies outside it are drawn with a light dashed border.
- **Label text is escaped,** so type names with brackets, pipes or quotes are safe.

## Events

Declaring, implementing and every lifecycle step publish an event to the root's notifier, ex. for telemetry:

```ruby
App.notifier.subscribe('components.built') do |event|
  Metrics.timing("boot.#{event.payload.key}", event.payload.duration)
end
```

### Event types

| Type | When | Payload |
| --- | --- | --- |
| `components.declared` | `#declare` | `key`, `type_name` |
| `components.implemented` | a component is implemented, or re-implemented | `key`, `mode`, `deps`, `implementer`, `override` |
| `components.preparing` / `components.prepared` | around a component's `prepare` hooks | `key`, and `duration` when finished |
| `components.building` / `components.built` | around a **singleton**'s `build` hooks | `key`, and `duration` when finished |
| `components.starting` / `components.started` | around a component's `start` hooks | `key`, and `duration` when finished |
| `components.stopping` / `components.stopped` | around a component's `stop` hooks, when stopped by key (on `#teardown!`, they're part of tearing down) | `key`, and `duration` when finished |
| `components.tearing_down` / `components.torn_down` | around a component's `teardown` hooks | `key`, and `duration` when finished |
| `components.deferred` | `#defer` | `key`, `deferrer` (the full path of the component that deferred it, `nil` for the root) |
| `components.removed` | a component `#reconfigure` dropped from the tree | `key`, `remover` (the full path of the component that reconfigured, `nil` for the root) |
| `components.failed` | a component's hook (or type check) raised | `key`, `stage`, `error_class`, `error_message`, `backtrace` |
| `root.preparing` / `root.prepared` | around `#prepare!` | `duration` when finished |
| `root.building` / `root.built` | around `#build!` | `duration` when finished |
| `root.starting` / `root.started` | around `#start!` | `duration` when finished |
| `root.recycling` / `root.recycled` | around `#recycle_component!`, `#recycle_components!` and `#recycle!` | `duration` when finished |
| `root.reconfiguring` / `root.reconfigured` | around `#reconfigure` | `duration` when finished |
| `root.tearing_down` / `root.torn_down` | around `#teardown!` | `duration` when finished |
| `root.failed` | a lifecycle step raised | `stage`, `error_class`, `error_message`, `backtrace` |

- **Every payload also has `pid`, `thread_id` and `fiber_id`:** the process, thread and fiber the event was published from (`Process.pid`, `Thread.current.object_id`, `Fiber.current.object_id`). Lifecycle events are published by whatever runs that step, so `components.started` shows where a component started.
- **`key`** is the component's full path from the root, ex. `sourced.db`.
- **`deps`** are relative to the `implementer`, the full path of the component that implemented the component (`nil` for the root).
- **`duration`** is in seconds, measured with a monotonic clock.
- **`stage`** is one of `:prepare`, `:build`, `:start`, `:stop`, `:teardown`, `:recycle` or `:reconfigure`.
- **Errors are described, not attached:** `error_class`, `error_message` and `backtrace` are strings, so events stay serializable (see below). The error itself is re-raised to the caller of the lifecycle method.

A few rules:

- **Build events are only published for singletons.** Dynamic components are built on every read, and publishing each one would be too noisy.
- **Events are only published for steps that run.** Repeat calls to `#prepare!`, `#build!` and friends are silent.
- **Failures are published before the error is re-raised.** A failed `#start!` publishes, in order: `components.failed` for the failing component, the teardown events from the rollback, then `root.failed`.

  ```
  root.starting
  components.starting a → components.started a
  components.starting b → components.failed b
  components.tearing_down a → components.torn_down a
  root.failed
  ```

### Event classes

Events are [`Sourced::Message`](https://github.com/ismasan/sourced-message) structs, all subclasses of `Sourced::Component::Event`:

```
Sourced::Message
└── Sourced::Component::Event                        # payload: pid, thread_id, fiber_id
    ├── Sourced::Component::Events::RootEvent      # root.*
    └── Sourced::Component::Events::ComponentEvent   # components.*, adds key
```

Each event type is a class, ex. `Sourced::Component::Events::ComponentBuilt`, with the usual message attributes (`id`, `type`, `created_at`, `metadata`, `payload`, ...). They're registered in `Sourced::Component::Event.registry`, which is also visible from `Sourced::Message.registry`:

```ruby
Sourced::Component::Event.registry['components.built'] # => Sourced::Component::Events::ComponentBuilt
```

So events can be serialized with Sourced::Message codecs, ex. to ship them to another process:

```ruby
codec = Sourced::Message::JSONCodec.default.compile!
App.notifier.subscribe(Sourced::Component::Event) { |event| queue << JSON.dump(codec.encode(event)) }
```

That's also why payloads only hold JSON-friendly values: `JSONCodec#compile!` checks every message type in the process, these events included.

### The default notifier

`Sourced::Component.new` creates a `Sourced::Component::Notifier`. Every component in a tree publishes to its root's notifier, so `App.notifier` and `MyLib.component.notifier` are the same once `MyLib` is mounted. Events published by a component before it's mounted (ex. a library's declarations) go to its own notifier, so subscribe on the root before mounting and declaring, or before booting for lifecycle events.

```ruby
# by type string (or symbol)
App.notifier.subscribe('root.started') { |event| ... }

# by class. Also matches subclasses
App.notifier.subscribe(Sourced::Component::Events::ComponentStarted) { |event| ... }
App.notifier.subscribe(Sourced::Component::Events::ComponentEvent) { |event| ... } # all component events
App.notifier.subscribe(Sourced::Component::Event) { |event| ... }                  # everything
```

- **Unknown type strings raise `ArgumentError`,** so a typo can't silently subscribe to nothing.
- **Handlers run synchronously,** in the order they subscribed. They run in the thread or fiber performing the lifecycle step, while it holds the root's lock. Keep handlers fast, or hand the work off to a queue.
- **Errors raised by handlers propagate.** A handler that raises during `#start!` fails the boot and triggers the rollback.
- **Subscribing is thread safe,** and it can happen at any time, including after the component is locked.

### Custom notifiers

Pass any object that responds to `#publish(event)` and `#subscribe(event_class_or_type, &block)` to the root:

```ruby
class OTelNotifier
  def publish(event) = Tracer.add_event(event.type, attributes: event.payload.to_h)
  def subscribe(...) = raise(NotImplementedError)
end

App = Sourced::Component.new(notifier: OTelNotifier.new)
```

The notifier is checked when the component is created. An object without these methods raises `Plumb::ParseError`.

## Errors

All errors inherit from `Sourced::Component::ComponentError`, except type mismatches, which raise `Plumb::ParseError` naming the component (without the value, which can hold secrets):

```
Plumb::ParseError: db.port: Must be a Integer
Plumb::ParseError: user: {age: "Must be a Integer"}
```

| Error | Raised when |
| --- | --- |
| `DeclarationOverrideError` | declaring or mounting on a key that's already declared |
| `OwnershipError` | declaring or mounting under nodes owned by another component |
| `LockedComponentError` | changing the tree after it's prepared, mounting a component that isn't open, recycling or reconfiguring while the root is booting, or a nested `#reconfigure` |
| `SubcomponentError` | booting a mounted component, or mounting a component that's already mounted |
| `UndeclaredComponentError` | implementing or reading an undeclared key, or reading a namespace |
| `UnimplementedComponentError` | preparing with declared (or deferred) components that have no implementation |
| `MissingDependencyError` | preparing with dependencies that aren't declared or implemented |
| `CircularDependencyError` | preparing with dependency cycles |
| `NotBuiltError` | reading values before the component is built, reading one that was recycled away, or recycling before the root is built |
| `TornDownError` | starting a component that's torn down, or starting, stopping or recycling a component by key once its root is torn down |
| `NotStartedError` | starting or stopping a component by key before its root is started |
| `RemovedComponentError` | reading a component that `#reconfigure` removed from the tree |
| `InjectionError` | including an injector in a class that already has a method with an injected name, or already injects it |

## Thread safety

Declaring, implementing, mounting and lifecycle methods are synchronized with a `Monitor` on the root of the tree (mounted components share their host's). A component can be booted from multiple threads: concurrent callers wait for the first one to finish, and then no-op. Reads (including injected defaults) take no lock, as values are immutable once built.

## Development

After checking out the repo, run `bin/setup` to install dependencies. Then, run `bundle exec rake spec` to run the tests. You can also run `bin/console` for an interactive prompt that will allow you to experiment.

Run the example with `bundle exec ruby examples/tree.rb` (Ctrl-C to stop).

To install this gem onto your local machine, run `bundle exec rake install`. To release a new version, update the version number in `version.rb`, and then run `bundle exec rake release`, which will create a git tag for the version, push git commits and the created tag, and push the `.gem` file to [rubygems.org](https://rubygems.org).

## License

The gem is available as open source under the terms of the [MIT License](https://opensource.org/licenses/MIT).
