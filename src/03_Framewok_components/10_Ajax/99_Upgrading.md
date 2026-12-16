# Upgrading

This page lists what changed since the Doctrine annotation version of `wonderwp/api`, and how to move an API service to the new one. For the closed-by-default security release that came after the attribute migration, see [Security fixes in this release](#security-fixes-in-this-release) below.

## Old → New

| Old | New |
|---|---|
| `@WPApiNamespace(namespace="questions")` docblock on the class | `#[WPApiNamespace(namespace: 'questions')]` |
| `@WPApiEndpoint(url = "/me", args = {"methods": "GET"})` docblock on the method | `#[WPApiEndpoint(url: '/me', args: ['methods' => 'GET'])]` |
| Doctrine object syntax `{"key": "value"}` in `args` | PHP array `['key' => 'value']` |
| `Doctrine\Common\Annotations\AnnotationException` "Missing namespace" | A missing namespace no longer throws: `_doing_it_wrong()` warns and that endpoint is skipped, the rest of the REST API keeps working |
| `registerWPApiEndpoint(WPApiNamespace $apiNamespaceAnnotation, WPApiEndpoint $apiEndpointAnnotation, …)` | `registerWPApiEndpoint(?WPApiNamespace $apiNamespaceAttribute, WPApiEndpoint $apiEndpointAttribute, …)` |
| `registerEndpoints()` called by `AbstractManager::run()` | Called by the package's `init.php`, on `wwp.abstract_manager.run`. Nothing changes in your manager. |

## Breaking changes

**PHP ^8.3 is required.** The package no longer depends on `doctrine/annotations`. If your own code used Doctrine annotations through it, require `doctrine/annotations` in your project.

**Docblock annotations are no longer read, and no longer fall back to admin-ajax.** A method that still carries a `@WPApiEndpoint` docblock is not registered as a REST route, and — unlike earlier versions — it is not exposed as an admin-ajax action either: `_doing_it_wrong()` warns once and the method is skipped entirely. To migrate an API service:

1. replace the class docblock `@WPApiNamespace(...)` with the `#[WPApiNamespace(...)]` attribute;
2. replace each method docblock `@WPApiEndpoint(...)` with a `#[WPApiEndpoint(...)]` attribute, using named arguments;
3. convert the Doctrine `{…}` objects of `args` to PHP arrays. Each parameter of the nested `args` must be a key: `"args": {"locale", "namespace"}` becomes `'args' => ['locale' => [], 'namespace' => []]`;
4. keep callback names as strings (`'permission_callback' => 'canDeleteQuestion'`): they are still [resolved on the service](01_Declaring_REST_endpoints.md);
5. remove the `use Doctrine\…` imports, then open `/wp-json/` to check that your routes are listed.

```php
<?php

namespace MyVendor\Plugin\Questions\Service;

use WonderWp\Component\API\AbstractApiService;
use WonderWp\Component\API\Annotation\WPApiEndpoint;
use WonderWp\Component\API\Annotation\WPApiNamespace;

#[WPApiNamespace(namespace: 'questions')]
class QuestionApiService extends AbstractApiService
{
    #[WPApiEndpoint(url: '/delete-question/(?P<id>\d+)', args: ['methods' => 'DELETE', 'permission_callback' => 'canDeleteQuestion'])]
    public function deleteQuestion(\WP_REST_Request $request): \WP_REST_Response
    {
        wp_delete_post((int) $request->get_param('id'));

        return new \WP_REST_Response(null, 204);
    }

    public function canDeleteQuestion(\WP_REST_Request $request): bool
    {
        return current_user_can('delete_post', (int) $request->get_param('id'));
    }
}
```

**The attributes are typed.** `url` is required and must be a string, `version` a string, `args` an array. A wrong type now fails with a `TypeError` when the attributes are read, that is when your manager runs.

**If you override `registerWPApiEndpoint()`**, update its signature: the namespace attribute is nullable, and the parameters are renamed.

## What no longer works

- `@WPApiEndpoint` and `@WPApiNamespace` docblocks: ignored, and no longer exposed as an admin-ajax action either.
- Catching `Doctrine\Common\Annotations\AnnotationException` around endpoint registration: registration no longer throws at all, on a missing namespace or otherwise — it warns through `_doing_it_wrong()` and skips the offending endpoint.

## Security fixes in this release

This release closes the gap left by the attribute migration above: every method used to be reachable from somewhere — as a REST route, or as an open admin-ajax action, checking nothing — whether or not that was intended. For most integrations nothing changes once migrated, but these are breaking:

- **A method is no longer exposed anywhere by default.** Only `#[WPApiEndpoint]` (REST) and the new `#[WPAjaxEndpoint]` (admin-ajax) expose a method. A method carrying neither is private to the service: not a REST route, not an ajax action, not reachable by anyone, logged-in or not. If a method was relying on the old implicit admin-ajax exposure, add `#[WPAjaxEndpoint]` to it — see [Declaring admin-ajax actions](02_Declaring_admin_ajax_actions.md).
- **`#[WPAjaxEndpoint]` is closed by default.** Logged-in only, and a nonce is required (`check_ajax_referer()` against the action name). Pass `public: true` to also open it to anonymous visitors (`wp_ajax_nopriv_*`), `nonce: false` to skip the nonce check, and `capability: '...'` to additionally require a capability. A call that fails either check now dies with a 403 instead of running.
- **A REST route with no `permission_callback` (or an empty one) is now denied**, not allowed. `register_rest_route()` receives `'permission_callback' => '__return_false'` and `_doing_it_wrong()` warns once; the route is still registered (it shows up at `/wp-json/`), it just answers 401 to everyone. Add an explicit `permission_callback` — `'__return_true'` if the route is genuinely meant to be public.
- **The WordPress "list of endpoints" `args` shape (a list of per-method definitions) is rejected.** Only the flat shape (`['methods' => ..., 'permission_callback' => ..., ...]`) is supported; a list is treated the same as a missing `permission_callback` — denied, with a warning.
- **A missing namespace no longer throws.** It used to break the whole REST API's registration for every service on `rest_api_init`; it now warns through `_doing_it_wrong()` and skips that one endpoint, leaving every other route — including other services' — unaffected.
- **`respond()` now sends the real HTTP status code**, via `status_header($result->getCode())`, instead of always answering with the default 200. A JS client that only checked the response body for an error, ignoring the HTTP status, keeps working; one that assumed the status is always 200 does not.
- **`respond()`'s JSON output is escaped** (`JSON_HEX_TAG|JSON_HEX_AMP|JSON_HEX_APOS|JSON_HEX_QUOT`) and sent with an explicit charset. Only matters if a value in the response body was relying on being echoed unescaped into something other than a JSON consumer.

## See also

- [Declaring REST endpoints](01_Declaring_REST_endpoints.md) — the attributes in detail
- [Declaring admin-ajax actions](02_Declaring_admin_ajax_actions.md) — `#[WPAjaxEndpoint]`, closed by default
- [Reference](90_Reference.md) — public API
