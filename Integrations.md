# Integrations

> **Language:** English | [Русская версия](Integrations-RU)

UIcore starts without optional integrations. Install the plugin for the feature you need; the core menu system does not depend on these plugins.

## Built in

### Vault

When Vault and an economy provider are present, menus can read `{vault:balance}`, `{vault:formatted-balance}`, and the `vault:has-balance` condition. These handlers read balances only; they do not withdraw or deposit money.

### LuckPerms

When LuckPerms is present, menus can read the online player's primary group, prefix, and suffix, check inherited group membership, and compare metadata in the current context. UIcore caches values briefly and supports refreshing the open menu through the API.

## Optional plugins

- **PlaceholderAPI:** resolve installed placeholder expansions in menu text and supported values.
- **FancyNpcs:** provide personal NPC mirrors.
- **SkinsRestorer:** resolve player skins for avatar and NPC features.
- **CraftEngine:** use supported custom item and image tags.

These integrations are optional and version-sensitive. Check the server log and the compatibility information for the plugin versions installed on your server.

Read the complete [English built-in integrations guide](https://github.com/kekaop/UIcore/blob/orven/normal-source-build/docs/BUILTIN_INTEGRATIONS.md) for exact placeholders, condition names, parameters, and cache behavior.
