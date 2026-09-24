### Флаги запуска Activity

Флаги (`Intent.FLAG_ACTIVITY_*`) задают, **как** система поместит Activity в **task** и **back stack**: создать новый экземпляр, переиспользовать существующий, почистить стек и т.д. Их передают в `Intent` при `startActivity()`. Часть поведения пересекается с `launchMode` в манифесте — на собеседовании их часто спрашивают вместе.

Базовые понятия: **task** — стопка Activity одного «задания»; **back stack** — порядок внутри task, по которому работает кнопка Back.

#### Основные флаги

**`FLAG_ACTIVITY_NEW_TASK`**  
Activity стартует в **новом task** (или в существующем task с тем же affinity — по правилам системы).  
Обязателен, если `startActivity` вызывается **не из Activity** (Application, Service, BroadcastReceiver) — иначе будет исключение. Из Activity обычно не нужен, если не хотите отдельный task.

**`FLAG_ACTIVITY_SINGLE_TOP`**  
Если целевая Activity **уже на вершине** текущего stack — новый экземпляр **не** создаётся, вызывается `onNewIntent()`. Если её нет на вершине — создаётся как обычно.  
Близко к `launchMode="singleTop"`.

**`FLAG_ACTIVITY_CLEAR_TOP`**  
Если экземпляр целевой Activity **уже есть** в stack, всё, что выше неё, **уничтожается**, и эта Activity оказывается наверху.  
По умолчанию (с `standard`) существующий экземпляр тоже уничтожается и создаётся заново; в связке с `SINGLE_TOP` или `singleTop`/`singleTask` часто приходит `onNewIntent()` без пересоздания.  
Типичный кейс: «вернуться на главный экран и сбросить всё над ним».

**`FLAG_ACTIVITY_CLEAR_TASK`**  
Очищает весь task и стартует Activity как **корень** нового стека. Работает **вместе с** `FLAG_ACTIVITY_NEW_TASK`.  
Кейс: после логина/логаута сбросить всю навигацию.

**`FLAG_ACTIVITY_REORDER_TO_FRONT`**  
Если Activity уже в stack, её **поднимают наверх** (порядок остальных сохраняется, ничего над ней массово не убивают — в отличие от `CLEAR_TOP`). Создаётся новый Intent/`onNewIntent` по правилам, новый экземпляр не плодится, если она уже есть.

**`FLAG_ACTIVITY_NO_HISTORY`**  
Activity не остаётся в back stack: пользователь ушёл с неё — её не будет по Back. Удобно для splash / одноразовых экранов. Аналог в манифесте: `android:noHistory="true"`.

**`FLAG_ACTIVITY_NO_ANIMATION`**  
Без анимации перехода (деталь UX, не про стек).

#### Частые комбинации

| Цель | Флаги |
|------|--------|
| Старт не из Activity | `NEW_TASK` |
| Не плодить экземпляр, если уже наверху | `SINGLE_TOP` |
| Открыть экран и снести всё над ним в стеке | `CLEAR_TOP` (+ часто `SINGLE_TOP`) |
| Полный сброс task (логин и т.п.) | `NEW_TASK` \| `CLEAR_TASK` |

#### Связь с `launchMode` (кратко)

| launchMode | Суть |
|------------|------|
| `standard` | Каждый старт — новый экземпляр (по умолчанию) |
| `singleTop` | Как `SINGLE_TOP`: на вершине стека → `onNewIntent` |
| `singleTask` | Один экземпляр в task; при повторном старте чистится всё выше, `onNewIntent` |
| `singleInstance` | Task только для этой Activity, один экземпляр |

Флаги в Intent действуют **на конкретный запуск**; `launchMode` — **постоянное** поведение компонента в манифесте. При конфликте система комбинирует правила (детали зависят от пары mode + flags).

#### Ссылки

- [Intent flags (Activity)](https://developer.android.com/reference/android/content/Intent#FLAG_ACTIVITY_NEW_TASK)  
- [Tasks and the back stack](https://developer.android.com/guide/components/activities/tasks-and-back-stack)  
- [`launchMode`](https://developer.android.com/guide/topics/manifest/activity-element#lmode)
