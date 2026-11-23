# UIcore Wiki

> **Language:** English | [Русская версия](Home-RU)

UIcore is a world-space interface framework for Minecraft servers. It places menus around the player's camera and lets players interact with text, items, buttons, and input fields using a visual cursor.

## Start here

- [Install UIcore](Installation) and its required dependency.
- [Create a menu](Menu-Guide) using YAML.
- [Build camera cutscenes](https://github.com/kekaop/UIcore/wiki/Cutscenes) or [add drag and drop and zoom](https://github.com/kekaop/UIcore/wiki/Interactions).
- [Set up slots and templates](https://github.com/kekaop/UIcore/wiki/Slots-and-Templates) or [animate coordinates with expressions](https://github.com/kekaop/UIcore/wiki/Dynamic-Coordinates).
- [Extend UIcore with Java](Java-API).
- [Configure built-in and optional integrations](Integrations).
- [Check tested server builds and known client issues](Compatibility).
- [Try the bundled menus and watch the demos](Showcase).

Follow the sidebar for installation, YAML examples, and the Java API. Start with `/uicore run demo_main` after installing UIcore.

## Features

- World-space text, item displays, buttons, hover feedback, cursor styles, click animations, and tooltips.
- Chat input fields, toggles, permissions, click requirements, cooldowns, and per-player element states.
- Reusable templates, item slots, player avatars, and personal Sponge schematic previews.
- Per-menu controls for menu visibility, player visibility, and damage caused by other players.
- Built-in optional Vault and LuckPerms integrations, plus optional PlaceholderAPI, FancyNpcs, SkinsRestorer, and CraftEngine support.
- Public Java API for actions, data providers, conditions, and custom components.

## Requirements

- Minecraft 1.21.1 or newer on Paper or a compatible server.
- PacketEvents 2.14.0 is required.
- Use the Java runtime required by your Minecraft/server build. UIcore uses Java 17 bytecode.
- On Folia, keep every menu scene within the camera's region.

## Project

- [Source repository](https://github.com/kekaop/UIcore)
- [Release 1.1.0](https://github.com/kekaop/UIcore/releases/tag/v1.1.0)
- [License: AGPL-3.0](https://github.com/kekaop/UIcore/blob/orven/normal-source-build/LICENSE)
- Original project: [CustomScreenMenu by wuhaoxian123](https://builtbybit.com/resources/customscreenmenu.108929/), included with the author's permission.
