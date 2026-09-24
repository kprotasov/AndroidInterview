### Коллекции в Kotlin: виды, массивы, Comparable

#### Read-only и mutable

В Kotlin коллекции разделены на **только для чтения** и **изменяемые**:

| Read-only | Mutable |
|-----------|---------|
| `List` | `MutableList` |
| `Set` | `MutableSet` |
| `Map` | `MutableMap` |

Read-only интерфейс **не даёт** `add`/`remove` в типах Kotlin. Это не «глубокая неизменяемость»: если с Java пришла реально мутабельная реализация, сзади её всё ещё могут менять. На практике: для своего кода — `listOf` / `mutableListOf`, наружу часто отдают `List`.

`List` в Kotlin **ковариантен** (`List<out T>`) — только чтение. `MutableList` **инвариантен** — и чтение, и запись.

#### Основные виды

**`List`** — упорядоченная последовательность, доступ по индексу, бывают дубликаты.  
Реализации: обычно array-list под капотом у `mutableListOf` / `listOf` (для маленьких — оптимизации).

**`Set`** — множество **уникальных** элементов (через `equals`/`hashCode`). Порядок: у `HashSet` не гарантирован; `LinkedHashSet` сохраняет порядок вставки; `sortedSetOf` / `TreeSet` — по сортировке.

**`Map`** — ключ → значение. Ключи уникальны. `HashMap` / `LinkedHashMap` / sorted-варианты — та же логика порядка.

Ещё встречается:
- **`ArrayDeque`** / очереди — когда нужен FIFO/LIFO;
- последовательности **`Sequence`** — ленивые цепочки `map`/`filter` (не «коллекция в памяти», а пайплайн).

Фабрики: `listOf`, `mutableListOf`, `setOf`, `mapOf`, `buildList { }` и т.д.

#### Коллекции vs массивы (`Array`)

| | Массив `Array<T>` / `IntArray`… | Коллекция (`List` и др.) |
|--|--------------------------------|---------------------------|
| Размер | Фиксированный после создания | Обычно может расти (`MutableList`) |
| Тип | Отдельные типы; `Array` — не то же, что `List` | Иерархия коллекций, generics |
| API | `size`, индексы, мало «коллекционных» операций | Богатый API: `map`, `filter`, `groupBy`… |
| На JVM | `Array<Int>` — объекты; `IntArray` — примитивы без boxing | `List<Int>` — элементы с boxing |
| Когда | Нужен фиксированный буфер, interop, perf с примитивами | Повседневная работа с наборами данных |

Массив **не** реализует `List`. Связка: `array.toList()`, `list.toTypedArray()`.

В Java массив ковариантен (`String[]` как `Object[]`) — источник дыр в type-safety. У Kotlin `Array` **инвариантен**; для примитивов — `IntArray`, `LongArray`, …

#### `Comparable` и `Comparator`

Нужны, чтобы **сравнивать** элементы (сортировка, `sortedSet`, `max`, …).

**`Comparable<T>`** — «естественный» порядок **внутри** типа: класс сам умеет сравнивать себя с другим.

```kotlin
data class User(val age: Int) : Comparable<User> {
    override fun compareTo(other: User) = age.compareTo(other.age)
}
```

**`Comparator<T>`** — порядок **снаружи**: отдельный объект правил сравнения (по имени, по дате, reverse…).

```kotlin
val byName = Comparator<User> { a, b -> a.name.compareTo(b.name) }
users.sortedWith(byName)
```

| | Comparable | Comparator |
|--|------------|------------|
| Где живёт | В самом классе (`compareTo`) | Отдельный объект/лямбда |
| Сколько порядков | Обычно один «естественный» | Сколько угодно |
| Пример | Сортировка по умолчанию | `sortedBy { it.name }` |

В Kotlin часто пишут `sortedBy { }`, `compareBy { }` — под капотом это Comparator.

Для `Set`/`Map` с порядком и для ключей хеш-структур помни: равенство для `HashSet` — `equals`/`hashCode`; для sorted — согласованность с `compareTo` (если `compareTo == 0`, логика «равны» для дерева).

#### Ссылки
- [Kotlin collections overview](https://kotlinlang.org/docs/collections-overview.html)  
- [Comparable / Comparator](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-comparable/)
