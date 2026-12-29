# ТЗ Lokio Light Card v1.0.3

Цель: воспроизводимая независимая Lovelace-карта для light.*. Нативный Web Component без сборки и внешних зависимостей. Регистрация lokio-light-card и window.customCards. Shadow DOM, ha-card, ha-icon, нативные button и range. setConfig валидирует entity и boolean, строит DOM; setter hass обновляет существующие элементы, не пересоздавая их. getCardSize возвращает 2/3. Конфигурация и полный контракт темы ниже.

## Поведение и архитектура
- Статус создаётся только при show_status true. При false отсутствует в DOM, исключена неявная ячейка CSS Grid. show_slider false исключает input и проценты. Компактная сетка: icon text toggle; полная: icon text percent toggle / icon slider slider slider. Название вертикально центрировано в своей области.
- Источник истины hass.states[entity]. on/off доступны; остальные и отсутствующая сущность недоступны. Яркость on = round((brightness ?? 255)*100/255), ограничить 0..100; off = 0. Не сохранять локально. При onoff-only блокировать slider. Иконка вызывает composed/bubbling hass-more-info с entityId.
- Toggle: нативный click, role switch, aria-checked; light.turn_on или turn_off. Range: input обновляет дорожку и проценты без сервиса; change отправляет brightness_pct либо turn_off при 0. Пока drag, обновления hass не перезаписывают range. pointercancel/blur возвращают актуальное состояние. Pending блокирует повторные вызовы до завершения Promise без визуального disabled; ошибки логируются и отправляется hass-notification; с момента отправки команды ожидаемые питание и яркость удерживаются до подтверждения HA либо до истечения 5 секунд; при ошибке или недоступности удержание отменяется. Не гарантируется мгновенное обновление устройства.
- Визуальный контракт: высота 106/82 px, полупрозрачный фон темы, радиальное янтарное свечение без filter/blur/transform/animation. CSS custom properties с fallback. Нативная клавиатура и touch; не перехватывать глобальные события.
- HACS: один JS в корне, hacs.json filename, README, примеры тем; тег v1.0.3. Не изменять родительские layout-card, сетку, климат или footer.

## Приёмка
1. Все четыре комбинации boolean: статус отсутствует при false, slider и проценты отсутствуют при false; название не уезжает в нижний угол.
2. on/off, яркость 1/50/100/0, внешний вызов HA, недоступная сущность, отказ сервиса, быстрые нажатия, onoff-only.
3. Сенсор и клавиатура, Android WebView, отсутствие артефактов соседних карт, обе темы, HACS install/update.
4. Проверить, что все переменные темы используются и что нет зависимостей или вспомогательных entity.

## Полный конфигурационный контракт
# Lokio Light Card v1.0.3

Самостоятельная карточка света Home Assistant. Без дополнительных карточек и вспомогательных сущностей.

## Установка HACS
Создайте публичный репозиторий `lokio-light-card`, загрузите содержимое архива в корень, опубликуйте тег `v1.0.3`. В HACS → Пользовательские репозитории добавьте URL, категория Dashboard. Установите карточку. Если ресурс не добавлен автоматически, добавьте `/hacsfiles/lokio-light-card/lokio-light-card.js` как JavaScript module. Перезагрузите приложение. Темы устанавливаются отдельно.

## Конфигурация
```yaml
type: custom:lokio-light-card
entity: light.device_light_1_brightness
name: Светильник
icon: mdi:ceiling-light
show_status: false
show_slider: true
```

| Параметр | Тип | По умолчанию | Назначение |
|---|---|---|---|
| `type` | string | обязательный | `custom:lokio-light-card` |
| `entity` | string | обязательный | `light.*` |
| `name` | string | friendly_name или entity | Название |
| `icon` | string | icon сущности или mdi:lightbulb | Иконка |
| `show_status` | boolean | true | Создавать строку статуса |
| `show_slider` | boolean | true | Создавать ползунок и проценты |

Параметры находятся непосредственно в карте, не в `variables`. Значения true/false без кавычек. При false статус отсутствует в DOM, название центрируется. Иконка открывает more-info. Переключатель вызывает light.turn_on/off по текущему состоянию. Ползунок показывает локальный процент при движении, вызывает сервис при change; 0 выключает свет. Недоступные сущности блокируют управление. Для onoff-only света укажите show_slider: false; если оставить true, ползунок блокируется. Проценты отражают яркость, не статус. Внешние изменения HA обновляют карту. Русские подписи фиксированы в этой версии.

## Тема
Все переменные необязательны, ниже значения по умолчанию. Добавляйте на уровне переменных темы; можно переопределять отдельно в modes.light/dark. Готовые полные темы в examples сохраняют настройки группы кнопок и климата из предыдущих файлов. После изменений вызовите frontend.reload_themes. Размеры задавайте согласованно, чтобы элементы помещались в карточку.

