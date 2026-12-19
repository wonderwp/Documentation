# Reporting progress

For a command that loops over many items, `wonderwp/task` wraps WP-CLI's own progress bar behind `WonderWp\Component\Task\Progress\ProgressInterface`.

## Using the progress bar

```php
<?php

namespace MyVendor\Plugin\Library\Commands;

use WonderWp\Component\Task\Definition\AbstractWpCliCommand;
use WonderWp\Component\Task\Definition\WpCliCommandInterface;
use WonderWp\Component\Task\Progress\WpCliProgressBar;

class ReindexBooksCommand extends AbstractWpCliCommand implements WpCliCommandInterface
{
    public static function getName(): string
    {
        return 'library reindex-books';
    }

    public function __invoke(array $args, array $assocArgs)
    {
        $bookIds = get_posts(['post_type' => 'book', 'fields' => 'ids', 'numberposts' => -1]);

        $progress = new WpCliProgressBar();
        $progress->initWith('Reindexing books', count($bookIds));

        foreach ($bookIds as $bookId) {
            // ... reindex $bookId ...
            $progress->tick();
        }

        $progress->finish();
    }
}
```

`initWith(string $message, int $count, int $interval = 100)` creates the bar (`$interval`: minimum milliseconds between redraws). `tick($increment = 1, $msg = null)` advances it, `finish()` closes it. `display()`, `setTotal()`, `reset()`, `current()`, `total()`, `estimated()` and `percent()` are also available for a command that needs to inspect or restart the bar mid-run.

## Before `initWith()`, or without a terminal

Every method on `WpCliProgressBar` is safe to call before `initWith()`: `tick()`, `display()` and `finish()` are no-ops, `current()` and `total()` return `''`, `percent()` and `estimated()` return `0`. This also means a command that never calls `initWith()` can still call these methods without checking first — useful behind a [`--verbose`](03_Dry_run_focus_limit_and_verbose.md) flag you don't always set.

## See also

- [Dry run, focus, limit and verbose](03_Dry_run_focus_limit_and_verbose.md) — `--limit` to cap what the loop above processes
- [Declaring a command](01_Declaring_a_command.md) — where this fits inside `__invoke()`
- [Reference](90_Reference.md) — the full `ProgressInterface` contract
