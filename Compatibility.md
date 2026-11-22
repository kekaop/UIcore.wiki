# Compatibility

> **Language:** English | [Русская версия](Compatibility-RU)

UIcore targets Minecraft 1.21.1 and newer and declares Paper and Folia support. It uses Java 17 bytecode. The server must run the Java version required by its Minecraft/server build. PacketEvents 2.14.0 is required.

## Tested server builds

The release validation recorded local startup, reload, and shutdown checks on available Paper, Folia, Purpur, and Leaf builds. A test player also opened and closed `demo_main` on Folia 1.21.11. These results do not mean every interaction or optional integration was tested on every build.

UIcore 1.1.0 passed interaction and cutscene protocol tests on Paper and Folia 26.1.2. On Folia, keep each menu scene inside the camera's region. [Compatibility matrix](https://github.com/kekaop/UIcore/blob/orven/normal-source-build/docs/COMPATIBILITY.md) · [Release verification](https://github.com/kekaop/UIcore/blob/orven/normal-source-build/release/VALIDATION.md)

## NoChatReports and chat input

NoChatReports may interfere with signed chat and menu text input on some client setups. In the reported case, disabling the mod and fully restarting the client restored chat. The exact trigger was intermittent and has not been isolated. See the compatibility document for the observed setup and further details.

## Before deploying

Test the exact UIcore and server builds together. Check menu interactions, chat input, visibility with multiple players, schematics, reload, and shutdown. Verify optional integrations against the plugin versions installed on your server.
