### Generics: зачем нужны и что такое type erasure

**Generics (обобщения)** — способ писать код с **параметром типа**: `List<T>`, `Box<T>`, `fun <T> …`, чтобы работать с разными типами без потери проверки на этапе компиляции и без сырых `List` из объектов.

#### Зачем generics

До generics в Java коллекции хранили `Object`: приходилось кастить, ошибки типа ловились поздно, в runtime.

```java
List list = new ArrayList();
list.add("hi");
Integer x = (Integer) list.get(0); // ClassCastException в runtime
```

С generics компилятор знает тип элементов:

```java
List<String> list = new ArrayList<>();
list.add("hi");
String s = list.get(0); // без каста, ошибка типов — на компиляции
```

То же в Kotlin: `List<String>`, `class Repo<T>`, `fun <T> singleton(x: T)`.

Итого: **безопасность типов** + **переиспользование** алгоритмов/контейнеров без дублирования для каждого типа.

#### Что такое type erasure

На **JVM** (Java и Kotlin/Android) информация о параметрах типа **в основном стирается** после компиляции.

В bytecode `List<String>` и `List<Integer>` для машины часто выглядят как обычный `List` (сырой список объектов). Проверки generics делает **компилятор**; в runtime «полный» `T` обычно уже не доступен.

Следствия erasure (и Java, и Kotlin на JVM):

- нельзя узнать `T` так: `if (value is T)` / `new T()` / `T::class` в обычной generic-функции — `T` в runtime нет;
- нельзя перегрузить два метода только отличием `List<String>` vs `List<Int>` — после erasure сигнатуры совпадут;
- массивы generics ограничены (`new T[]` в Java проблематично) — из‑за того же стирания и ковариантности массивов;
- reflection видит чаще raw/`Object`, а не «живой» `String` у параметра списка (с оговорками про signatures в metadata).

```kotlin
fun <T> odd(list: List<T>) {
    // list::class не даст List<String> vs List<Int> как разные runtime-классы элементов
}
```

Erasure — компромисс ради совместимости со старым кодом и простой моделью JVM.

#### Generics в Kotlin: что добавить к Java-картине

**1. Declaration-site variance — `in` / `out`**  
В Kotlin вариантность часто пишут на объявлении типа (`List` уже `out`). Подробнее — в статье [про ковариантность](/section/kotlin/variance.md).  
В Java чаще use-site: `? extends` / `? super`.

**2. Star projection — `*`**  
`List<*>` — «список чего-то неизвестного» (близко к Java `List<?>`): читать как `Any?`, писать произвольное нельзя.

**3. Reified type parameters + `inline`**  
Kotlin может **сохранить** тип `T` в runtime для **inline**-функций с `reified`:

```kotlin
inline fun <reified T> List<*>.firstIsInstance(): T? =
    firstOrNull { it is T } as T?
```

За счёт `inline` тело встраивается, и проверка `is T` становится конкретной (`is String` и т.д.). В обычных (не inline) generic-функциях erasure как в Java.

**4. Примитивы и generics**  
В Kotlin `List<Int>` на JVM — это список **объектов** (boxing в `Integer`), не массив `int[]`. Локальный `Int` может быть примитивом, а в generic-контейнере — уже объект.

**5. Where / bounds**  
Ограничения параметра типа:

```kotlin
fun <T : Comparable<T>> max(a: T, b: T): T = if (a > b) a else b
```

В Java: `<T extends Comparable<T>>`. Несколько границ в Kotlin: `where`.

#### Ссылки
- [Kotlin generics](https://kotlinlang.org/docs/generics.html)  
- [Java generics / type erasure (Oracle)](https://docs.oracle.com/javase/tutorial/java/generics/erasure.html)
