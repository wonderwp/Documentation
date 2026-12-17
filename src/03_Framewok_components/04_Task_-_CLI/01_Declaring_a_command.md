# Declaring a command

This page shows what a command class contains, how it is named and how WordPress sees its registration.

## A minimal command

A command extends `WonderWp\Component\Task\Definition\AbstractWpCliCommand` (itself a `\WP_CLI_Command`) and implements `WonderWp\Component\Task\Definition\WpCliCommandInterface`:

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

- **`getName()`** is the command line WP-CLI exposes. A space creates a namespace: `wp library sync-books`.
- **`__invoke()`** runs the command. `$args` holds the positional arguments, `$assocArgs` the `--key=value` and `--flag` ones.

## Declaring CLI arguments

Override the static `getArgsDefinition(): array`, inherited from `AbstractWpCliCommand` (default: `[]`, no arguments). It is passed as-is to `\WP_CLI::add_command()`, so it follows [WP-CLI's own `$args` format](https://make.wordpress.org/cli/handbook/references/internal-api/wp-cli-add-command/): a `shortdesc` and a `synopsis` array, one entry per argument.

```php
<?php

namespace MyVendor\Plugin\Library\Commands;

use WonderWp\Component\Task\Definition\AbstractWpCliCommand;
use WonderWp\Component\Task\Definition\WpCliCommandInterface;

class ImportBooksCommand extends AbstractWpCliCommand implements WpCliCommandInterface
{
    public static function getName(): string
    {
        return 'library import-books';
    }

    public static function getArgsDefinition(): array
    {
        return [
            'shortdesc' => 'Import books from a CSV file.',
            'synopsis' => [
                [
                    'name' => 'file',
                    'type' => 'positional',
                    'description' => 'Absolute path to the CSV file.',
                    'optional' => false,
                ],
            ],
        ];
    }

    public function __invoke(array $args, array $assocArgs)
    {
        [$file] = $args;

        if (!is_readable($file)) {
            \WP_CLI::error("Cannot read {$file}.");
        }

        \WP_CLI::success("Imported books from {$file}.");
    }
}
```

For a flag or a named argument, see the ready-made definitions in [Dry run, focus, limit and verbose](03_Dry_run_focus_limit_and_verbose.md): they return a `synopsis` entry you can add to your own array.

## What registration does

Your command does not call `\WP_CLI::add_command()` itself. [Automatic discovery](02_Automatic_discovery.md) instantiates your class and passes it to the command service, which does:

```php
\WP_CLI::add_command($command::getName(), $command, $command::getArgsDefinition());
```

The result is a `WonderWp\Component\Task\Response\CommandRegistrationResponse`: `isSuccess()` is `true` when WP-CLI accepted the command (for example, not already taken by another plugin). Registration never throws; a failed registration is silent unless you read the response, which only [a custom command service](05_Overriding_command_registration.md) does.

## Running it

Outside WP-CLI, [discovery never runs](02_Automatic_discovery.md) and your command is never built or invoked. `getName()` and `getArgsDefinition()` are static and safe to call anywhere, but never call `__invoke()` directly from front-end or admin code. Run the command with `wp library sync-books`, from the same host as your WordPress install.

## See also

- [Automatic discovery](02_Automatic_discovery.md) — how this class gets found and registered
- [Dry run, focus, limit and verbose](03_Dry_run_focus_limit_and_verbose.md) — reusable argument definitions
- [WP-CLI commands cookbook](https://make.wordpress.org/cli/handbook/guides/commands-cookbook/) — positional vs. assoc vs. flag arguments, exit codes
- [Reference](90_Reference.md) — the `CommandInterface` and `WpCliCommandInterface` contracts
