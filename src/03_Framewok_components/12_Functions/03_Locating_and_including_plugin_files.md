# Locating and including plugin files

`get_plugin_file()` resolves a file's path, letting the active theme override a plugin's own copy of it. `include_plugin_file()` locates the file the same way, then `include`s it. Used today by `wonderwp/plugin-skeleton`'s `AbstractPluginFrontendController::locateView()` to find a controller's view file.

## Usage

```php
<?php

use function WonderWp\Functions\get_plugin_file;
use function WonderWp\Functions\include_plugin_file;

$pluginRoot = '/var/www/html/wp-content/plugins/my-plugin';

// /wp-content/themes/<active-theme>/plugins/my-plugin/views/list.php if it exists,
// otherwise /var/www/html/wp-content/plugins/my-plugin/views/list.php
$viewFile = get_plugin_file($pluginRoot, '/views/list.php');

include_plugin_file($pluginRoot, '/views/list.php'); // locates, then includes
```

`get_plugin_file()` takes the last segment of `$pluginRoot` as the plugin's folder name, and looks for `get_stylesheet_directory() . '/plugins/' . $pluginFolderName . $filePath` first. If that file doesn't exist, it falls back to `$pluginRoot . $filePath`.

`include_plugin_file()` returns `bool`: `false` when `$filePath` is refused or the resolved file doesn't exist, `true` once it has been `include()`d. `get_plugin_file()` returns `''` (instead of a path) when `$filePath` is refused.

## Security considerations

**What these functions check.** `$filePath` is refused — `get_plugin_file()` returns `''`, `include_plugin_file()` returns `false` without including anything — when it contains a null byte, or a `..` path segment (a standalone `..` surrounded by `/`, `\`, the start or the end of the string; `..` that is part of a longer segment, such as `..config.php`, is not a traversal attempt and is left alone). This keeps the resolved path under `$pluginRoot`, or under the theme's plugin override folder. Beyond that, only `file_exists()` decides whether to use the theme override or the plugin's own file.

**What they do not check:**

- Neither function restricts `$filePath` to a particular extension, or confirms with `realpath()` that the result stays under the expected root — the check is lexical (no `..` segment), not a resolved-path comparison. A symlink that points outside the plugin directory is **not** caught by this check: it only ever stops a `..` written in `$filePath` itself.
- `include_plugin_file()` still `include()`s whatever `get_plugin_file()` resolves to: a `.php` file inside the plugin or theme tree that an attacker can otherwise get to run (a poisoned upload, a writable log) is executed the same as before. This defense is about `$filePath` traversing out of the plugin, not about files that are already inside it.

**Defense in depth, not a replacement for validating your input.** `wonderwp/customposttype`'s `CustomPostTypePublicController` takes a shortcode's `vue` attribute — reachable by any user able to edit a post — and validates it against an allow-list pattern (`resolveViewName()`) before ever calling `renderView()` / `locateView()` / `get_plugin_file()`. That allow-list remains the real protection for that caller; the `..` check here only stops the *next* caller that forgets to validate its own input the way `customposttype` now does. The [Public Controller](../../02_Creating_a_plugin/03_Plugin_architecture/05_Public_controller.md) guide shows the pattern to follow.

**Your contract:** never pass a value derived from a request, a shortcode attribute, post content or any other untrusted source as `$filePath` without first validating it against an explicit allow-list of known file names. The `..` refusal here is a safety net, not a reason to skip that allow-list.

## See also

- [Building HTML attributes](02_Building_html_attributes.md)
- [Reference](90_Reference.md) — full public API
