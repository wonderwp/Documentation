# Dry run, focus, limit and verbose

Four flags come up in most maintenance commands: simulate instead of writing, restrict to a few items, cap how many to process, and print more detail. `wonderwp/task` ships one trait pair per flag, so you declare them instead of rewriting them.

## The four traits

Each flag is three small pieces, all under `WonderWp\Component\Task\Traits`:

| Flag | State trait | `synopsis` trait | Interface (constant + contract) |
|---|---|---|---|
| `--dry-run` | `HasDryRun` | `HasDryRunArg` | `HasDryRunInterface::DRY_RUN_ARG` |
| `--focus=<ids>` | `HasFocus` | `HasFocusArg` | `HasFocusInterface::FOCUS_ARG` |
| `--limit=<n>` | `HasLimit` | `HasLimitArg` | `HasLimitInterface::LIMIT_ARG` |
| `--verbose` | `HasVerbose` | `HasVerboseArg` | `HasVerboseInterface::VERBOSE_ARG` |

- The **state trait** (`HasDryRun`…) stores the value and exposes a getter/setter (`isDryRun()` / `setDryRun()`, `getFocus()` / `setFocus()`, `getLimit()` / `setLimit()`, `isVerbose()` / `setVerbose()`).
- The **arg trait** (`HasDryRunArg`…) provides a static `get*ArgDefinition()` method, a ready-made entry for your `getArgsDefinition()['synopsis']` array (see [Declaring a command](01_Declaring_a_command.md)).
- The **interface** declares the flag's constant (the key WP-CLI puts it under in `$assocArgs`) and the getter/setter contract. Implement it so another piece of code can type-check `instanceof HasDryRunInterface` rather than the trait itself.

A command run from cron or CI often has its output end up in a log file: avoid printing secrets or personal data under `--verbose`.

Nothing here reads WP-CLI's arguments for you: your command still copies `$assocArgs` into the state traits in `__invoke()`. For `--limit` and `--focus`, `HasLimitArg`/`HasFocusArg` also provide a validated reader (`parseLimitArg()`, `parseFocusArg()`): use them instead of casting `$assocArgs` yourself, see "Argument types" below.

## Combining them in a command

```php
<?php

namespace MyVendor\Plugin\Library\Commands;

use WonderWp\Component\Task\Definition\AbstractWpCliCommand;
use WonderWp\Component\Task\Definition\WpCliCommandInterface;
use WonderWp\Component\Task\Traits\HasDryRun;
use WonderWp\Component\Task\Traits\HasDryRunArg;
use WonderWp\Component\Task\Traits\HasDryRunInterface;
use WonderWp\Component\Task\Traits\HasLimit;
use WonderWp\Component\Task\Traits\HasLimitArg;
use WonderWp\Component\Task\Traits\HasLimitInterface;

class CleanupOrdersCommand extends AbstractWpCliCommand implements WpCliCommandInterface, HasDryRunInterface, HasLimitInterface
{
    use HasDryRun;
    use HasDryRunArg;
    use HasLimit;
    use HasLimitArg;

    public static function getName(): string
    {
        return 'library cleanup-orders';
    }

    public static function getArgsDefinition(): array
    {
        return [
            'shortdesc' => 'Delete abandoned orders.',
            'synopsis' => [
                self::getDryRunArgDefinition(),
                self::getLimitArgDefinition(),
            ],
        ];
    }

    public function __invoke(array $args, array $assocArgs)
    {
        $this->setDryRun(isset($assocArgs[HasDryRunInterface::DRY_RUN_ARG]));
        $this->setLimit($this->parseLimitArg($assocArgs));

        if ($this->isDryRun()) {
            \WP_CLI::log('Dry run: no order will be deleted.');
        }

        // ... delete up to $this->getLimit() abandoned orders ...

        \WP_CLI::success('Done.');
    }
}
```

Run it with `wp library cleanup-orders --dry-run --limit=50`.

## Argument types

`HasDryRunArg` and `HasVerboseArg` declare a `flag` (no value, just present or absent: read with `isset($assocArgs[...])`). `HasFocusArg` and `HasLimitArg` declare an `assoc` argument (`--focus=12,34` or `--limit=50`): WP-CLI hands both over as raw strings, with nothing ruling out `--limit=-1` or `--focus=12,abc`. Read them with the trait's own validated reader rather than casting `$assocArgs` yourself:

- `parseLimitArg($assocArgs)` returns a positive `int`, or `null` when `--limit` is absent; any other value (`0`, `-1`, `abc`, `10abc`) throws `InvalidArgumentException`.
- `parseFocusArg($assocArgs)` returns a list of trimmed, non-empty strings, or `null` when `--focus` is absent. The values are still raw command-line data: cast or validate them (`absint()`, an allowlist…) before using them in a query, a path or any other sink.

`HasFocusArg` accepts an optional `$description` on `getFocusArgDefinition()` if the default wording does not fit your command.

## See also

- [Declaring a command](01_Declaring_a_command.md) — how `getArgsDefinition()` feeds `\WP_CLI::add_command()`
- [Reporting progress](04_Reporting_progress.md) — pairs well with `--limit` and `--verbose` on long-running commands
- [Reference](90_Reference.md) — the traits and interfaces, with their constants
