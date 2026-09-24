### Context и его наследники: какие виды бывают и чем отличаются

`Context` в Android — абстрактный доступ к окружению приложения: ресурсы, файлы, системные сервисы (`getSystemService`), запуск компонентов (`startActivity`, `startService`, `sendBroadcast`), пакетная информация и т.д. Сам `Context` — абстрактный класс; реальная реализация — внутренний `ContextImpl`. То, с чем вы работаете в коде (`Activity`, `Application`, `Service`), почти всегда обёртки над ним.

#### Иерархия (упрощённо)

```
Context (abstract)
 └── ContextWrapper          — обёртка над уже существующим Context
      ├── Application
      ├── Service
      └── ContextThemeWrapper — Context + тема (Theme)
           └── Activity
                └── … (AppCompatActivity и т.д.)
```

**`ContextWrapper`**  
Не создаёт окружение с нуля, а **оборачивает уже готовый `Context`** (его возвращает `getBaseContext()`): обычно это системный `ContextImpl`, который система передала компоненту при создании. Почти все вызовы (`getResources()`, `getSystemService()`, `startActivity()` и т.д.) `ContextWrapper` просто **перенаправляет** в этот внутренний context. Смысл обёртки — добавить своё поведение или поля поверх того же API `Context`, не копируя всю реализацию.  
Так устроены `Application`, `Service` и дальше `ContextThemeWrapper` / `Activity`: снаружи вы видите `Activity`/`Service`, а работа с ресурсами и сервисами в итоге идёт в обёрнутый базовый context.

**`ContextThemeWrapper`**  
Тот же `ContextWrapper`, плюс привязка к **теме** (`android:theme` / `R.style…`). Умеет отдавать тематизированные ресурсы и корректно участвовать в inflate UI.

**`Activity`**  
Наследует `ContextThemeWrapper` → это **контекст с темой** и с UI-жизненным циклом. Тема экрана/окна влияет на стили при создании View и диалогов.

**`Application` и `Service`**  
Наследуют `ContextWrapper` **без** `ContextThemeWrapper` → это **контекст без темы Activity**.  
У `Service` в частности: сервис — не UI-компонент, у него нет окна и темы экрана. Его `this` (как context) годится для файлов, системных сервисов, уведомлений, запуска других компонентов, но **не** рассчитан на inflate layout’ов и диалоги «в теме текущего экрана» — для UI нужен Activity или явный `ContextThemeWrapper` с нужной темой.  
То же ограничение по теме относится и к `Application` / `getApplicationContext()`.

На практике важен не только класс в иерархии, но и **какой экземпляр** вы держите: Activity (с темой), Application/Service (без темы Activity) или обёртка вроде `ContextThemeWrapper`, если тему задали вручную.

#### Ссылки

- [Context](https://developer.android.com/reference/android/content/Context)  
- [ContextWrapper](https://developer.android.com/reference/android/content/ContextWrapper)  
- [ContextThemeWrapper](https://developer.android.com/reference/android/view/ContextThemeWrapper)
