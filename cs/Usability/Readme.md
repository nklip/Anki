# Usability

<sub>[Back to Computer Science](../Readme.md#content)</sub>

**Usability** is how easy a product is to use. Jakob Nielsen, who made the term popular in software design, splits it into five quality components: **Learnability**, **Efficiency**, **Memorability**, **Errors**, and **Satisfaction**. Each one can be observed and measured with real users, so "easy to use" stops being a matter of taste.

## The five components

Take one screen as the running example: **Send money** in a banking app.

| Component | The question it asks | On the Send money screen |
| --- | --- | --- |
| **Learnability** | How fast does a user find out how to use it? | A first-time user sends money without a tutorial or a call to support. |
| **Efficiency** | How quickly and easily do users complete their tasks? | Paying a saved payee takes 3 taps, not retyping a 22-character German IBAN. |
| **Memorability** | How fast can a user remember how to use it after a break? | Someone who pays rent once a month finds Send money where it was last time. |
| **Errors** | Does it prevent users from doing things they shouldn't, and help them recover? | Send is disabled when the amount is above the balance, and the confirm step shows the payee's name. |
| **Satisfaction** | How much does a user enjoy using it? | Calm screens, plain words, and no surprise fee after pressing Confirm. |

Read the diagram from left to right as one user's life with the product. Learnability matters on the first visit, Efficiency every day, and Memorability when the user comes back after weeks away. Errors and Satisfaction are the two bands under all three moments, because a mistake or an annoyance can happen at any time.

![usability-five-components.svg](images/usability-five-components.svg)

Errors work in two layers. First **prevent** the mistake: block impossible input, and ask for confirmation before an action that cannot be undone. Then help the user **recover**: a plain message that names the problem and the fix, such as "Amount is above your balance of €120", beats "Error 4012".

A Java analogy: an API is a user interface for developers. `LocalDate.of(2026, 12, 12)` is learnable because it means what it says. The old `new Date(2026, 12, 12)` counts years from 1900 and months from 0, so it silently lands on 12 January 3927, a usability bug in the Errors column.

## Trade-offs and limits

- **Components can pull against each other.** Keyboard shortcuts make experts efficient but do not help beginners learn. A confirm step prevents errors but costs a tap every time. A bank keeps it because a wrong transfer is expensive.
- **Usable is not the same as useful.** Nielsen's formula is useful = usability + utility, where utility means the product has the features users need. An easy screen that cannot send money abroad still fails the user who needs that.

## How it is measured

- **Usability testing.** Give real users real tasks, watch where they struggle, and fix the design. Nielsen notes that about 5 users are usually enough to find the most important problems, so run many small tests rather than one big one.
- **Numbers per component.** Time to finish a task on the first try (Learnability), time for experienced users (Efficiency), error count and how bad each error is (Errors), and a rating after the session (Satisfaction). [Non-functional requirements](../Non-functional%20requirements%20and%20how%20to%20test%20them/Readme.md) shows such a target: 9 of 10 participants finish checkout unaided.

# Sources

- [Nielsen Norman Group — Usability 101: Introduction to Usability (Jakob Nielsen)](https://www.nngroup.com/articles/usability-101-introduction-to-usability/)
- [Nielsen Norman Group — 10 Usability Heuristics for User Interface Design (error prevention; recognize, diagnose, recover from errors)](https://www.nngroup.com/articles/ten-usability-heuristics/)
- [Java SE 21 API — java.util.Date(int year, int month, int date)](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/Date.html)
- [Java SE 21 API — java.time.LocalDate.of](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/time/LocalDate.html)
