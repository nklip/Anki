# Bitwise operations

<sub>[Back to Computer Science](../Readme.md#content)</sub>

A **bit** is a digit that can be `0` or `1`. A **bitwise** operation on two integers lines up their bits and works on one pair at a time. **AND** finds the positions where both numbers have a `1`. **Exclusive OR (XOR)** finds the positions where the bits differ.

A video player can use one bit for sound, another for captions, and so on. With all its settings stored in one number, the player can use AND to check whether sound is on or XOR to flip it. To see how, start with the number twelve.

1. [Read a number in binary](#1-read-a-number-in-binary)
2. [Work out XOR and AND by hand](#2-work-out-xor-and-and-by-hand)
3. [Check and change settings with a mask](#3-check-and-change-settings-with-a-mask)
4. [Read bitwise expressions in Java](#4-read-bitwise-expressions-in-java)

## 1. Read a number in binary

Imagine counting twelve buttons. Put ten in a bag and leave two loose. The decimal number `12` records that count. The digit on the left (`1`) tells you how many groups of ten you have. The digit on the right (`2`) tells you how many single buttons are left. Together they give `1 × 10 + 2 × 1 = 12`.

**Binary** uses groups whose sizes double. Starting at the right, the columns stand for 1, 2, 4, 8, and so on. A `1` means you use one group of that size. A `0` means you skip it.

Now count the same twelve buttons as one group of eight and one group of four. Read the diagram from left to right. A `1` goes under 8 and 4, and a `0` goes under 2 and 1. That gives `1100` in binary because `8 + 4 = 12`.

![binary-place-values.svg](images/binary-place-values.svg)

You can also go from a number to its bits. To make ten, you need 8 and 2. Write a `1` in those places and a `0` in the others. Reading across the 8, 4, 2, and 1 places gives `1010`.

Java uses the prefix `0b` to mark binary digits, so `0b1100` and `12` are two ways to write the same integer. A Java `int` holds 32 bits. For these small numbers we draw only four because the other 28 are zero. Extra zeros on the left make columns easier to line up. For example, binary `0010` and `10` both mean two.

## 2. Work out XOR and AND by hand

Put twelve (`1100`) above ten (`1010`), lining up their rightmost digits. In each column, ask one question and write its answer as a bit. The columns work independently, so there is no carry into the next place.

This **truth table** lists all four possible pairs. Java uses `^` for XOR and `&` for AND.

| First bit | Second bit | XOR `^` (do they differ?) | AND `&` (are both 1?) |
| --- | --- | --- | --- |
| 0 | 0 | 0 | 0 |
| 0 | 1 | 1 | 0 |
| 1 | 0 | 1 | 0 |
| 1 | 1 | 0 | 1 |

Start with the **8 column** in each panel below. Both inputs have a `1` there. XOR writes `0` because the bits match. AND writes `1` because both are on. Now try the **4 column**, where the inputs are `1` and `0`, before looking at its result.

![xor-and-columns.svg](images/xor-and-columns.svg)

For XOR, the 4 and 2 columns differ. Reading the whole result gives `0110`, or **6**. For AND, only the 8 column has two ones. Its result is `1000`, or **8**. Each operation produces an integer you can use in another calculation.

To try the same pair in Java, save this program as `BitwiseDemo.java` and run `java BitwiseDemo.java`. The first two lines of output are in decimal. The next two show the same results in binary. `Integer.toBinaryString` leaves off extra leading zeros, so six appears as `110`.

```java
public class BitwiseDemo {
    public static void main(String[] args) {
        int a = 12;
        int b = 10;
        System.out.println(a ^ b);                         // 6
        System.out.println(a & b);                         // 8
        System.out.println(Integer.toBinaryString(a ^ b)); // 110
        System.out.println(Integer.toBinaryString(a & b)); // 1000
    }
}
```

## 3. Check and change settings with a mask

Each bit in our video player's settings stands for one on/off option. Such a bit is called a **flag**. A **mask** is a second bit pattern with a `1` in each position you want to select. The player currently has sound and captions on. To select sound and autoplay, put ones in the 8 and 2 places of the mask.

| Read each row across | Sound (8) | Captions (4) | Autoplay (2) | Loop (1) |
| --- | --- | --- | --- | --- |
| Current settings, `1100` | 1 | 1 | 0 | 0 |
| Mask, `1010` | 1 | 0 | 1 | 0 |

The autoplay column shows why the two rows have different meanings. The `0` in **settings** means autoplay is off. The `1` in the **mask** means we selected autoplay.

### Which selected settings are on?

Use **AND**. A mask bit of `1` lets the current bit through. A mask bit of `0` gives a result bit of `0`. The result of `1100 & 1010` is `1000`, so **only sound** is on among the selected options. Checking the settings leaves the player as it was.

```java
int settings = 0b1100;
int mask = 0b1010;
int enabled = settings & mask;        // 0b1000
boolean anyEnabled = enabled != 0;    // true
boolean allEnabled = enabled == mask; // false
```

For **any**, ask whether at least one selected bit survived. Sound alone contributes 8, which is why the test is `!= 0`. For **all**, ask whether every bit in the mask survived. Autoplay is missing, so the result differs from the mask. To check just one option, give the mask a single `1`. For example, `(settings & 0b0010) != 0` asks whether autoplay is on. The parentheses group the bitwise operation before the comparison.

### What happens if we flip the selected settings?

Use **XOR**. Where the mask has a `0`, the current bit passes through. Where the mask has a `1`, the current bit flips. With the same starting settings, `1100 ^ 1010` gives `0110`. Sound turns off, autoplay turns on, and captions stay on. This is what **toggle** means. A second toggle of the same settings undoes the first.

```java
int settings = 0b1100;
int mask = 0b1010;
settings = settings ^ mask; // 0110 after the first toggle
settings ^= mask;           // 1100 after the second toggle
```

For this `int` variable, `settings ^= mask` is short for `settings = settings ^ mask`. The assignment stores the new settings. Similarly, `settings &= mask` would store the filtered result and turn off every unselected option.

## 4. Read bitwise expressions in Java

**Checking odd or even.** The rightmost position is called **bit 0**. It is worth 1, and every place to its left is worth an even number. So `number & 1` keeps just the bit that decides whether the number is odd. For thirteen (`1101`), the result is `1`. For twelve (`1100`), it is `0`.

**Integer types and negative values.** With integer inputs, Java calculates `&` and `^` using `int` even for smaller types such as `byte`, `short`, and `char`. If either input is a `long`, the result is a 64-bit `long`. Java represents signed integers in **two's complement**, where the leftmost bit has a negative place value. For example, the `int` value `-1` has a `1` in all 32 positions. That makes `-1 & 12` equal to `12`, since every bit of twelve passes through. The rightmost-bit test for odd numbers works for negative integers too.

**Reading `^` in code.** If you've seen `2 ^ 3` used for “two cubed,” the Java result may surprise you. In Java the caret means XOR. Binary `10` and `11` differ only in the ones place, so `2 ^ 3` gives `1`.

**Conditions with `&` and `&&`.** With two boolean values (`true` or `false`), `^` asks whether exactly one is true, and `&` asks whether both are true. Boolean `&` checks the right side even when the left side is false. Use `&&` when the second check should run only if the first succeeds. For example, in `divisor != 0 && 10 / divisor > 1`, a zero divisor makes the first check false, so Java skips the division.

## Check your understanding

1. What is decimal nine in four binary digits? Which places did you use?

   <details>
   <summary>Answer</summary>

   `1001`. Nine is 8 + 1, so the outer two bits are `1`.

   </details>

2. Both inputs are binary `0110`. What do XOR and AND produce?

   <details>
   <summary>Answer</summary>

   XOR gives `0000` because every bit matches its partner. AND gives `0110` because both inputs have ones in the 4 and 2 places.

   </details>

3. The player's settings are `1100`. You want to flip only autoplay. Which mask do you use, and how would you check the result?

   <details>
   <summary>Answer</summary>

   Use `0010` to select autoplay. XOR gives `1110`, turning autoplay on while leaving the other three settings alone. To check, apply AND to `1110` and `0010`. The result is `0010`, which is nonzero, so autoplay is on.

   </details>

4. Why does `(number & 1) != 0` correctly identify fifteen as odd?

   <details>
   <summary>Answer</summary>

   Fifteen is binary `1111`. The mask `0001` keeps just the rightmost bit, so the result is `1`. The other bits contribute 8 + 4 + 2, an even total.

   </details>

# Sources

- [Oracle Java Tutorial — Bitwise and Bit Shift Operators](https://docs.oracle.com/javase/tutorial/java/nutsandbolts/op3.html)
- [Java Language Specification §3.10.1 — Integer literals, including binary notation](https://docs.oracle.com/javase/specs/jls/se25/html/jls-3.html#jls-3.10.1)
- [Java Language Specification §4.2 — Integer types and two's complement](https://docs.oracle.com/javase/specs/jls/se25/html/jls-4.html#jls-4.2)
- [Java Language Specification §5.6 — Numeric promotion](https://docs.oracle.com/javase/specs/jls/se25/html/jls-5.html#jls-5.6)
- [Java Language Specification §§15.22–15.23 — Bitwise and boolean operators](https://docs.oracle.com/javase/specs/jls/se25/html/jls-15.html#jls-15.22)
- [Java Language Specification §15.26.2 — Compound assignment](https://docs.oracle.com/javase/specs/jls/se25/html/jls-15.html#jls-15.26.2)
- [Java API — Integer.toBinaryString](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/Integer.html#toBinaryString(int))
- [Java launcher — Running a program from a source file](https://docs.oracle.com/en/java/javase/25/docs/specs/man/java.html#using-source-file-mode-to-launch-source-code-programs)
