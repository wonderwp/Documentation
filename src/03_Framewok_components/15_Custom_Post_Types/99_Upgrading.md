# Upgrading

This page lists what changed since the legacy `CustomPostType` API, and how to move a plugin to the new one.

## Old → New

| Old | New |
|---|---|
| `WonderWp\Component\CPT\CustomPostType` | `WonderWp\Component\CPT\Definition\AbstractCustomPostType` + `Traits\HasCustomTypeDefinitions` |
| `CustomPostType::getName()` / `setName()` | `getKey()` / `setKey()` |
| `CustomPostType::getOpts()` / `setOpts()` | `getArgs()` / `setArgs()` |
| `CustomPostType::getDefaultName()` / `getDefaultOpts()` | `provideKey()` / `provideArgs()` (legacy class: `getDefaultKey()` / `getDefaultArgs()`) |
| Constructor `__construct($name, $opts, $taxonomyName, $taxonomyOpts)` | `__construct(string $key, array $args)`, or no arguments with `HasCustomTypeDefinitions` |
| `CustomPostType::register()` | Nothing to call: put the definition in `includes/PostTypes/`, [automatic discovery](02_Automatic_discovery.md) registers it |
| Taxonomy declared on the CPT (`getTaxonomyName()`, `getTaxonomyOpts()`…) | [wonderwp/taxonomy](https://github.com/wonderwp/Taxonomy) |
| `setMetaDefinitions()`, meta box and REST meta helpers | [wonderwp/custom-fields](https://github.com/wonderwp/CustomFields), or `register_post_meta()` to declare the metas — REST exposure is your own `show_in_rest`/`auth_callback` choice either way (see [Custom fields](01_Defining_a_post_type.md#security-considerations)) |
| `WonderWp\Component\CPT\CustomPostTypeService` | Nothing: remove it from your manager. Only if you [override the service](05_Overriding_the_registration_service.md): `WonderWp\Component\CPT\Service\CustomPostTypeService` |
| `WonderWp\Component\CPT\AbstractCustomPostTypeService` | Nothing, or `WonderWp\Component\CPT\Service\AbstractCustomPostTypeService` if you [override the service](05_Overriding_the_registration_service.md) |
| `WonderWp\Component\CPT\CustomPostTypePublicController` | Your own front controller, using a [CPT repository](04_Querying_with_the_repository.md) |

## Breaking changes

**PHP ^8.3 is required.** The package now depends on `wonderwp/service`, `wonderwp/response`, `wonderwp/plugin-skeleton`, `wonderwp/repository`, `wonderwp/http-foundation`, `wonderwp/dependency-injection`, `wonderwp/form` and `wonderwp/functions`.

**A definition no longer registers itself.** `CustomPostType::register()` now throws a `\LogicException` naming the problem and pointing to this page, instead of silently doing nothing: a site that upgrades without migrating gets an explicit error rather than losing the post type (and its taxonomy) with no trace. To migrate a legacy CPT class:

1. extend `WonderWp\Component\CPT\Definition\AbstractCustomPostType`, implement `HasCustomTypeDefinitionsInterface` and use the `HasCustomTypeDefinitions` trait, as shown in [Defining a post type](01_Defining_a_post_type.md);
2. move the key from the constructor to `provideKey()` and the args to `provideArgs()`;
3. copy the defaults you relied on. The legacy class added `public => true`, `hierarchical => false`, `show_in_admin_bar => false`, `exclude_from_search => true` and `supports => ['title', 'editor', 'thumbnail', 'excerpt']`; the new base class adds nothing;
4. move the class to `includes/PostTypes/` and give it a namespace, so that [automatic discovery](02_Automatic_discovery.md) finds it;
5. rename the methods you call on it (see the table above).

**The legacy `CustomPostTypeService` now throws too.** Its `register()` delegates to `CustomPostType::register()`, so it throws the same `\LogicException`. If your manager registers it under `ServiceInterface::CUSTOM_POST_TYPE_SERVICE_NAME`, it also still replaces the default service, which disables discovery — remove it from your manager: the default service takes over and discovers your definitions. Only if you added behaviour to it, move that behaviour to a service extending `Service\CustomPostTypeService` (see [Overriding the registration service](05_Overriding_the_registration_service.md)). Its `getCustomPostType()` now takes a `string $key`, which it ignores.

**Taxonomies are no longer declared on the post type.** The taxonomy name and args of a legacy `CustomPostType` are kept, but nothing registers them. Declare them with [wonderwp/taxonomy](https://github.com/wonderwp/Taxonomy).

**Meta box, sitemap and REST meta helpers are deprecated or removed.** `setMetaDefinitions()` has no effect any more, and the sitemap helper with its `<cpt>.sitemap.*` filters is gone: if you used them, copy their former code from the package history into your project. `makeMetasAvailableInRestApi()` is removed outright — it always failed with an `ArgumentCountError` before this release, so nothing could have relied on it working. Declare your metas with [wonderwp/custom-fields](https://github.com/wonderwp/CustomFields) or `register_post_meta()`; neither one exposes a meta in REST by itself — that is decided by the `show_in_rest` and `auth_callback` you give it (see [Defining a post type](01_Defining_a_post_type.md#security-considerations)), not by which package declared the meta.

## What no longer works

- `WonderWp\Component\CPT\CustomPostType::register()`: throws a `\LogicException`.
- `WonderWp\Component\CPT\CustomPostTypeService::register()`: delegates to the above, so it throws too.
- `WonderWp\Component\CPT\CustomPostTypeService::makeMetasAvailableInRestApi()`: removed. The parent's deprecated stub applies instead (a deprecation notice, returns `null`) — it never worked (`ArgumentCountError`), so this is not a loss of behaviour.
- `WonderWp\Component\CPT\AbstractCustomPostTypeService`: `addToSitemap()`, `fixCptDashboardUrl()`, `createMetasForm()`, `displayCptsMetaBox()`, `computeCptsMetaBox()`, `createFieldFromMetaDefinition()` and `saveMetasForm()` only trigger a deprecation notice and do nothing. Remove every call to them.

## The legacy public controller

`WonderWp\Component\CPT\CustomPostTypePublicController` is deprecated, kept only for the plugins that already extend it (wwp-download, wwp-actu, wwp-event), and will be removed in a future major version. Its actions:

- `listAction()` (also `defaultAction()`): fetches one page of posts (`per_page` manager config, default 10) from the manager's `repository` service, with criteria from the manager's `filter` service (`filters` is still read as a fallback) and the `pageno` request parameter, then renders the `list` view with `$posts` and `$attributes`;
- `detailAction()`: renders the `detail` view with `$post`, the post given by the `post` attribute (if the current visitor may read it) or the current global post.

Both accept a `vue` attribute, restricted to a `[A-Za-z0-9_-]+(/[A-Za-z0-9_-]+)*` view name. Replace this controller with your own, built on a [CPT repository](04_Querying_with_the_repository.md), for anything beyond these two actions.

## Security considerations

The controller itself now enforces the contract below; this is what changed and what still depends on your own `filter` service and views:

- **`vue` is restricted to a view-name pattern**, not used to build a path directly. `renderView()` (from `wonderwp/plugin-skeleton`) still resolves it against your plugin's views directory — don't add `..` segments to your own view names.
- **`post` is checked before rendering.** `detailAction()` only renders a post that `is_post_publicly_viewable()` accepts, or that the current visitor holds `read_post` on; a password-protected post also needs the password. An unreadable or non-existent `post` renders nothing.
- **Pagination is bounded.** `pageno` is clamped to a page count that can't overflow the `offset` computation; the page size is always `per_page`, never taken from the request.
- **List criteria from your `filter` service are floored.** The controller strips `posts_per_page`, `numberposts`, `nopaging`, `offset`, `paged`, `perm` and `include` from what `prepareCriterias()` returns, so a filter service can't override the controller's own pagination. `post_type` is kept only for types `is_post_type_viewable()` accepts; `post_status` is kept only among the statuses `get_post_stati()` returns (all registered ones), and only the public ones unless your service explicitly asked for a non-public one that is still a registered status — otherwise it falls back to `publish`. This narrows what a careless `filter` service can expose; it is not a reason to let one relay `post_status`, `post_type` or a page size straight from the request (see [Querying with the repository](04_Querying_with_the_repository.md)).
- **Attributes stay otherwise untrusted.** When the controller is reached from a shortcode, `$attributes` holds the raw shortcode attributes. Anyone who can edit a post, Contributors included, controls them, and WordPress does not filter them.
- **Escape every output in the views.** Escape `$attributes`, `$posts` and `$post` with `esc_html()`, `esc_attr()`, `esc_url()` or `wp_kses_post()`. Never use them to build a file path or a query.

## See also

- [Automatic discovery](02_Automatic_discovery.md) — the new registration flow
- [Reference](90_Reference.md) — the deprecated symbols
- [Public controller](../../02_Creating_a_plugin/03_Plugin_architecture/05_Public_controller.md) — writing your own front controller
