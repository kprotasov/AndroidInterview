### Базовые типы Kotlin: Any, Unit, Nothing

В Kotlin у иерархии типов есть несколько особых точек: **Any** / **Any?** сверху, **Nothing** снизу, плюс **Unit** как тип «нет осмысленного результата».

#### Any и Any?

**`Any`** — корень иерархии **не-nullable** типов: все не-null типы в итоге являются его подтипами (аналог идеи `Object` в Java, но это не один в один тот же платформенный тип).

- У `Any` есть базовые члены вроде `equals`, `hashCode`, `toString`.  
- **`Any?`** — это `Any` или `null`. Он **надтип** для `Any` и вообще **верх иерархии**: подтипом `Any?` является любой тип (включая nullable).  
- Поэтому точнее: абсолютный верх — **`Any?`**; **`Any`** — верх среди типов без `null`.

```kotlin
fun describe(x: Any): String = x.toString()
describe(1)
describe("hi")
```

#### Unit

**`Unit`** — тип для функции, которая **ничего полезного не возвращает** (аналог `void` в Java, но это **настоящий тип** с единственным значением `Unit`).

```kotlin
fun log(msg: String): Unit {
    println(msg)
}

fun log2(msg: String) {  // Unit подразумевается
    println(msg)
}
```

`Unit` — обычный тип в иерархии: он **наследует `Any`** (подтип `Any`), а не стоит «сбоку» от неё. Его выделяют из‑за смысла «нет результата», а не из‑за особого места вне `Any`.

Зачем тип, а не «пустота»:
- функции — значения; можно писать `(Int) -> Unit` (колбэк без результата);
- `Unit` можно вернуть явно, передать, использовать в generic, где нужен тип.

#### Nothing

**`Nothing`** — тип, у которого **нет значений**. Им обозначают код, который **не завершается нормально**: всегда бросает исключение, бесконечный цикл, или ветка, которая не может случиться.

```kotlin
fun fail(message: String): Nothing {
    throw IllegalStateException(message)
}

val name: String = person.name ?: fail("no name")
// после fail компилятор знает: дальше имя точно String
```

`Nothing` — **подтип любого** типа («дно» иерархии) по правилам системы типов: поэтому `fail()` можно использовать там, где ждут `String`, `Int` и т.д.

#### Рядом на схеме

```text
        Any?          (что угодно, в т.ч. null)  ← верх иерархии
         |
        Any           (любой не-null объект)
       / | \
  String Int Unit ...
       \ | /
      Nothing         (нет значений; «сюда не дойти»)
```

#### Когда что

| Тип | Смысл | Типичный случай |
|-----|--------|-----------------|
| `Any?` | Любой тип, включая null | Самый общий верх |
| `Any` | Любой не-null объект | Общий API без null |
| `Unit` | Нет результата (подтип `Any`) | `onClick`, `forEach`, `println` |
| `Nothing` | Не возвращается нормально | `throw`, `TODO()` |

#### Ссылки

- [Kotlin: The Nothing type](https://kotlinlang.org/docs/exceptions.html#the-nothing-type)  
- [Unit](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-unit/)  
- [Any](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-any/)
