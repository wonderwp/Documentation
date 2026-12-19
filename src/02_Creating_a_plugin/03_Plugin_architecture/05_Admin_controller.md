# Admin Controller

When you use the generator to create your plugin, it will create an admin controller in its folder architecture for you.

It's not used unless you'd like to create an admin space for your plugin in the WordPress admin. Extend `WonderWp\Component\PluginSkeleton\Controller\AbstractPluginBackendController`, which gives you routing between tabs/actions, a ready-made list view, and flash-message rendering.

## Registering the controller within your manager

```php
$this->addController(AbstractManager::ADMIN_CONTROLLER_TYPE, function () {
    return new MyPluginAdminController($this); // $this is the manager, injected so the controller can reach config/services
});
```

## Activating your admin controller

If you head over your hook service, you'll see a line like this :

```
//add_action('admin_menu', [$this, 'customizeMenus']); //If you want to add a link to your plugin in the admin menu, uncomment this then modify the customizeMenus method
```

You can un comment this line, that will then call this method that you should see further down your hook service : 

```php
    /**
     * Add plugin menu entry in admin menu
     */
    public function customizeMenus()
    {
        //Get admin controller
        $adminController = $this->manager->getController(AbstractManager::ADMIN_CONTROLLER_TYPE);
        $callable        = [$adminController, 'route'];

        //Add entry in admin menu
        add_menu_page('MyPluginName', 'MyPluginName', 'edit_posts', WWP_MYPLUGIN_NAME, $callable);
    }
```

You can modify the `add_menu_page` parameters to change the way your plugin menu entry is shown in the main admin menu. The fourth argument above (`'edit_posts'`) is the WordPress **capability** required to even see the menu entry — see [Security considerations](#security-considerations).

You should now see it by now, and should be able to click on it.

## Default action

By default, if you do not modify your admin controller and click your plugin entry in the main admin menu, you should land on the default admin action, that displays a message like this :

```
This is your admin controller defaultAction() method.
You should override it in Your\Plugin\NameSpace\YourPluginAdminController to display your own admin content.
```

That's something you can do : override the `defaultAction()` method in your own plugin controller to change what you want to show on your page.

## How a request reaches an action

`add_menu_page()` calls `$adminController->route()`. `route()` resolves an action name via `getRoute()` and calls `{$actionName}Action()` on the controller (`execRoute()`), rendering a clean 404 (`wp_die()`) if that resolution fails. `getRoute()` picks the action name in this order:

1. the `action` **query string** parameter, unless it is empty or `-1` (WordPress's own "no bulk action selected" placeholder);
2. otherwise, the `action` entry of the current tab (`tab` query parameter, defaulting to `1`) as declared by `getTabs()`;
3. otherwise, `getDefaultRoute()`, which returns `'default'` (so `defaultAction()` runs).

Only a **public, non-static** method named `{$action}Action`, matched with its exact letter case, is ever called — a `protected`/`private` method, or `?action=DELETE` for a method declared `deleteAction()`, resolves to nothing and gives a 404. Before the method runs, `execRoute()` also checks a **nonce** (unless the action is a plain GET display one) and an optional **per-action capability**. See [Security considerations](#security-considerations) for what that means for your own actions and forms.

## Tabs

You can override the `getTabs()` method to specify tabs for your plugin.

This method needs to return an array like so : 

```php
    /** @inheritdoc */
    public function getTabs()
    {
        $tabs = [
            1 => ['action' => 'listRecipes', 'libelle' => 'Recipes'],
            2 => ['action' => 'listIngredients', 'libelle' => 'Ingredients'],
        ];

        return $tabs;
    }
```

This will create two tabs:

- The first one will show a "Recipes" label, and a link to your plugin page, with a $_GET parameter action set to "listRecipes".
- The second one will show a "Ingredients" label, and a link to your plugin page, with a $_GET parameter action set to "listIngredients".

## Actions

To handle the two actions defined in your tabs, you need to create actions in your admin controller : the `listRecipesAction` method and the `listIngredients` one.

```php
public function listRecipesAction(){
    //handle your admin recipes there
}

public function listIngredients(){
    //handle your admin ingredients there
}
```

## Listing items

`listAction(?AbstractListTable $listTableInstance = null)` is provided for you: when called without an argument, it fetches the `ServiceInterface::LIST_TABLE_SERVICE_NAME` (`listTable`) service from the manager, assigns it your plugin's `textDomain` config if the list table doesn't already have one, and renders the `wwp.views.listAdmin` view with the tabs, the list table and any flash notifications turned up by `flashesToNotifications()`. Register a `WonderWp\Component\PluginSkeleton\ListTable\AbstractListTable` subclass under the `listTable` service slot to use it as-is.

## Links, forms and nonces

Every action but a plain display one needs a nonce. Use these instead of building the URL or the hidden field yourself:

```php
// A link to another action (nonce included, already HTML-escaped — print as-is in an href):
$url = $this->getActionUrl('purge', ['id' => $itemId]);

// Inside a <form method="post"> that posts to this controller:
echo $this->getActionNonceField('save');
```

The bulk "delete" action is the one exception: `WP_List_Table` already prints the `bulk-<plural>` nonce for you, and the framework accepts it as-is — you don't need `getActionUrl()`/`getActionNonceField()` for it.

`default`, `list`, your `getDefaultRoute()` and every tab's own `action` (as declared by `getTabs()`) are read-only by convention and need no nonce **as a GET request** — a `POST` to any of them still does.

## See also

- [The Plugin Manager](./04_Plugin_Manager.md) — registering controllers and services
- [Public Controller](./05_Public_controller.md) — the front-end equivalent
- [Reference](90_Reference.md) — public API (`AbstractPluginBackendController`, `AbstractListTable`, exceptions)

## Security considerations

**What the framework checks.** The admin page's own capability (`add_menu_page()`'s fourth argument, `'edit_posts'` in the example above) is checked by WordPress before the page — and therefore `route()` — is even reached. On top of that, `execRoute()` itself now checks, in order: 1) that the resolved method is `public` and non-static, matched by exact case; 2) a **nonce**, for any action that is not a plain GET display one (see [Links, forms and nonces](#links-forms-and-nonces)); 3) an optional **per-action capability**. An action that fails any of these gives a 403 or a 404 instead of running.

`getMinCapability()` is **deprecated and still never called by the framework** — it predates this contract and only ever was a convention, not an enforced gate. Override `getActionCapability(string $action): ?string` instead: return a capability string for an action that needs more than the menu's own, `null` (the default) for everything else.

**What you must still check yourself:**

- **A `public` action is reachable by anyone who can open the page.** The nonce and the optional per-action capability only run if you ask for them (a nonce is skipped for your declared read-only actions; `getActionCapability()` returns `null` unless you override it). A sensitive action (delete, purge, change settings) should both carry a nonce in its link/form and override `getActionCapability()` to require more than the menu capability if warranted.
- **Escaping in list tables.** `AbstractListTable::column_default()` now escapes with `esc_html()` by default. A column that intentionally outputs HTML (a link, an icon, stored markup) must define its own `column_<name>($item)` method and escape there itself — the default renderer no longer lets raw markup through.
- **Views.** `defaultAction()`'s own content and anything you pass to `wwp.views.baseAdmin`/`wwp.views.listAdmin` is rendered as-is: escape any value that includes request-derived or user-submitted data before echoing it from your own admin views.
