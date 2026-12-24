# Functional programming

<sub>[Back to Computer Science](../Readme.md#content)</sub>

**Functional programming** combines small functions that compute new values without changing their inputs. Feeding one function's result into another is called **composition**.

Compare three styles on two bookshop tasks. Each example runs in JShell, Java 25's interactive shell.

1. [Checkout total](#1-checkout-total)
2. [Sale prices](#2-sale-prices)

## 1. Checkout total

Two books cost $8 and $12. Delivery adds $3. Trace the $20 subtotal, the loop's running total, and the cart's prices.

![checkout-total.svg](images/checkout-total.svg)

### Functional

A **pure function** gives the same result for the same inputs and has no **side effects** (changes visible outside it). You can test `addDelivery(20, 3)` repeatedly without charging anyone.

```java
int subtotal(List<Integer> prices) {
    return prices.stream().reduce(0, (sum, price) -> sum + price);
}

int addDelivery(int amount, int fee) {
    return amount + fee;
}

var prices = List.of(8, 12);
int total = addDelivery(subtotal(prices), 3);  // 23
```

A **stream** supplies the prices. Starting at `0`, `reduce` uses a **lambda** (a short function) to add each price to the sum. Because `reduce` accepts a function as an argument, it's a **higher-order function**.

### Imperative

The loop updates `total` for each book. Only this local variable changes.

```java
int checkout(List<Integer> prices, int fee) {
    int total = 0;
    for (int price : prices) {
        total += price;
    }
    total += fee;
    return total;
}

int total = checkout(List.of(8, 12), 3);  // 23
```

### Object-oriented

Each `Cart` owns a list of prices. After `addBook` changes the list, the same call to `cart.total(3)` gives a new result.

```java
class Cart {
    private final List<Integer> prices = new ArrayList<>();

    void addBook(int price) { prices.add(price); }

    int total(int fee) {
        return prices.stream().reduce(0, Integer::sum) + fee;
    }
}

var cart = new Cart();
int before = cart.total(3);  // 3
cart.addBook(8);
cart.addBook(12);
int after = cart.total(3);   // 23
```

The **method reference** `Integer::sum` supplies the same addition rule as the lambda.

## 2. Sale prices

Books priced at $10 or more get $2 off. Follow the rows to see why the $8 sale price comes from book B.

![sale-prices.svg](images/sale-prices.svg)

### Functional pipeline

`filter` keeps eligible prices, `map` discounts them, and `toList` builds a new list. The original list of integers is **immutable**. Its prices can't change, so you can reuse it for full-price orders.

```java
List<Integer> salePrices(List<Integer> prices) {
    return prices.stream()
        .filter(price -> price >= 10)
        .map(price -> price - 2)
        .toList();
}

var sale = salePrices(List.of(8, 10, 12));  // [8, 10]
```

### Imperative loop

`if` selects the books. Each `add` changes the result list.

```java
var sale = new ArrayList<Integer>();
for (int price : List.of(8, 10, 12)) {
    if (price >= 10) {
        sale.add(price - 2);
    }
}
// sale is [8, 10]
```

### Objects and functions

The `Book` record groups a price with two methods. In `filter`, `Book::qualifies` means `book -> book.qualifies()`.

```java
record Book(int price) {
    boolean qualifies() { return price >= 10; }
    int salePrice() { return price - 2; }
}

List<Integer> bookDeals(List<Book> books) {
    return books.stream()
        .filter(Book::qualifies)
        .map(Book::salePrice)
        .toList();
}

var books = List.of(new Book(8), new Book(10), new Book(12));
var sale = bookDeals(books);  // [8, 10]
```

## Check your understanding

1. Why is `checkout` pure even though it changes `total`?

   <details>
   <summary>Answer</summary>

   `total` is local. The same inputs give the same result with no side effects.

   </details>

2. What if you swap `map` and `filter` in the first sale example?

   <details>
   <summary>Answer</summary>

   The test sees `[6, 8, 10]`. Only `10` qualifies, so the result is `[10]`.

   </details>

# Sources

- [Scala Book — Functional programming](https://docs.scala-lang.org/scala3/book/fp-what-is-fp.html), [immutable values](https://docs.scala-lang.org/scala3/book/fp-immutable-values.html), and [higher-order functions](https://docs.scala-lang.org/scala3/book/fun-hofs.html)
- [Microsoft Learn — Pure functions and local changes](https://learn.microsoft.com/en-us/dotnet/standard/linq/refactor-pure-functions)
- [Microsoft Learn — Functional and imperative programming](https://learn.microsoft.com/en-us/dotnet/standard/linq/functional-vs-imperative-programming)
- [Java SE 25 — Stream pipelines](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/stream/package-summary.html) and [stream operations](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/stream/Stream.html)
- [Java SE 25 — Unmodifiable lists](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/List.html#unmodifiable)
- [Oracle Java Tutorials — Lambda expressions](https://docs.oracle.com/javase/tutorial/java/javaOO/lambdaexpressions.html) and [method references](https://docs.oracle.com/javase/tutorial/java/javaOO/methodreferences.html)
- [Oracle Java Tutorials — The for statement](https://docs.oracle.com/javase/tutorial/java/nutsandbolts/for.html) and [objects](https://docs.oracle.com/javase/tutorial/java/concepts/object.html)
- [Java SE 25 — Record classes](https://docs.oracle.com/en/java/javase/25/language/records.html)
- [Java SE 25 — Introduction to JShell](https://docs.oracle.com/en/java/javase/25/jshell/introduction-jshell.html)
