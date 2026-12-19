# Returning a Result

This page shows how to return a code and some data from a service with `WonderWp\Component\HttpFoundation\Result`, and how it turns into JSON.

## Creating a result

```php
<?php

use WonderWp\Component\HttpFoundation\Result;

$result = new Result(200, ['msg' => 'Book saved', 'id' => 42]);

$result->getCode();          // 200
$result->getData('id');      // 42
$result->getData('missing'); // null
$result->getData();          // ['msg' => 'Book saved', 'id' => 42]

$result->addData(['id' => 7, 'url' => '/books/42/']);
$result->getData();          // ['msg' => 'Book saved', 'id' => 42, 'url' => '/books/42/']

echo $result;                // {"code":200,"data":{"msg":"Book saved","id":42,"url":"\/books\/42\/"}}
```

- **Code**: an integer, by convention an HTTP status (`200`, `403`, `500`…). It is only a value: nothing sends it as the HTTP status of the response.
- **Data**: an array. `setData()` replaces it; `addData()` only adds the keys that are **not already there** (`id` stays `42` above).
- `getData($key)` returns the whole array only when `$key` is `''` or omitted. `getData('0')` and `getData(0)` return the value stored under key `0`.

Many framework services return one: [wonderwp/api](../10_Ajax/02_Declaring_admin_ajax_actions.md) sends it to the browser with `respond()`, the media upload of `wonderwp/media` returns one, and the mailer of `wonderwp/mailing` returns a subclass, `EmailResult`.

## JSON and array output

| Call | Returns |
|---|---|
| `(string) $result`, `echo $result` | `json_encode()` of the result, HTML-safe (see below) |
| `$result->jsonSerialize()` | The array that is encoded |
| `$result->toArray()` | The JSON decoded back into an array, `[]` on failure |

`jsonSerialize()` returns **every property the `Result` class can see**: `code`, `data`, and the public and protected properties added by a subclass. Private properties of a subclass are left out.

When the data cannot be fully encoded, for example a string that is not valid UTF-8, the invalid bytes are replaced with `U+FFFD` instead of the whole output failing: `(string) $result` still returns usable JSON, and `toArray()` an array.

## Extending Result

Add your own fields in a subclass. Keep the properties you do not want in the JSON `private`:

```php
<?php

namespace MyVendor\Plugin\Library\Result;

use WonderWp\Component\HttpFoundation\Result;

class BookImportResult extends Result
{
    /** In the JSON: protected properties are serialized */
    protected int $imported = 0;

    /** Not in the JSON */
    private ?\Throwable $error = null;

    public function __construct(int $code, int $imported, ?\Throwable $error = null)
    {
        parent::__construct($code, ['imported' => $imported]);
        $this->imported = $imported;
        $this->error    = $error;
    }

    public function getError(): ?\Throwable
    {
        return $this->error;
    }
}
```

`(string) new BookImportResult(200, 3)` gives `{"code":200,"data":{"imported":3},"imported":3}`.

## Security considerations

- **Everything visible is serialized.** A protected property of a subclass (an exception, a client object, a configuration) ends up in the JSON sent to the browser. Make it `private`, or override `jsonSerialize()`.
- **The JSON is HTML-safe by default.** `<`, `>`, `&` and quotes are escaped (`JSON_HEX_TAG | JSON_HEX_AMP | JSON_HEX_APOS | JSON_HEX_QUOT`), so printing it as-is inside an HTML page or a `<script>` tag does not execute visitor-supplied markup. Still send it with a `Content-Type: application/json` header when you can.
- **The code is not a status.** A `Result` with code `403` is still sent with HTTP 200 unless your code calls `status_header()`. Clients must read the `code` field.

## See also

- [Declaring admin-ajax actions](../10_Ajax/02_Declaring_admin_ajax_actions.md) — answering an action with `respond()`
- [Reading request data](01_Reading_request_data.md)
