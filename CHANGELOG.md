## [Unreleased]

- `#declare(key, type, description: '...')`: describe what a component is for. Read back with `#description`, and in `#tree` and `#graph`, to generate documentation or CLIs from a component tree
- `#on_dir_load { |source, constants| }`: hear of every constant the files of a `#from_dir` define, installable or not, each time they install or reload
- `#install_dirs!`: load the files of every `#from_dir` and declare their components on an open tree, before `#prepare!`, so classes loaded earlier (ex. by Zeitwerk's `#eager_load`) can inject them
- `#from_dir(glob)`: declare components from the files in a directory, with `.__install_component`, and reconfigure them when the tree's Zeitwerk loader reloads
- `Sourced::Component::Installable`: the default `.__install_component`, `c.declare(self).factory(self)`, and `.__abstract_component!` for base classes
- `#from_dir(glob, root: dir)`, rooted at the directory it scans: each top-level directory is a branch, reloaded together
- Files loaded by `#from_dir` can inject each other's components, in any order
- `#reconfigure([keys])` re-declares several branches at once, validated together
- `Sourced::Component.new(loader:)` and `#loader=`: the tree's code loader, for `#from_dir`. `MissingLoaderError` without one
- `stop` lifecycle hook: runs when a started component is stopped, and before `teardown` when the root is torn down
- `#defer(key)`: the root's `#start!` skips the component, and everything depending on it
- `#start_component!`, `#stop_component!` and `#restart_component!` start and stop components by key, following the dependency graph
- `components.deferred`, `components.stopping` and `components.stopped` events, and `NotStartedError`
- `#tree` and `#graph` show deferred and stopped components
- `.__component_deps` on classes including an injector: every component injected into them, including inherited ones, as the key it's registered under mapped to the name it's injected as
- `#factory(key, constructor)` implements a declared component from a class that injects, taking its dependencies and its constructor's keyword arguments from `.__component_deps`
- `#recycle_component!`, `#recycle_components!` and `#recycle!` run a component's whole lifecycle again, leaving every affected component in the status it was in. A recycle that raises can be retried: components remember the status to restore until one completes
- `root.recycling` and `root.recycled` events
- `#reconfigure(key) { |branch| ... }` re-declares one branch of a booted tree from scratch: what the block doesn't declare is removed, unchanged components keep running, and the new declaration set is validated before anything is torn down, so a failure leaves the tree as it was
- `root.reconfiguring`, `root.reconfigured` and `components.removed` events, and `RemovedComponentError`
- Document forking after `#prepare!`, with `#build!` and `#start!` in each child
- Fix: `#teardown!` left the rest of the tree running, and the root `:started`, when a hook raised something that wasn't a `StandardError` (ex. the `Interrupt` a signal handler raises). Every component is now torn down exactly once, and a component whose hooks already ran is never torn down again

## [0.1.0] - 2026-10-04

- Initial release
