# Automatic discovery

This page explains how your definitions are found and registered without any code on your side, and how to change where they are looked for.

## How it works

Put your [definitions](01_Defining_a_post_type.md) in `includes/PostTypes/`. Nothing else is needed: no service to write, nothing to declare in your manager.

When your plugin manager runs (`wwp.abstract_manager.run`), the framework gives it a default registration service. On `init` (priority 9), this service:

1. scans the discovery folder of your plugin, `includes/PostTypes/` by default;
2. instantiates each definition class it finds;
3. calls `register_post_type()` for each of them.

Each plugin manager gets its own service, which only registers the definitions of its own plugin.

## Discovery rules

Discovery relies on the autoloader of [wonderwp/service](https://github.com/wonderwp/Service) (container key `wwp.service.servicesAutoloader`):

- the folder is scanned recursively, and every `.php` file is included;
- each file must declare one class, inside a namespace. A file without a namespace is ignored;
- each class found is instantiated with `new $className()`, without arguments, so definitions need [a constructor without arguments](01_Defining_a_post_type.md);
- only instances of `WonderWp\Component\CPT\Definition\CustomPostTypeInterface` are registered as post types. Keep other classes out of the folder: they would be instantiated too, which fails for an abstract base class;
- the list of discovered files is cached, and the cache is invalidated when a file is added, removed or modified.

## Changing the discovery folder

The service reads three keys from the plugin manager config:

| Key | Default | Role |
|---|---|---|
| `path.root` | — | Root directory of the plugin, set by your manager. |
| `discoveryPathsRoots` | `['post-types' => '<path.root>/includes/']` | Root directories to scan. |
| `customPostTypeService.discoverFolderSuffix` | `PostTypes` | Folder appended to each root. |

For example, to look for definitions in `src/PostTypes/` instead, in your manager's `register()`:

```php
$this->setConfig('discoveryPathsRoots', ['post-types' => $this->getConfig('path.root') . 'src/']);
```

`discoveryPathsRoots` is shared by the other services that discover classes the same way (taxonomies, hooks, custom fields…). Each one appends its own folder suffix to the roots you set.

## When a post type does not show up

Registration never throws. If WordPress refuses a definition (an invalid key, for instance), the post type is simply missing, and automatic discovery does not log the error. Check that:

- the file is under the discovery folder and declares a namespaced class;
- the class implements `CustomPostTypeInterface` and can be built without arguments;
- the key is at most 20 characters, lowercase alphanumeric, dashes or underscores.

To log registration errors, see [Overriding the registration service](05_Overriding_the_registration_service.md).

## Security considerations

Discovery includes and runs every PHP file under the discovery paths, on every request:

- build the discovery paths from your manager config only, never from request data or database options that users can change;
- keep only your own definition classes in the discovery folder.

## See also

- [Defining a post type](01_Defining_a_post_type.md) — what a definition contains
- [Overriding the registration service](05_Overriding_the_registration_service.md) — when the default behaviour is not enough
- [Plugin manager](../../02_Creating_a_plugin/03_Plugin_architecture/04_Plugin_Manager.md) — how configs plug into a manager
- [Reference](90_Reference.md) — container keys, service slots and hooks
