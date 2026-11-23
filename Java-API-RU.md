# Java API UIcore

> [English](https://github.com/kekaop/UIcore/wiki/Java-API) | Русский

Формат YAML описан в [справочнике автора меню](https://github.com/kekaop/UIcore/wiki/Menu-Guide-RU). Здесь собраны примеры использования Java API.

Через API другие плагины могут открывать меню и менять элементы во время игры. Операции с игроком вызывайте из основного потока Paper или из планировщика игрока на Folia. [Правила работы API](https://github.com/kekaop/UIcore/wiki/Runtime-Contracts-RU).

## Подключение зависимости

API 1.0.0 доступен в Maven Central. Для API 1.1.0 откройте исходники релиза и выполните `mvn -pl uicore-api -am install` на JDK 21 или новее.

```xml
<dependency>
  <groupId>io.github.kekaop</groupId>
  <artifactId>uicore-api</artifactId>
  <version>1.1.0</version>
  <scope>provided</scope>
</dependency>
```

Укажите `UIcore` в `depend` или `softdepend` своего плагина и установите UIcore на сервер. [Регистрация действий, данных и условий](https://github.com/kekaop/UIcore/wiki/Extension-API-RU).

Получите сервис через `UIcoreProvider`.

```java
UIcoreApi api = UIcoreProvider.get();
if (api != null) {
    api.openMenu(player, "demo_main");
}
```

## Общие и персональные изменения

Вызов без `Player` меняет загруженное меню для всех зрителей до `/uicore reload`. Вызов с `Player` переопределяет элементы только для указанного игрока и обновляет его открытое меню.

```java
// Для всех зрителей demo_main.
api.addElement("demo_main", element);

// Только для этого игрока.
api.addElement(player, "demo_main", element);
```

Персональные вызовы подходят для экранов профиля, наград, индивидуальных кнопок и временных уведомлений.

## Открытие и закрытие меню

```java
api.openMenu(player, "demo_main");
api.closeMenu(player);
api.closeMenu(player, false); // Закрыть без телепорта в исходную точку.
```

Состояние меню можно прочитать следующими методами.

```java
boolean open = api.isMenuOpen(player);
Optional<String> current = api.getOpenMenu(player);
Set<String> menus = api.getMenuIds();
List<String> elements = api.getElementIds("demo_main");
```

## Добавление элемента

```java
MenuMutationResult result = api.addElement(
    "demo_main",
    MenuElementSpec.builder("api_button")
        .text("&aAPI button")
        .position(0.0, -0.4, 3.5)
        .textSize(0.45)
        .commands(List.of("[player] say clicked from API"))
        .hoverEnlarge(true, 1.2)
        .build()
);
```

У зрителей, которые уже открыли меню, отрисовка обновится автоматически.

Добавление для одного игрока.

```java
api.addElement(player, "demo_main",
    MenuElementSpec.builder("personal_reward")
        .text("<gold>Your reward")
        .position(0.0, -0.65, 3.5)
        .commands(List.of("[message] <green>Only you can see this."))
        .build()
);
```

## Редактирование элемента

```java
api.editElement("demo_main", "api_button", edit -> edit
    .text("&eUpdated text")
    .position(0.2, -0.4, 3.5)
    .set("pressed-style.text", "&aPressed")
    .set("pressed-style.duration", 5)
);
```

Редактор начинает с загруженных параметров элемента. Остальные свойства сохраняются.

Изменение для одного игрока.

```java
api.editElement(player, "demo_main", "title", edit -> edit
    .text("<aqua>Hello, " + player.getName())
);
```

## Поля ввода

Элемент может переводить фокус в поле ввода через чат.

```yaml
layout:
  nickname_field:
    type: input-field
    name: "<gray>Nickname: <white>{input.nickname}"
    field: nickname
    x: 0.0
    y: 0.2
    z: 3.5
    input-field:
      prompt: "<yellow>Type nickname in chat."
```

Обычная кнопка тоже может фокусировать поле.

```yaml
input-field: nickname
```

При активном поле UIcore перехватывает сообщение чата, сохраняет значение и обновляет открытое меню.

Поддерживаемые плейсхолдеры

```text
%uicore_input_nickname%
%input_nickname%
{input.nickname}
{menu.input.nickname}
```

В командах подставляется сохранённое значение. В тексте меню пароли маскируются, если показ пароля не включён.

Доступ через Java

```java
api.focusInputField(player, "nickname");
api.setInput(player, "nickname", "Orven");
String nickname = api.getInput(player, "nickname").orElse("");
Map<String, String> allInputs = api.getInputs(player);
api.clearInput(player, "nickname");
api.clearInputs(player);
```

Пример использования в действии меню

```yaml
command:
  - "[player] say My nickname is {input.nickname}"
  - "[console] lp user %player_name% meta set nickname {input.nickname}"
```

## Состояние меню игрока

Состояние хранится отдельно для игрока и меню. В нём можно запоминать активную вкладку, выбранный профиль и временные параметры.

```java
api.setState(player, "demo_main", "page", "2");
String page = api.getState(player, "demo_main", "page").orElse("1");
Map<String, String> state = api.getState(player, "demo_main");
api.clearState(player, "demo_main", "page");
api.clearState(player, "demo_main");
```

При изменении состояния через API открытое меню этого игрока обновляется.

## Условия

`visible-if` управляет отрисовкой, наведением и кликами. Скрытый элемент исключается из всех трёх операций.

```yaml
world_only_button:
  name: "<green>World button"
  x: 0.0
  y: 0.2
  z: 3.5
  visible-if:
    placeholder: "%player_world%"
    equals: world
```

Краткая запись проверки состояния

```yaml
page_two_title:
  name: "<yellow>Page 2"
  x: 0.0
  y: 0.4
  z: 3.5
  visible-if:
    state.page: 2
```

Комбинация условий

```yaml
admin_world_button:
  name: "<aqua>Admin world action"
  visible-if:
    all:
      - permission: "example.admin"
      - placeholder: "%player_world%"
        equals: "world"
      - state:
          page: 2
```

Для плейсхолдеров доступны `equals`, `not-equals`, `contains`, `not-contains`, `matches`, `greater-than`, `greater-or-equal`, `less-than` и `less-or-equal`. Их также можно указать через `operator` и `value`.

## Анимация

Секция `animation` настраивает анимацию текстового элемента меню `TextDisplay`.

```yaml
animated_title:
  name: "<gold>Animated"
  x: 0.0
  y: 0.5
  z: 3.5
  animation:
    type: bounce
    speed: 1.2
    amplitude: 0.12
```

Типы анимации

- `fade`
- `move` с необязательным `axis: x` или `axis: y`
- `rotate`
- `scale`
- `bounce`

Существующие настройки `floating-animation` продолжают работать.

## Удаление элемента

```java
api.removeElement("demo_main", "api_button");
```

Удаление и сброс для игрока

```java
api.removeElement(player, "demo_main", "personal_reward");
api.clearPlayerElements(player, "demo_main");
api.clearPlayerElements(player);
```

## Координаты и курсор

`camera-position` задаёт камеру. Координаты элементов отсчитываются от неё.

- `x` сдвигает элемент по горизонтали.
- `y` сдвигает элемент по вертикали.
- `z` сдвигает элемент вперёд от камеры.
- `camera-position.distance` задаёт расстояние до плоскости курсора.
- `hitbox.width`, `hitbox.height` и `hitbox.depth` задают область клика.

Примеры рассчитаны на `camera-position.distance: 1.5` и глубину элемента `z: 3.5`.

```yaml
demo_main:
  camera-position:
    world: world
    x: -187.0
    y: 100.0
    z: 347.0
    yaw: 0.0
    pitch: 0.0
    distance: 1.5
  layout:
    start:
      name: "<green>Start"
      x: 0.0
      y: 0.1
      z: 3.5
      hitbox:
        width: 0.9
        height: 0.28
        depth: 0.25
```

Общие настройки курсора находятся в `config.yml`.

```yaml
cursor-item:
  material: ARROW
  custom-model-data: 0
  scale: 0.5
  sensitivity: 1.0
  smoothing: 1.0
  max-x: 2
  max-y: 3
  movement-range:
    enabled: false
```

## NPC-зеркало

NPC-зеркало создаётся через FancyNpcs. Для синхронизации скина можно подключить SkinsRestorer.

```yaml
# npc_config.yml
enabled: true
offset:
  x: 2.0
  y: 0.0
  z: -4.0
sync:
  equipment: true
  skin: true
menu-settings:
  enable-for-all-menus: false
  use-whitelist-mode: true
  enabled-menus:
    - demo_main
```

UIcore управляет NPC при открытии, переключении и закрытии меню.

## События

События Bukkit для сеанса и взаимодействий

- `MenuOpenEvent`
- `MenuCloseEvent`
- `MenuSwitchEvent`
- `MenuHoverEvent`
- `MenuClickEvent`
- `MenuInputEvent`
- `MenuDragEvent` и `MenuDropEvent`

```java
@EventHandler
public void onMenuClick(MenuClickEvent event) {
    if ("danger_button".equals(event.getElementId())) {
        event.setCancelled(true);
    }
}

@EventHandler
public void onMenuInput(MenuInputEvent event) {
    if ("nickname".equals(event.getField())) {
        event.setValue(event.getValue().trim());
    }
}
```

Отмена `MenuClickEvent` блокирует команду элемента. Отмена `MenuInputEvent` блокирует сохранение значения из чата.

Для запрета сброса отмените `MenuDragEvent` в фазе `DROP`. Подписывайтесь на `MenuDropEvent`, если нужна уже сохранённая позиция до действий YAML `on-drop`. `getElementId()` возвращает ручку захвата, `getTargetId()` — перемещённый элемент, `getDropTargetId()` — зону приёма или `null` при свободном сбросе. Итоговое событие работает на планировщике игрока и не отменяется.

## Сохранение и обновление

- Изменения API действуют для загруженного меню в памяти.
- `/uicore reload` перечитывает YAML и сбрасывает изменения в памяти.
- Из асинхронного кода перенесите вызов API на соответствующий планировщик.
- Чтобы сохранить изменения, отредактируйте YAML и выполните `/uicore reload`.
- После изменения внешних данных `refreshMenu(menuId)` перерисовывает меню активным зрителям.
