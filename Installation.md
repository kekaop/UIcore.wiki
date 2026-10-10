# Installation

> **Language:** English | [Русская версия](Installation-RU)

## Requirements

- Minecraft 1.21.1 or newer on Paper or a compatible server.
- [PacketEvents 2.14.0](https://modrinth.com/plugin/packetevents) is required.
- Use the Java runtime required by your selected Minecraft/server build. UIcore's plugin and API use Java 17 bytecode.
- PlaceholderAPI, FancyNpcs, SkinsRestorer, CraftEngine, Vault, and LuckPerms are optional.

## Install

1. Stop the server.
2. Download `UIcore-1.0.0.jar` from the [GitHub release](https://github.com/kekaop/UIcore/releases/tag/v1.0.0).
3. Place UIcore and PacketEvents in the server's `plugins/` directory.
4. Start the server. UIcore creates its configuration and example menus in `plugins/UIcore/menu/`.
5. Stand in an open area and run `/uicore run demo_main`. Close with `/uicore stop`.

## Create a menu

Create a `.yml` file in `plugins/UIcore/menu/`. Start with `camera-position.type: player`, then run `/uicore reload` after editing. The three `demo_*` menus show working examples and are installed automatically on a fresh server.

Read the complete [English installation guide](https://github.com/kekaop/UIcore/blob/orven/normal-source-build/release/INSTALL.md) and [menu authoring guide](https://github.com/kekaop/UIcore/blob/orven/normal-source-build/docs/MENU_AUTHORING_GUIDE.md). The latter covers coordinates, element types, input, states, templates, slots, permissions, and schematic previews.

Console commands triggered by a menu are disabled by default. If required, enable them and set an explicit command allowlist in `config.yml`.

## Folia

Keep all elements in one menu scene within the camera region. If a scene crosses a region boundary, move the camera or reduce the distance to the elements.

## Upgrade

Stop the server before replacing the JAR. Back up YAML files and schematics. Replace only UIcore; don't overwrite your configs with archive examples. After startup, test menus, clicks, navigation, `/uicore stop`, and the server log.
