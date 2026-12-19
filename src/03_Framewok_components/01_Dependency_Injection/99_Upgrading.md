# Upgrading

## /!\ Breaking: `Container::dump()` removed

`Container::dump()`, and the protected helpers it alone used
(`parseContainer()`, `parseItem()`, `write()`), are gone, along with the
dead `$processed` and `$outOfRequestScopeTypes` properties. The method
built every shared service of the site and wrote their type and value in
clear text to `pimple.json` — a tool for IDE autocompletion that nothing
in the framework or the generator called, that crashed without a
`pimple_dump.output_dir` or `ROOT_DIR` set, and that could publish server
paths and any parameter a project stored in the container (an API key,
for example) if its output folder was under the web root.

**Migration**: if your own code called `Container::getInstance()->dump()`,
remove the call. Modern IDEs infer container contents from your code's
own type hints; no replacement is provided.

## Stricter `setInstance()`

`SingletonTrait::setInstance()` (used by `Container` and by every other
framework singleton — the `Loader`, `Request`, `Sanitizer`,
`AssetManager`) now rejects a value that isn't an instance of the class
it's called on, or of a subclass, with an `\InvalidArgumentException`.
Previously it accepted any `SingletonInterface` and replaced the shared
instance anyway, so passing the wrong singleton by mistake (the HTTP
request instead of the container, for example) surfaced as a confusing
failure far away, at the next `$container['key']` read.

**Migration**: no change needed for a correct call —
`Container::setInstance($container)` with an actual `Container` still
works exactly as before. Only a call that passed something else now
throws, instead of silently corrupting the shared instance.
