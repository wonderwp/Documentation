# Task (CLI)

The `wonderwp/task` package turns a class into a WP-CLI command. Drop a command class in your plugin: it is discovered and registered automatically, there is no service to write and nothing to wire in your manager.

## When to use it

- You want to give administrators or deployment scripts a `wp <command>` to run (sync data, clean up, warm a cache…).
- You want the common `--dry-run`, `--focus`, `--limit` and `--verbose` flags without re-inventing them for every command.
- To log a command's output, use [wonderwp/logging](../08_Logging/index.md)'s `WpCliLogger`.

## Quick start

`composer require wonderwp/task` (PHP ^8.3, WordPress 7)

Create `includes/Commands/SyncBooksCommand.php` in your plugin:

```php
<?php

namespace MyVendor\Plugin\Library\Commands;

use WonderWp\Component\Task\Definition\AbstractWpCliCommand;
use WonderWp\Component\Task\Definition\WpCliCommandInterface;

class SyncBooksCommand extends AbstractWpCliCommand implements WpCliCommandInterface
{
    public static function getName(): string
    {
        return 'library sync-books';
    }

    public function __invoke(array $args, array $assocArgs)
    {
        \WP_CLI::success('Books synced.');
    }
}
```

That's all. When your plugin manager runs **under WP-CLI**, the framework scans `includes/Commands/` on `init` and calls `WP_CLI::add_command('library sync-books', …)` for you — nothing runs on a regular web request. Run it with `wp library sync-books`.

## Key concepts

- **Command** — a `WP_CLI_Command` subclass that names itself and, if needed, declares its CLI arguments. → [Declaring a command](01_Declaring_a_command.md)
- **Automatic discovery** — every command placed in `includes/Commands/` is found and registered, for each plugin. → [Automatic discovery](02_Automatic_discovery.md)
- **Argument traits** — ready-made `--dry-run`, `--focus`, `--limit` and `--verbose` flags, as traits you add to a command. → [Dry run, focus, limit and verbose](03_Dry_run_focus_limit_and_verbose.md)
- **Progress bar** — a thin wrapper around WP-CLI's progress bar, behind an interface. → [Reporting progress](04_Reporting_progress.md)

## Configuration

- **Discovery folder** — set the manager config keys `discoveryPathsRoots` and `commandService.discoverFolderSuffix` (default: `<path.root>/includes/Commands/`). → [Automatic discovery](02_Automatic_discovery.md)

Full list of container keys, manager service slots and hooks: [Reference](90_Reference.md)

## Going further

- [Declaring a command](01_Declaring_a_command.md) — name, CLI arguments, running it, the registration response
- [Automatic discovery](02_Automatic_discovery.md) — how commands are found, discovery rules, changing the folder
- [Dry run, focus, limit and verbose](03_Dry_run_focus_limit_and_verbose.md) — the four reusable argument traits
- [Reporting progress](04_Reporting_progress.md) — `WpCliProgressBar` and the `ProgressInterface`
- [Overriding command registration](05_Overriding_command_registration.md) — rarely needed: register commands by hand, or add behaviour around registration
- [Reference](90_Reference.md) — container keys, service slots, hooks, public API
- [Upgrading](99_Upgrading.md) — from `TaskServiceInterface` to `CommandServiceInterface`

## See also

- [Logging](../08_Logging/index.md) — `WpCliLogger`, to log from a command
- [Services](../../02_Creating_a_plugin/04_Services/index.md) and [Plugin manager](../../02_Creating_a_plugin/03_Plugin_architecture/04_Plugin_Manager.md) — how services plug into a plugin
