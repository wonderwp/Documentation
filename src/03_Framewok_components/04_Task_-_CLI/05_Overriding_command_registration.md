# Overriding command registration

This page shows how to replace the default command service, or register commands by hand. Most plugins never need it: [automatic discovery](02_Automatic_discovery.md) registers your commands on its own.

## When to override

Override the service only to add behaviour around registration, for example:

- logging the commands WP-CLI refused;
- changing how commands are discovered.

To change the discovery folder, you don't need your own service: set the [manager config keys](02_Automatic_discovery.md) instead.

## Extending the default service

Extend `WonderWp\Component\Task\Service\WpCliCommandService` and keep the parent behaviour:

```php
<?php

namespace MyVendor\Plugin\Library\Service;

use WonderWp\Component\Task\Definition\CommandInterface;
use WonderWp\Component\Task\Response\CommandRegistrationResponseInterface;
use WonderWp\Component\Task\Service\WpCliCommandService;

class LibraryCommandService extends WpCliCommandService
{
    public function registerCommand(CommandInterface $command): CommandRegistrationResponseInterface
    {
        $response = parent::registerCommand($command);

        if (!$response->isSuccess()) {
            error_log(sprintf('[Library] Command %s not registered.', $command::getName()));
        }

        return $response;
    }
}
```

Then register it in your manager under the reserved name `ServiceInterface::COMMAND_SERVICE_NAME` (`command`). The framework then calls its `register()` method instead of creating the default service:

```php
// In your plugin manager's register() method:
$this->addService(ServiceInterface::COMMAND_SERVICE_NAME, function () {
    return new LibraryCommandService($this);
});
```

Pass the manager to the constructor: the framework does not inject it into your service, and discovery needs it to read `path.root`.

To change the discovery itself, override `resolveDiscoveryPaths(array $discoveryPaths): array`, from the `WonderWp\Component\Task\Traits\HasCommandAutoloader` trait.

## Registering a command by hand

A service only needs `WonderWp\Component\Task\Service\CommandServiceInterface` (`register()` and `registerCommand()`) to be picked up under `ServiceInterface::COMMAND_SERVICE_NAME` — it does not have to extend `WpCliCommandService` or use discovery at all. Since it does not extend `WpCliCommandService`, it does not inherit its WP-CLI guard either: gate `register()` the same way, as below.

```php
<?php

namespace MyVendor\Plugin\Library\Service;

use WonderWp\Component\Task\Definition\CommandInterface;
use WonderWp\Component\Task\Response\CommandRegistrationResponse;
use WonderWp\Component\Task\Response\CommandRegistrationResponseInterface;
use WonderWp\Component\Task\Service\CommandServiceInterface;
use MyVendor\Plugin\Library\Commands\SyncBooksCommand;

class LibraryCommandService implements CommandServiceInterface
{
    public function register()
    {
        // Never touch \WP_CLI_Command/\WP_CLI outside WP-CLI: the constant, not the class, proves
        // you are actually running under WP-CLI (Composer's classmap makes the class loadable on
        // every request as soon as wp-cli/wp-cli is installed).
        if (!defined('WP_CLI') || !WP_CLI) {
            return;
        }

        add_action('init', fn () => $this->registerCommand(new SyncBooksCommand()));
    }

    public function registerCommand(CommandInterface $command): CommandRegistrationResponseInterface
    {
        $registered = \WP_CLI::add_command($command::getName(), $command);

        return new CommandRegistrationResponse(
            $registered ? 200 : 500,
            $registered ? CommandRegistrationResponseInterface::SUCCESS : CommandRegistrationResponseInterface::ERROR
        );
    }
}
```

Registering this service under `ServiceInterface::COMMAND_SERVICE_NAME` replaces the default one, so automatic discovery no longer runs for this plugin: list every command you still need by hand.

## Registration responses

`registerCommand()` returns a single `WonderWp\Component\Task\Response\CommandRegistrationResponse`. It gives you:

- `isSuccess()`: `true` on success (code 200);
- `getMsgKey()`: `CommandRegistrationResponseInterface::SUCCESS` (`command.registration.success`) or `::ERROR` (`command.registration.error`);
- `getError()`: not populated by the default service — `\WP_CLI::add_command()` never throws, it returns `false`.

## See also

- [Automatic discovery](02_Automatic_discovery.md) — the default behaviour you are overriding
- [Services](../../02_Creating_a_plugin/04_Services/index.md) — how services plug into a plugin manager
- [Upgrading](99_Upgrading.md) — migrating a service that implements the deprecated `TaskServiceInterface`
- [Reference](90_Reference.md) — public API of the service and the response object