| Переменная | Значение | Назначение |
|---|---|---|
| `lokio-light-background` | `var(--lokio-button-card-background-color, var(--ha-card-background, #303030))` | Фон карточки |
| `lokio-light-border` | `1px solid rgba(255,255,255,.13)` | Рамка |
| `lokio-light-shadow` | `var(--ha-card-box-shadow, none)` | Тень |
| `lokio-light-radius` | `14px` | Скругление |
| `lokio-light-padding` | `12px` | Отступ |
| `lokio-light-height` | `106px` | Высота с ползунком |
| `lokio-light-compact-height` | `82px` | Высота без ползунка |
| `lokio-light-gap` | `8px` | Интервал колонок |
| `lokio-light-icon-box-size` | `64px` | Размер области иконки |
| `lokio-light-compact-icon-box-size` | `56px` | Размер области без ползунка |
| `lokio-light-icon-box-radius` | `14px` | Скругление области иконки |
| `lokio-light-icon-box-background` | `radial-gradient(ellipse at 50% 45%, rgba(255,255,255,.10), transparent 76%), var(--lokio-button-card-accent-color, transparent)` | Фон выключенной иконки |
| `lokio-light-icon-box-active-background` | `radial-gradient(ellipse at 50% 48%, rgba(255,233,163,.76) 0%, rgba(255,199,92,.54) 23%, rgba(255,169,50,.30) 43%, rgba(255,152,42,.10) 62%, transparent 78%), var(--lokio-button-card-accent-color, transparent)` | Свечение включенной иконки |
| `lokio-light-icon-size` | `36px` | Размер иконки |
| `lokio-light-icon-color` | `var(--lokio-button-card-icon-color, var(--secondary-text-color))` | Цвет иконки |
| `lokio-light-active-icon-color` | `#ffe5a8` | Активная иконка |
| `lokio-light-name-color` | `var(--lokio-button-card-name-color, var(--primary-text-color))` | Название |
| `lokio-light-name-size` | `16px` | Размер названия |
| `lokio-light-name-weight` | `500` | Вес названия |
| `lokio-light-status-color` | `var(--lokio-button-card-state-color, var(--secondary-text-color))` | Статус |
| `lokio-light-status-size` | `12px` | Размер статуса |
| `lokio-light-percent-color` | `var(--primary-text-color)` | Проценты |
| `lokio-light-percent-size` | `16px` | Размер процентов |
| `lokio-light-toggle-width` | `40px` | Ширина переключателя |
| `lokio-light-toggle-height` | `24px` | Высота переключателя |
| `lokio-light-toggle-hit-width` | `44px` | Ширина зоны нажатия |
| `lokio-light-toggle-hit-height` | `40px` | Высота зоны нажатия |
| `lokio-light-toggle-off-color` | `rgba(130,147,152,.72)` | Выключенный переключатель |
| `lokio-light-toggle-on-color` | `#ffd166` | Включенный переключатель |
| `lokio-light-toggle-thumb-size` | `20px` | Размер бегунка переключателя |
| `lokio-light-toggle-thumb-color` | `#f5f5f5` | Цвет бегунка переключателя |
| `lokio-light-toggle-thumb-shadow` | `0 1px 2px rgba(0,0,0,.2)` | Тень бегунка переключателя |
| `lokio-light-slider-height` | `28px` | Высота зоны ползунка |
| `lokio-light-slider-track-height` | `10px` | Толщина дорожки |
| `lokio-light-slider-track-radius` | `6px` | Скругление дорожки |
| `lokio-light-slider-active-color` | `#ffd166` | Заполненная дорожка |
| `lokio-light-slider-inactive-color` | `#829398` | Пустая дорожка |
| `lokio-light-slider-thumb-size` | `22px` | Размер бегунка |
| `lokio-light-slider-thumb-color` | `#f5f5f5` | Цвет бегунка |
| `lokio-light-slider-thumb-shadow` | `0 1px 3px rgba(0,0,0,.2)` | Тень бегунка |
| `lokio-light-disabled-opacity` | `.45` | Прозрачность недоступных контролов |

## Проверка
Проверьте четыре сочетания show_status/show_slider, сенсорное управление, внешние изменения света и недоступность. Реальный HA и Android требуют проверки после установки.

## v1.0.2 — синхронизация всей карточки

При change или click ожидаемое состояние питания и яркости отображается сразу во всех элементах. Подтверждение HA (питание и, для ползунка, точный округлённый процент) или тайм-аут 5 секунд завершает удержание. При включении переключателем используется последняя известная ненулевая яркость или 100% до подтверждения. Повторные вызовы во время Promise игнорируются без применения disabled и его полупрозрачности. При ошибке или недоступности отображается фактическое состояние. Темы и YAML карты не изменены.

## v1.0.3 — яркость выключенного света

При выборе яркости выше 0 для выключенного света сначала вызвать `light.turn_on` без яркости, дождаться состояния `on` (до 5 секунд после завершения вызова), затем вызвать `light.turn_on` с `brightness_pct`. На обоих этапах удерживать ожидаемое состояние всей карты, блокировать повторные команды без визуального disabled. После подтверждения включения заново запустить 5-секундный таймер подтверждения яркости. При ошибке или отсутствии подтверждения вернуть фактическое состояние и не отправлять яркость. Для включённого света — один вызов; для 0% — `light.turn_off`. Темы и конфигурация не изменены.
