# Listing items

This page shows how the list view displays a WordPress list table in your plugin's admin page.

## The default path: `listAction()`

Your admin controller extends `WonderWp\Component\PluginSkeleton\Controller\AbstractPluginBackendController`, whose `listAction()` already renders the list view. It:

1. reads the list table from the `listTable` slot of your manager (`ServiceInterface::LIST_TABLE_SERVICE_NAME`);
2. turns the session flash messages into notice markup;
3. renders `wwp.views.listAdmin` with `title`, `tabs`, `listTableInstance` and `notifications`.

So a tab whose `action` is `list` shows your list table, with nothing else to write in the controller:

```php
public function getTabs()
{
    return [
        1 => ['action' => 'list', 'libelle' => esc_html__('Books', 'library')],
    ];
}
```

The list table itself (a subclass of `WonderWp\Component\PluginSkeleton\ListTable\AbstractListTable`, which extends `WP_List_Table`) and its registration in the manager belong to `wonderwp/plugin-skeleton`.

## Calling the list view yourself

For a second list on another tab, give `listAction()` another table, or render the view yourself:

```php
public function listLoansAction()
{
    \WonderWp\Component\DependencyInjection\Container::getInstance()['wwp.views.listAdmin']
        ->registerFrags($this->manager->getConfig('prefix'))
        ->render([
            'title'             => get_admin_page_title(),
            'tabs'              => $this->getTabs(),
            'listTableInstance' => new \MyVendor\Plugin\Library\ListTable\LoanListTable(),
            'notifications'     => $this->flashesToNotifications(),
        ]);
}
```

## What the list fragment does

| Variable | Expected value |
|---|---|
| `$listTableInstance` | Required. A `WP_List_Table`: the fragment calls `prepare_items()` then `display()`. |
| `$notifications` | Optional. Array of HTML strings, printed above the table, one per line. |

The fragment:

- wraps the table in `<div class="list-table-wrap" data-screen="<screen id>">` and a `<form method="get">`, with a hidden `page` field, so that the search box, the pagination and the bulk actions of `WP_List_Table` reload the same admin page;
- calls `get_current_screen()`: it only works in the admin, after the screen is set up.

A page number above the last page is clamped by `WP_List_Table::get_pagenum()` itself, once `prepare_items()` has set the pagination args: `display()` then shows the last page instead of an empty one.

## Security considerations

- **Notifications are printed raw.** `listAction()` builds them with `AdminNotification`, which inserts the flash message into its markup without escaping. Escape a message when you add the flash: `$session->getFlashBag()->add('success', esc_html($message))`.
- **The cells are your list table's job.** The fragment prints whatever `display()` outputs. Escape in your `column_<name>()` methods (`esc_html()`, `esc_url()`, `esc_attr()`). `AbstractListTable::column_default()` prints the raw value: override it, or override the columns that hold user data.
- **Bulk actions.** `WP_List_Table` prints a `bulk-<plural>` nonce in the form. The code that processes a bulk action must verify it with `check_admin_referer('bulk-' . $plural)` and check the user's capability.
- The `page` hidden field is escaped by the fragment (`esc_attr()`).

## See also

- [Rendering an admin page](01_Rendering_an_admin_page.md) — views, fragments, tabs
- [Admin controller](../../02_Creating_a_plugin/03_Plugin_architecture/05_Admin_controller.md) — actions and tabs of the controller
- [WP_List_Table](https://developer.wordpress.org/reference/classes/wp_list_table/) — the WordPress class behind the list
