### Исключения: checked / unchecked и иерархия (Java и Kotlin)

#### Иерархия (общая для JVM)

```text
Throwable
├── Error          — серьёзные сбои JVM (OutOfMemoryError, StackOverflowError…)
└── Exception
    ├── RuntimeException и наследники  — unchecked
    └── остальные Exception            — checked (в Java)
```

- **`Throwable`** — корень всего, что можно бросить/`catch`.  
- **`Error`** — обычно не ловят в прикладном коде: система в плохом состоянии.  
- **`Exception`** — ожидаемые сбои программы/I/O/логики.  
- **`RuntimeException`** — подмножество Exception: ошибки программиста и «непредсказуемые» runtime-сбои (`NullPointerException`, `IllegalArgumentException`, `IndexOutOfBoundsException`…).

#### Checked vs unchecked (модель Java)

**Checked** — наследники `Exception`, но не `RuntimeException` (`IOException`, `SQLException`…).  
Компилятор Java **заставляет** либо обработать (`try/catch`), либо объявить в сигнатуре (`throws`).

**Unchecked** — `RuntimeException` (+ обычно говорят и про `Error`).  
Объявлять в `throws` и обязательно ловить **не обязан** — компилятор не требует.

Идея checked: API явно говорит «здесь может случиться восстанавливаемая ошибка». На практике спорят: много шума в сигнатурах, часто оборачивают в runtime.

#### Как в Kotlin

Kotlin **не различает** checked и unchecked на уровне языка.

- Функция **не** пишет `throws IOException` как обязательство компилятора.  
- Можно бросать и `IOException`, и `RuntimeException` — компилятор Kotlin не заставляет `catch`/`throws`.  
- Для Java-interop: если Kotlin вызывает Java-метод с checked, можно не объявлять throws; если нужно явно для Java-клиентов — `@Throws(IOException::class)`.

```kotlin
fun read(): String {
    throw IOException("fail")  // ок для компилятора Kotlin
}

@Throws(IOException::class)
fun readForJava(): String {
    throw IOException("fail")
}
```

Обработка одинаковая по синтаксису:

```kotlin
try {
    doWork()
} catch (e: IOException) {
    // ...
} finally {
    // ...
}
```

В Kotlin есть `runCatching { }`, `Result`, но это уже стиль, не замена иерархии JVM.

#### Ссылки
- [Java exceptions (Oracle)](https://docs.oracle.com/javase/tutorial/essential/exceptions/)  
- [Kotlin: Exceptions](https://kotlinlang.org/docs/exceptions.html)  
- [Kotlin @Throws](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.jvm/-throws/)
