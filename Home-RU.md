# Wiki UIcore

> **Язык:** [English](Home) | Русский

UIcore — фреймворк для интерфейсов на Minecraft-серверах. Меню располагается вокруг камеры игрока, а взаимодействовать с текстом, предметами, кнопками и полями ввода можно визуальным курсором.

## С чего начать

- [Установить UIcore](Installation-RU) и обязательную зависимость.
- [Создать меню](Menu-Guide-RU) в YAML.
- [Настроить катсцены](https://github.com/kekaop/UIcore/wiki/Cutscenes-RU) или [добавить перетаскивание и зум](https://github.com/kekaop/UIcore/wiki/Interactions-RU).
- [Настроить слоты и шаблоны](https://github.com/kekaop/UIcore/wiki/Slots-and-Templates-RU) или [оживить координаты выражениями](https://github.com/kekaop/UIcore/wiki/Dynamic-Coordinates-RU).
- [Расширить UIcore на Java](Java-API-RU).
- [Настроить встроенные и дополнительные интеграции](Integrations-RU).
- [Посмотреть проверенные сборки и известные проблемы клиента](Compatibility-RU).
- [Попробовать демонстрационные меню и посмотреть видео](Showcase-RU).

В боковом меню собраны установка, примеры YAML и справочник Java API. После установки начни с `/uicore run demo_main`.

## Возможности

- Текст, предметы, кнопки, эффекты наведения, курсор, анимации нажатия и подсказки в игровом мире.
- Поля ввода через чат, переключатели, права, условия клика, задержки и индивидуальные состояния элементов.
- Шаблоны, слоты, аватары игроков и персональный предпросмотр схем Sponge.
- Настройки видимости меню и игроков, а также урона от других игроков для каждого меню.
- Необязательные интеграции Vault и LuckPerms, а также PlaceholderAPI, FancyNpcs, SkinsRestorer и CraftEngine.
- Публичный Java API для действий, источников данных, условий и собственных компонентов.

## Требования

- Minecraft 1.21.1 или новее, Paper или совместимое серверное ядро.
- Обязательная зависимость — PacketEvents 2.14.0.
- Используй версию Java, необходимую выбранной сборке Minecraft/ядра. UIcore собран с bytecode Java 17.
- На Folia все элементы сцены должны находиться в регионе камеры.

## Проект

- [Исходный код](https://github.com/kekaop/UIcore)
- [Релиз 1.1.0](https://github.com/kekaop/UIcore/releases/tag/v1.1.0)
- [Лицензия AGPL-3.0](https://github.com/kekaop/UIcore/blob/orven/normal-source-build/LICENSE)
- Оригинальный плагин: [CustomScreenMenu автора wuhaoxian123](https://builtbybit.com/resources/customscreenmenu.108929/), публикация основана на разрешении автора.
