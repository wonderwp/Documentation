# Debugging with trace()

`trace()` dumps one or more variables to the output, with the calling file and line number above the dump — easier to scan than a bare `print_r()` or `var_dump()` while stepping through a request.

## Usage

```php
<?php

use function WonderWp\Functions\trace;

$myData = ['field1' => 'val1', 'field2' => 'val2'];
trace($myData);
```

It accepts any number of arguments (`trace($a, $b, $c)`) and dumps each in turn. It is meant to be called directly from your own code during development, printing straight to the page — it is not a logger and keeps no record once the response is sent. For production-grade logging, see [`wonderwp/logging`](../08_Logging/index.md).

## What it prints

- The caller's file path and line number, read from `debug_backtrace()`.
- For each argument: `<code>null</code>` if the value is `null`, otherwise `print_r($value, true)` passed through `highlight_string()`.

`highlight_string()` HTML-escapes the text it highlights, so a dumped value containing `<`, `>` or `&` is rendered as text, not as markup — a value such as `['a' => '<script>alert(1)</script>']` prints the tag as visible text, it does not execute. The file path and line number printed above the dump are **not** escaped, but they come from `debug_backtrace()`, not from user input.

Remove calls to `trace()` before deploying to production: it writes directly to the response body wherever it is called, with no guard against environment or user role.

## See also

- [Array and string helpers](01_Array_and_string_helpers.md)
- [Reference](90_Reference.md) — full public API
