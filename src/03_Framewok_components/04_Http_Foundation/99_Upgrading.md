# Upgrading

This page lists what changes when you move from `wonderwp/http-foundation` 1.x (Symfony HttpFoundation 5) to the current version (Symfony HttpFoundation 7.4).

## Old → new

| Before (1.x) | Now | What to do |
|---|---|---|
| PHP >= 7.1 | PHP ^8.3 | Upgrade PHP. |
| `symfony/http-foundation` ^5.3 | ^7.4 | Read the Symfony upgrade notes if you extend `Request` or use rare methods (see below). |
| `Request::getInstance()` built a **new** request, and a new session object, on every call | It returns **the same** request for the whole HTTP request | Usually nothing. See "Breaking changes". |
| `Request::createInstance()` and `Request::buildInstance()`: an empty request (`new Request()`) | `createInstance()` is removed. `buildInstance()` now builds a request from the PHP globals, with a session | For an empty or fake request, use Symfony's `Request::create('/url', 'GET', [...])`. |
| `Request::setInstance()` had no effect: `getInstance()` ignored it | `getInstance()` returns the instance you set | Nothing; useful in tests. |
| `$request->get('key')` | Deprecated since Symfony 7.4, removed in 8 | `$request->query->get('key')` (URL) or `$request->request->get('key')` (POST). |
| `$request->query->get('tags')` returning an array | Throws `BadRequestException` | `$request->query->all('tags')`. |
| `Result` | Unchanged | Nothing. |

## Breaking changes

**One shared request.** In 1.x, each `Request::getInstance()` read the PHP globals again. Now the request is built once, usually when the first plugin manager runs, and later reads return that object.

- If your code changes `$_GET` or `$_POST` and then calls `getInstance()` to see the change, set the value on the bag instead: `Request::getInstance()->query->set('key', $value)`.
- If your code changes the request it gets (`->query->set()`, `->attributes->set()`), every other reader now sees the change. Use `$request->duplicate()` for a private copy.
- The session object is now the same everywhere, so flash messages added in one place are read in another, as expected.

**Arrays and malformed values throw.** Since Symfony 6, `get()` and the scalar getters of `query`, `request` and `cookies` throw a `BadRequestException` when the value is an array, and `getInt()` throws on a non-numeric value. A visitor can send such values on purpose: read arrays with `all('key')`, and catch the exception around the getters that read visitor input. See [Reading request data](01_Reading_request_data.md).

**Symfony 6 and 7.** Symfony added return types to its methods and removed APIs deprecated in 5.x. If you extend `WonderWp\Component\HttpFoundation\Request` or call less common methods, read [UPGRADE-6.0](https://github.com/symfony/symfony/blob/6.0/UPGRADE-6.0.md#httpfoundation) and [UPGRADE-7.0](https://github.com/symfony/symfony/blob/7.0/UPGRADE-7.0.md#httpfoundation).

## What no longer works

- `Request::createInstance()`: the method no longer exists (fatal error "Call to undefined method").
- `$request->query->get('tags')` on an array value: `BadRequestException` instead of a deprecation notice.

## See also

- [Reading request data](01_Reading_request_data.md)
- [Using the session](02_Using_the_session.md)
