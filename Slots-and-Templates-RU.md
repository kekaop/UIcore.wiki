# Слоты и шаблоны

> [English](https://github.com/kekaop/UIcore/wiki/Slots-and-Templates) | Русский

**Шаблон** описывает готовый элемент. **Слот** задаёт позицию в меню и показывает выбранный шаблон. Решение о выборе может принимать YAML, состояние меню или другой плагин.

```yaml
reward_menu:
  camera-position:
    type: player
    distance: 1.5
  templates:
    bronze:
      type: item
      material: IRON_SWORD
      transform: gui
      scale: 0.7
      hitbox: { width: 0.9, height: 0.9, depth: 0.4 }
    diamond:
      type: item
      material: DIAMOND_SWORD
      transform: gui
      scale: 0.7
  slots:
    first_reward:
      x: -0.6
      y: 0.2
      z: 3.5
      content: bronze
      fallback: bronze
    second_reward:
      x: 0.6
      y: 0.2
      z: 3.5
      content: "{state.second_reward}"
      fallback: bronze
```

`content` принимает ID шаблона, плейсхолдер PlaceholderAPI или значение UIcore. Подстановка работает отдельно для каждого зрителя. Если результат пустой или шаблона с таким ID нет, UIcore использует `fallback` или оставляет слот пустым. Объявляйте шаблоны в `templates` того же меню.

Координаты и `position-update` принадлежат слоту. Шаблон задаёт тип, внешний вид, хитбокс и действия. [Выражения в координатах](https://github.com/kekaop/UIcore/wiki/Dynamic-Coordinates-RU).

## Изменить содержимое слота

```text
/uicore slot set <player> <menu> <slot> <template>
/uicore slot clear <player> <menu> <slot>
/uicore slot reset <player> <menu> <slot>
/uicore slot refresh <player> <menu>
/uicore slot set-global <menu> <slot> <template>
/uicore slot clear-global <menu> <slot>
/uicore slot reset-global <menu> <slot>
```

Приоритет источников такой: назначение для игрока, общее назначение, затем `content` из YAML. `clear` явно оставляет слот пустым. `reset` снимает переопределение и возвращает следующий источник. `refresh` перерисовывает открытое меню игрока с актуальными данными. Для команд нужно право `uicore.slot`. Те же операции доступны через [Java API](https://github.com/kekaop/UIcore/wiki/Java-API-RU).

## Анимировать замену

```text
/uicore slot transition <player> <menu> <slot> <template> <direction> <ticks> [distance] [easing]
```

Текущий предмет уходит в направлении `top`, `bottom`, `left`, `right`, `front` или `back`. Длительность задаётся в тиках. Расстояние и кривая движения необязательны. Новый предмет сразу появляется на целевой позиции, даже если у шаблона задана `entrance-animation`. Хитбокс обновляется вместе с элементом.

В `demo_gallery` три шаблона переключаются отдельно для каждого игрока. Для кнопок выбора требуется `uicore.slot`.
