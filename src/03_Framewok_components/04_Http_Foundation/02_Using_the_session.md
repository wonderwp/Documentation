# Using the session

This page shows how to keep a value, or a one-time message, between two requests of the same visitor with the session attached to the shared request.

## Prerequisites

- PHP's `session` extension, enabled on almost every host.
- Your code runs **before any output** the first time it reads or writes the session (see "When the session starts").

## Reading and writing values

`$request->getSession()` returns a `Symfony\Component\HttpFoundation\Session\Session`, stored in PHP's native sessions. It is created lazily, the first time `getSession()` is called: building the shared request does not create it, so pages that never touch the session are unaffected.

```php
<?php

use WonderWp\Component\HttpFoundation\Request;

$session = Request::getInstance()->getSession();

$session->set('library.last_search', 'dune');
$last = $session->get('library.last_search', '');   // '' when not set
$session->remove('library.last_search');
```

Prefix your keys with your plugin name: every plugin shares the same session.

## Flash messages

A flash message is read once, then deleted. Add it before a redirect, read it on the next page:

```php
<?php

use WonderWp\Component\HttpFoundation\Request;

$flashes = Request::getInstance()->getSession()->getFlashBag();

$flashes->add('success', esc_html__('The book was saved.', 'library'));

// on the next page: ['success' => ['The book was saved.']], then emptied
$messages = $flashes->all();
```

On the list page rendered by the back-end controller of a WonderWp plugin (`listAction()`), there is nothing to read: the flash messages are shown as WordPress admin notices, with their type (`success`, `error`, `warning`, `info`) as the notice class.

## When the session starts

The session object is only **created** the first time you call `getSession()` (or anything that calls it, like `getFlashBag()`), and the PHP session is only **started** the first time you read or write a value (`get()`, `set()`, `getFlashBag()`…). Starting it:

- sends the session cookie (`PHPSESSID` by default) with `Set-Cookie`. If some HTML was already sent, it fails with a `RuntimeException` ("Failed to start the session because headers have already been sent"). Use the session in a controller action or an early hook (`template_redirect`, `admin_init`), not in a view;
- locks the session file until the end of the request, on the default file storage: two requests of the same visitor wait for each other.

Visitors who never reach code that uses the session get no cookie, and building the shared request never touches PHP's session settings for them.

Lifetime comes from `php.ini`. `session.cache_limiter` and `session.cache_expire` are read from `php.ini` at the moment the session is created, so a plugin that sets them earlier is respected. Cookie flags are set explicitly when the session is created: `cookie_httponly = true`, `cookie_samesite = 'Lax'`, `cookie_secure = is_ssl()`.

## Effect on PHP's session settings

Building the shared request no longer touches PHP's session settings: only the first `getSession()` call does, and only for the rest of that request.

| Setting | Value set | Effect |
|---|---|---|
| `session.cache_limiter` | kept from `php.ini` (`ini_get('session.cache_limiter')`) | `session_start()` still sends `Cache-Control: no-store, no-cache` when `php.ini` has `nocache` |
| `session.cache_expire` | kept from `php.ini` | — |
| `session.cookie_httponly` | `1` | the cookie is not readable from JavaScript |
| `session.cookie_samesite` | `Lax` | the cookie is not sent on cross-site requests |
| `session.cookie_secure` | `1` over HTTPS (`is_ssl()`), `0` otherwise | — |
| `session.use_strict_mode` | `1` (Symfony's own default) | session ids not created by the server are refused |

This only happens on pages that call `getSession()` — today, the admin screens that show flash messages. A third-party plugin's own `session_start()`, elsewhere on the same page, is no longer overridden.

## Security considerations

- **Escape flash messages.** Admin notices print the message as HTML, without escaping: escape any part that comes from a visitor (`esc_html()`) when you add it.
- **No secrets, no identity.** The session is not tied to the WordPress login: to know who the visitor is, use `wp_get_current_user()`. Do not store passwords or tokens in it.

## See also

- [Reading request data](01_Reading_request_data.md) — the shared request that holds the session
- [Symfony: session management](https://symfony.com/doc/7.4/session.html)
