# Array and string helpers

Four small, pure helpers for working with nested arrays, used throughout the framework (for example by `wonderwp/filter` to diff and clean filter criteria).

## `array_merge_recursive_distinct()`

Merges two arrays like `array_merge()`, but when a key holds an array on both sides, it merges those nested arrays too, instead of concatenating them like `array_merge_recursive()` does:

```php
<?php

use function WonderWp\Functions\array_merge_recursive_distinct;

$defaults  = ['theme' => ['colors' => ['primary' => 'blue']]];
$overrides = ['theme' => ['colors' => ['secondary' => 'red']]];

$config = array_merge_recursive_distinct($defaults, $overrides);
// ['theme' => ['colors' => ['primary' => 'blue', 'secondary' => 'red']]]
```

Neither array is modified: the function returns a new merged array, built from a copy of `$array1`. You can pass a variable or a literal array for either argument.

## `array_diff_recursive()`

`array_diff()`, but recursive: for a key present on both sides whose value is an array, it diffs the nested arrays instead of comparing them as a whole.

```php
<?php

use function WonderWp\Functions\array_diff_recursive;

array_diff_recursive(
    ['a' => 1, 'b' => ['c' => 2, 'd' => 3]],
    ['a' => 1, 'b' => ['c' => 2]]
);
// ['b' => ['d' => 3]]
```

Only keys present in `$aArray1` can appear in the result; a key missing from `$aArray1` but present in `$aArray2` is ignored, and values are compared with `!=` (loose).

## `array_filter_recursive()`

`array_filter()`, but recursive: it first filters nested arrays, then filters the top level — so an empty nested array (after its own falsy values were removed) is dropped too.

```php
<?php

use function WonderWp\Functions\array_filter_recursive;

array_filter_recursive(['a' => 0, 'b' => ['c' => '', 'd' => 'x']]);
// ['b' => ['d' => 'x']]
```

## `implode_recursive()`

`implode()`, but recursive: nested arrays are flattened and joined with the same glue.

```php
<?php

use function WonderWp\Functions\implode_recursive;

implode_recursive(', ', ['a', ['b', 'c'], 'd']);
// 'a, b, c, d'
```

## See also

- [Building HTML attributes](02_Building_html_attributes.md) — turning an array into an HTML attribute string
- [Reference](90_Reference.md) — full public API
