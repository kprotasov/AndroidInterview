### Ковариантность, контравариантность, инвариантность

Речь про то, **можно ли подставлять** обобщённый тип с наследником/родителем вместо другого.  
Если `Dog` — подтип `Animal`, то вопрос: является ли `Box<Dog>` подтипом `Box<Animal>`? Ответ зависит от **вариантности** `Box`.

#### Инвариантность (invariant)

Тип **нельзя** ни расширять, ни сужать по параметру.

`Box<Dog>` и `Box<Animal>` — **разные**, друг другу не подтипы.

В Kotlin обычные generic-классы по умолчанию **инвариантны**:

```kotlin
class Box<T>(var value: T)

fun take(box: Box<Animal>) { ... }

take(Box<Dog>(dog))  // ошибка: Box<Dog> не есть Box<Animal>
```

Почему так строго: у `Box` и читают, и пишут. Если бы разрешили передать `Box<Dog>` как `Box<Animal>`, внутрь могли бы положить `Cat` через тип `Animal` — сломали бы коробку с собаками.

`MutableList<T>` — инвариантен по той же причине.

#### Ковариантность (covariant) — `out`

Параметр типа используется **только как выход** (производитель: отдаём `T`, не принимаем `T` внутрь).  
Тогда: если `Dog` ⊂ `Animal`, то `Producer<Dog>` ⊂ `Producer<Animal>`.

В Kotlin: **`out T`** (Java: `? extends T`).

```kotlin
interface Producer<out T> {
    fun next(): T
    // fun add(t: T) — нельзя: T в «in»-позиции
}

fun feed(p: Producer<Animal>) { ... }
feed(object : Producer<Dog> { ... })  // ок
```

`List<T>` в Kotlin **ковариантен** (`List<out T>`): список только читают, `List<Dog>` можно передать туда, где ждут `List<Animal>`.

#### Контравариантность (contravariant) — `in`

Параметр типа используется **только как вход** (потребитель: принимаем `T`, не отдаём как результат `T`).  
Тогда направление **обратное**: если `Dog` ⊂ `Animal`, то `Consumer<Animal>` ⊂ `Consumer<Dog>`  
(потребитель животных умеет и собаку → подходит там, где ждут потребителя собак).

В Kotlin: **`in T`** (Java: `? super T`).

```kotlin
interface Consumer<in T> {
    fun accept(value: T)
}

fun register(c: Consumer<Dog>) { ... }
register(object : Consumer<Animal> { override fun accept(value: Animal) { ... } })  // ок
```

Пример: нужен ветеринар **на собак**. Подойдёт **общий зоодоктор по животным**: собаку ему принесли — вылечит, потому что он умеет шире (`Consumer<Animal>` там, где ждут `Consumer<Dog>`).  
Наоборот нельзя: нужен врач по **любым** животным, а дали только «собачника» — принесут кошку, и он не справится.

#### Как запомнить

| | Ключевое слово | Роль `T` | Подстановка |
|--|----------------|----------|-------------|
| Инвариантность | (по умолчанию) | и in, и out | Только точное `T` |
| Ковариантность | `out T` | только отдаём | `F<Child>` → `F<Parent>` |
| Контравариантность | `in T` | только принимаем | `F<Parent>` → `F<Child>` |

Правило в духе PECS: **Producer Extends (`out`), Consumer Super (`in`)**.

На уровне обычного наследования без generics: `Dog` можно передать в параметр `Animal` — это «ковариантность» аргументов функций по типу параметра в бытовом смысле; для **generic-типов** нужны явные `in`/`out`.

#### Ссылки

- [Kotlin generics: variance](https://kotlinlang.org/docs/generics.html#variance)  
- [Declaration-site variance](https://kotlinlang.org/docs/generics.html#declaration-site-variance)
