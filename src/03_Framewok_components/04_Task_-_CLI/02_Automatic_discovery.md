# Automatic discovery

This page explains how your commands are found and registered without any code on your side, and how to change where they are looked for.

## How it works

Put your [commands](01_Declaring_a_command.md) in `includes/Commands/`. Nothing else is needed: no service to write, nothing to declare in your manager.

When your plugin manager runs (`wwp.abstract_manager.run`), the framework gives it a default command service. **Only when running under WP-CLI** (the `WP_CLI` constant is defined and true), on `init` (priority 9), this service:

1. scans the discovery folder of your plugin, `includes/Commands/` by default;
2. instantiates each concrete command class it finds;
3. registers it with `\WP_CLI::add_command()`.

Each plugin manager gets its own service, which only registers the commands of its own plugin.

Discovery never runs outside WP-CLI: on a regular web, REST, ajax or cron request, the service does nothing at all — it does not scan the folder, include its files, or build any class. `wp-cli/wp-cli` is only needed under WP-CLI, so it can stay in `require-dev` (or be installed globally outside Composer): a command class extends `\WP_CLI_Command`, but that class is never touched on the web.

## Discovery rules

Discovery relies on the autoloader of [wonderwp/service](https://github.com/wonderwp/Service) (container key `wwp.service.servicesAutoloader`):

- the folder is scanned recursively, and every `.php` file is included;
- each file must declare one class, inside a namespace. A file without a namespace is ignored;
- a class is only instantiated if it implements `WonderWp\Component\Task\Definition\WpCliCommandInterface`, is concrete (not abstract) and its constructor takes no required argument — an abstract base class, a helper, or a command whose constructor needs a dependency is left alone: no `new`, no `register()`;
- each instantiated class is then registered as a command;
- the list of discovered files is cached, and the cache is invalidated when a file is added, removed or modified.

## Changing the discovery folder

The service reads two keys from the plugin manager config:

| Key | Default | Role |
|---|---|---|
| `path.root` | — | Root directory of the plugin, set by your manager. |
| `discoveryPathsRoots` | `['commands' => '<path.root>/includes/']` | Root directories to scan. |
| `commandService.discoverFolderSuffix` | `Commands` | Folder appended to each root. |

For example, to look for commands in `src/Commands/` instead, in your manager's `register()`:

```php
// In your plugin manager's register() method:
$this->setConfig('discoveryPathsRoots', ['commands' => $this->getConfig('path.root') . 'src/']);
```

`discoveryPathsRoots` is shared by the other services that discover classes the same way (post types, taxonomies, hooks…). Each one appends its own folder suffix to the roots you set.

## When a command does not show up

Registration never throws. If discovery does not run, or WP-CLI refuses the command (for example, the name is already taken), the command is simply missing from `wp help`, and automatic discovery does not log anything. Check that:

- you are running WP-CLI (`wp …`), not a regular HTTP request: discovery only runs when the `WP_CLI` constant is defined and true, not merely because the `\WP_CLI` class happens to be loadable;
- the file is under the discovery folder and declares a namespaced class;
- the class implements `WpCliCommandInterface`, is not abstract, and its constructor takes no required argument;
- no other plugin already registered the same `getName()`.

To log registration failures, see [Overriding command registration](05_Overriding_command_registration.md).

## Security considerations

Discovery is limited to WP-CLI runs, but once it runs it still includes and runs every PHP file under the discovery paths:

- build the discovery paths from your manager config only, never from request data or database options that users can change;
- keep only your own command classes in the discovery folder — a script with top-level side effects, dropped there by mistake, would still run for whoever has shell access to `wp`.

## See also

- [Declaring a command](01_Declaring_a_command.md) — what a command class contains
- [Overriding command registration](05_Overriding_command_registration.md) — when the default behaviour is not enough
- [Plugin manager](../../02_Creating_a_plugin/03_Plugin_architecture/04_Plugin_Manager.md) — how configs plug into a manager
- [Reference](90_Reference.md) — container keys, service slots and hooks
