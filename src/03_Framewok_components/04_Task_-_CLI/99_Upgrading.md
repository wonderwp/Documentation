# Upgrading

Before this branch, `wonderwp/task` shipped a single marker interface, `TaskServiceInterface`: there was no definition class, no discovery and no default service, you wrote the whole registration yourself. This page lists what changed, and how to move a plugin to the new, automatic default.

## Old → New

| Old | New |
|---|---|
| A service implementing `TaskServiceInterface`, with `register()` calling `\WP_CLI::add_command()` for every command | Nothing to register: a command class per command, in `includes/Commands/`. [Automatic discovery](02_Automatic_discovery.md) registers each one. |
| `TaskServiceInterface` | `WonderWp\Component\Task\Service\CommandServiceInterface` — only if you still need [your own command service](05_Overriding_command_registration.md). |
| Reading `\WP_CLI::add_command()`'s boolean result yourself | `WonderWp\Component\Task\Response\CommandRegistrationResponse` (`isSuccess()`, `getMsgKey()`) |

## Breaking changes

**PHP ^8.3 is required** (previously `>=7.1`). `composer.json` now declares its real runtime dependencies: `wonderwp/service`, `wonderwp/plugin-skeleton`, `wonderwp/dependency-injection` and `wonderwp/response`.

**/!\ Breaking: commands are no longer discovered or registered outside WP-CLI.** The default command service used to hook `init` unconditionally: every web, REST, ajax and cron request scanned `includes/Commands/`, included every file there and built every class found, whether or not it was actually a command. It now does nothing at all unless the `WP_CLI` constant is defined and true. If you (or a library) relied on a class in that folder being built, or its `register()` called, on a regular request — not a documented or supported use — move that code out of the discovery folder.

**/!\ Breaking: `wp-cli/wp-cli` moved to `require-dev` + `suggest`.** It is no longer required to run your plugin outside WP-CLI (a direct consequence of the change above). If you installed it in production only because `wonderwp/task` seemed to need it, you can remove it; WP-CLI itself still provides it when you run `wp`.

**/!\ Breaking: only valid command classes are built by discovery.** `WpCliCommandService` used to instantiate and call `register()` on every autoloadable class in the discovery folder, command or not. It now only builds classes that implement `WpCliCommandInterface`, are concrete, and have no required constructor argument. An abstract base class or a helper dropped in `includes/Commands/` is no longer built or registered — this was never a supported use, but code relying on it as a side effect will stop running.

**Nothing existing is removed.** `TaskServiceInterface` still works exactly as before: a service implementing it is still picked up under `ServiceInterface::COMMAND_SERVICE_NAME` and has `register()` called. It is only marked `@deprecated use CommandServiceInterface instead` — there is no replacement to switch to for its registration role, since that role (discovering and registering your commands) is now handled automatically. Migrating means removing the service, not swapping an interface.

## Migrating a plugin

1. For each command class registered by your old service, make it extend `WonderWp\Component\Task\Definition\AbstractWpCliCommand`, implement `WonderWp\Component\Task\Definition\WpCliCommandInterface`, and add a static `getName(): string` (see [Declaring a command](01_Declaring_a_command.md));
2. move it to `includes/Commands/` (or your [configured discovery folder](02_Automatic_discovery.md));
3. remove the `\WP_CLI::add_command()` call for it from your old service's `register()`;
4. once every command is migrated, remove the service from your manager — the default service takes over.

If your old service did more than register commands (logging, conditional registration…), move that behaviour into [your own `CommandServiceInterface` service](05_Overriding_command_registration.md) instead of deleting it.

## See also

- [Automatic discovery](02_Automatic_discovery.md) — the new default registration flow
- [Overriding command registration](05_Overriding_command_registration.md) — if you still need a custom service
- [Reference](90_Reference.md) — the deprecated symbol
