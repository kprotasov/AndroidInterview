### Что описывается в AndroidManifest.xml и как из манифеста работают BroadcastReceiver и ContentProvider?

`AndroidManifest.xml` — обязательный файл приложения. Система читает его при установке и при работе с компонентами: по манифесту Android узнаёт, **что это за приложение**, **какие у него компоненты** и **как с ним можно взаимодействовать**.

#### Что обычно описывают в манифесте

**1. Приложение в целом (`<application>` и атрибуты пакета)**  
- имя приложения, иконка, тема;  
- класс `Application` (если свой);  
- `android:allowBackup`, `android:usesCleartextTraffic` и другие флаги поведения;  
- процессы, в которых могут жить компоненты (по умолчанию один процесс на приложение).

**2. Компоненты приложения**  
Четыре основных типа, почти все объявляются в манифесте:

| Компонент | Тег | Обязательно в манифесте? |
|-----------|-----|---------------------------|
| Activity | `<activity>` | да |
| Service | `<service>` | да |
| BroadcastReceiver | `<receiver>` | да для статически зарегистрированных; динамические — нет |
| ContentProvider | `<provider>` | да |

Без объявления система, как правило, **не сможет** запустить Activity/Service/Provider и не доставит broadcast статическому receiver’у.

**3. Intent-фильтры (`<intent-filter>`)**  
Описывают, на какие неявные Intent’ы реагирует компонент: действия (`action`), категории (`category`), данные (`data` — scheme, host, mimeType и т.д.).  
Пример: Activity с `MAIN` + `LAUNCHER` — точка входа с домашнего экрана.

**4. Разрешения**  
- `<uses-permission>` — что приложение **просит** у системы/пользователя (интернет, камера, уведомления…);  
- `<permission>` — свои кастомные разрешения, если нужно ограничить доступ к вашим компонентам;  
- у компонентов — `android:permission`, чтобы вызывать их могли только обладатели нужного permission.

**5. Требования к устройству и SDK**  
- `minSdkVersion` / `targetSdkVersion` / `compileSdk` (в современном Gradle часто в `build.gradle`, но смысл тот же — контракт с системой);  
- `<uses-feature>` — камера, Bluetooth и т.п. (влияет на видимость в Play Store и на проверки возможностей).

**6. Прочее**  
метаданные (`<meta-data>`), queries для видимости пакетов (Android 11+), instrumentation для тестов и др.

#### BroadcastReceiver и манифест

**BroadcastReceiver** — компонент, который получает широковещательные сообщения (системные или от приложений): зарядка, смена сети, свой custom action и т.д.

Есть **два способа регистрации**:

**1. Статическая (в манифесте) — `<receiver>`**

```xml
<receiver
    android:name=".BootCompletedReceiver"
    android:exported="true"
    android:permission="android.permission.RECEIVE_BOOT_COMPLETED">
    <intent-filter>
        <action android:name="android.intent.action.BOOT_COMPLETED" />
    </intent-filter>
</receiver>
```

- Система знает о receiver **даже если процесс приложения не запущен**: при подходящем broadcast может создать процесс и вызвать `onReceive()`.  
- С Android 8.0 (API 26) для **неявных** broadcast’ов из манифеста сильно ужесточили правила: многие системные события статически ловить нельзя (или только из whitelist). Явные broadcast’ы и часть исключений — по-прежнему ок.  
- `android:exported` — могут ли другие приложения слать этому receiver Intent (на новых SDK для компонентов с intent-filter обычно нужно указывать явно).  
- Часто вешают `android:permission` на входящие вызовы, чтобы чужие приложения не слали вам «фейковые» события.

**2. Динамическая (в коде) — `Context.registerReceiver()`**  
В манифесте **не** объявляется. Живёт, пока жив контекст/пока не сделали `unregisterReceiver()`. Подходит для событий, пока приложение на экране или сервис работает. На новых версиях Android для таких receiver’ов тоже важны флаги вроде `RECEIVER_EXPORTED` / `RECEIVER_NOT_EXPORTED`.

**Жизненный цикл `onReceive()`** короткий: метод должен быстро отработать. Долгую работу отсюда обычно уводят в Service / WorkManager / корутину с осторожностью — после возврата из `onReceive` процесс могут прибить, если больше не на чем держаться.

#### ContentProvider и манифест

**ContentProvider** — способ **безопасного и стандартизированного доступа к данным** своего приложения (и иногда чужого): через URI вида `content://authority/path`. Им пользуются Cursor/ContentResolver, иногда FileProvider для шаринга файлов.

**В манифесте Provider обязателен**, иначе система о нём не знает:

```xml
<provider
    android:name=".data.AppContentProvider"
    android:authorities="com.example.app.provider"
    android:exported="false"
    android:permission="com.example.app.READ_DATA"
    android:grantUriPermissions="true">
    <!-- при необходимости: path-permission, meta-data для FileProvider и т.д. -->
</provider>
```

Важные атрибуты:

- **`android:authorities`** — уникальный «адрес» provider’а в системе (обычно `applicationId` + суффикс). По нему `ContentResolver` находит нужный provider.  
- **`android:exported`** — доступен ли другим приложениям. Для внутренних данных часто `false`; для шаринга наружу — `true` + жёсткие permission’ы.  
- **`android:permission` / `readPermission` / `writePermission`** — кто может читать/писать.  
- **`android:grantUriPermissions`** — можно временно выдать доступ к конкретному URI (типичный сценарий FileProvider + `Intent.FLAG_GRANT_READ_URI_PERMISSION`).  
- **`android:multiprocess`**, **`android:process`** — реже, про то, в каком процессе живёт provider.

**Связь с запуском приложения:** ContentProvider’ы инициализируются **очень рано** — при старте процесса, **до** `Application.onCreate()` (порядок создания provider’ов учитывается системой). Поэтому тяжёлую работу в `ContentProvider.onCreate()` обычно избегают: она увеличивает cold start.

Доступ снаружи/изнутри идёт через `ContentResolver.query/insert/update/delete/openFile` → система по `authority` находит объявленный в манифесте `<provider>` → вызывает методы вашего класса.

#### Как это стыкуется вместе

- Манифест — **контракт приложения с ОС**: компоненты, фильтры, права, экспортируемость.  
- **Receiver в манифесте** — «подписка», которую система может активировать даже без уже запущенного UI.  
- **Provider в манифесте** — публикация точки доступа к данным по `content://…` с правилами безопасности.  
- Activity/Service без записи в манифесте система не запустит; у Receiver есть альтернатива динамической регистрации; у Provider альтернативы «только в коде без манифеста» по сути нет.

#### Ссылки

- [App Manifest Overview](https://developer.android.com/guide/topics/manifest/manifest-intro)  
- [`<receiver>` element](https://developer.android.com/guide/topics/manifest/receiver-element)  
- [`<provider>` element](https://developer.android.com/guide/topics/manifest/provider-element)  
- [Broadcasts overview](https://developer.android.com/guide/components/broadcasts)  
- [Content providers](https://developer.android.com/guide/topics/providers/content-providers)
