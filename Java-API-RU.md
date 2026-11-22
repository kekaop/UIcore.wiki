# Java API и расширения

> **Язык:** [English](Java-API) | Русский

UIcore предоставляет Java API для плагинов, которым нужно добавлять действия меню, поставлять данные, проверять условия или регистрировать собственные компоненты. API находится в отдельном от реализации модуле.

## Зависимость Maven

```xml
<dependency>
  <groupId>io.github.kekaop</groupId>
  <artifactId>uicore-api</artifactId>
  <version>1.0.0</version>
  <scope>provided</scope>
</dependency>
```

В Maven Central доступен API 1.0.0. Для нового API выполни `mvn -pl uicore-api -am install` из исходников 1.1.0 и укажи версию `1.1.0` в зависимости. Управление катсценами и события перетаскивания описаны в [справочнике API](https://github.com/kekaop/UIcore/blob/orven/normal-source-build/docs/API_USAGE.md).

## Возможности API

- Регистрировать обработчики действий с пространством имён для взаимодействий с меню.
- Передавать простые значения в текст и свойства элементов.
- Добавлять собственные условия видимости и взаимодействия.
- Регистрировать повторно используемые компоненты, создающие определения элементов.
- Обновлять открытое меню игрока после изменения данных.

Используй стабильные ID с пространством имён, например `example:player_level`. Проверяй входные параметры, ограничивай объём работы и соблюдай требования планировщика сервера при обращении к Bukkit-объектам. На Folia доступ к игроку и миру должен выполняться в соответствующем регионе.

## Документация

Полное описание см. в [английском руководстве по API расширений](https://github.com/kekaop/UIcore/blob/orven/normal-source-build/docs/EXTENSION_API.md), [примерах использования API](https://github.com/kekaop/UIcore/blob/orven/normal-source-build/docs/API_USAGE.md) и [исходном коде примера расширения](https://github.com/kekaop/UIcore/tree/orven/normal-source-build/uicore-example-extension).
