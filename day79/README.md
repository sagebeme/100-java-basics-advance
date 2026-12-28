# Day 79 - Testing Properly: Mocks, Integration Tests and Coverage

> You've written tests for weeks. Today is about testing on purpose: which tests to write, what to fake and what to keep real, and how to see the code your tests never touch.

## 📖 The story

The community library in Kakamega lends out books with an exercise book and a pen. Atieno is writing them a system, and a book can be **checked out** only if it's on the shelf, and **returned** to make it available again. She wants two kinds of test:

- **Unit tests** check `BookService`'s own rules, fast, with the storage *faked*. A Mockito **mock** pretends to be the `BookRepository`, returns whatever the test tells it to, and records what was called.
- **Integration tests** check the pieces *together*: the real `BookService` with a real `InMemoryBookRepository`, doing a whole check-out and return.

Then she runs **JaCoCo**, which shows every line the tests ran and every line they missed. The current tests cover about 93% of the code.

## 🎯 Learning Objectives
- Tell unit tests and integration tests apart, and know what each is for
- Depend on an interface (`BookRepository`) so tests can swap in a fake
- Mock with Mockito: `@Mock`, `when(...).thenReturn(...)`, `verify(...)`
- Test the unhappy paths: an unknown book, a book already checked out
- Measure coverage with JaCoCo, and read the report
- Know what coverage can't tell you

## 🧰 What you'll use

**An interface is what makes faking possible:**

```java
public interface BookRepository {
    Optional<Book> findById(long id);
    List<Book> findAll();
    Book save(Book book);
}
```

`BookService` takes one in its constructor. Production code passes a real one; tests pass a mock or an in-memory one.

**A Mockito unit test:**

```java
@ExtendWith(MockitoExtension.class)
class BookServiceUnitTest {
    @Mock
    private BookRepository bookRepository;

    @Test
    void checkOutMarksAnAvailableBookUnavailable() {
        Book book = new Book(1, "Kifo Kisimani");
        when(bookRepository.findById(1L)).thenReturn(Optional.of(book));   // arrange

        new BookService(bookRepository).checkOut(1L);                       // act

        assertFalse(book.isAvailable());                                    // assert
        verify(bookRepository).save(book);                                  // and it was saved
    }
}
```

**The unhappy paths matter most:**

```java
assertThrows(NoSuchElementException.class, () -> bookService.checkOut(99L));   // no such book
assertThrows(IllegalStateException.class, () -> bookService.checkOut(1L));     // already out
```

**Coverage.** JaCoCo watches the tests run and writes `target/site/jacoco/index.html`: green lines ran, red lines didn't, yellow branches only went one way. A red line is a question nobody has asked yet. But 100% coverage doesn't mean correct: a test that runs a line without checking its result still counts. That's why every test here ends in an `assert` or a `verify` (rule 9 of [How We Write Code in This Course](../CODING_RULES.md)).

## 🪜 Steps

**Project: The Kakamega library** (the `day79/` folder is a finished version: build your own first, then compare).

1. `Book`, the `BookRepository` interface, and `InMemoryBookRepository`.
2. `BookService`: `addBook`, `listBooks`, `checkOut` and `returnBook`, with clear exceptions.
3. Unit tests with a mocked repository, including both failures.
4. Integration tests with the in-memory repository: a full cycle, a double check-out, an unknown book.
5. Run the coverage report and find the lines nobody tests.
6. Decide what returning a book that's already on the shelf should do, write the test first, then make it pass.

## 🧪 Run it and test it

Needs JDK 21 and Maven. From the repository root:

```bash
cd day79
mvn verify
```

Then open `day79/target/site/jacoco/index.html` in a browser.

## 🤖 Are the AI's tests any good?

An AI tool can write you a page of tests, all green. That tells you little: a test can run your code and check nothing. In this exercise you find out by breaking the code on purpose. A good test goes red when the code is wrong.

A free chat app is enough. With no AI at all, use the weak tests below. First read [Working With AI in This Course](../WORKING_WITH_AI.md).

1. **Write your own tests first** (steps 3 and 4 above), and commit your work, so the experiment can't lose anything.
2. **Ask the AI.** Paste in `Book`, `BookRepository`, `InMemoryBookRepository` and `BookService`, and ask: "Write JUnit 5 tests for `BookService`, in a class called `AiBookServiceTest` in the package `com.learning`." Save the answer as `day79/src/test/java/com/learning/AiBookServiceTest.java`.
3. **Read every line, then run only those tests.** They should be green. If they don't compile, look for a method or library the AI made up. If one is red, work out whether the test or the code is wrong.

   ```bash
   cd day79
   mvn test -Dtest=AiBookServiceTest
   ```

4. **Break `BookService` in one small way, run the tests again, and write down the result.** Then undo the break before you make the next one.

   | Break | What to change | Did a test go red? |
   |---|---|---|
   | A | In `checkOut`, delete `book.setAvailable(false);` | |
   | B | In `checkOut`, delete the whole `if (!book.isAvailable())` block | |
   | C | In `returnBook`, change `setAvailable(true)` to `setAvailable(false)` | |
   | D | In `checkOut`, delete `bookRepository.save(book);` | |

5. **Every break that stayed green is a missing check.** Write the test that catches it yourself, and watch it go red with the break in and green with it out.
6. **Do the same with your own tests.** Did they catch all four?

When you finish, `git diff src/main` should show nothing: every break is undone.

### Weak tests to practise on

These are **a made-up example of weak tests**, with their gaps put in on purpose. They aren't a real AI tool's answer to the question above. Save them as `day79/src/test/java/com/learning/WeakBookServiceTest.java`, and use `-Dtest=WeakBookServiceTest` in the steps above.

```java
package com.learning;

import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.Test;

import static org.junit.jupiter.api.Assertions.*;

class WeakBookServiceTest {

    private final Book book = new Book(1, "Kifo Kisimani");
    private BookService bookService;

    @BeforeEach
    void setUp() {
        bookService = new BookService(new InMemoryBookRepository());
        bookService.addBook(book);
    }

    @Test
    void checkOutWorks() {
        bookService.checkOut(1L);

        assertNotNull(book);
        assertEquals("Kifo Kisimani", book.getTitle());
    }

    @Test
    void checkOutTwiceIsHandled() {
        bookService.checkOut(1L);
        try {
            bookService.checkOut(1L);
        } catch (IllegalStateException e) {
            assertNotNull(e.getMessage());
        }
    }

    @Test
    void returnBookWorks() {
        bookService.checkOut(1L);

        assertDoesNotThrow(() -> bookService.returnBook(1L));
        assertEquals(1, bookService.listBooks().size());
    }
}
```

All three pass, and JaCoCo says they cover **100%** of `BookService`'s lines and branches. They still pass after break A, B, C or D: they catch **none** of the four. Before you read on, find out why for each one.

- `checkOutWorks` checks that the book exists and has its title. Both were true before `checkOut` ran.
- `checkOutTwiceIsHandled` passes if the exception comes, and passes if it doesn't. `assertThrows` would insist on it.
- `returnBookWorks` checks that nothing crashed and that there's still one book. It never asks whether the book is back on the shelf.

Here's a better test for `checkOut`. It goes in a class set up with `@Mock`, like the one in **What you'll use**:

```java
@Test
void checkOutTakesTheBookOffTheShelfAndSavesIt() {
    Book book = new Book(1, "Kifo Kisimani");
    when(bookRepository.findById(1L)).thenReturn(Optional.of(book));

    new BookService(bookRepository).checkOut(1L);

    assertFalse(book.isAvailable());
    verify(bookRepository).save(book);
}
```

It goes red for A (the `assertFalse`) and for D (the `verify`). It stays green for B and C, because it isn't about them: those two need tests of their own, and they're yours to write.

Break D is the sneaky one. The in-memory repository hands back the same `Book` object it stores, so the change shows up even if nobody saves it, and the integration tests in this folder stay green. A real database would forget the check-out. Only a test that asks "was it saved?" notices.

Breaking code to test the tests is called **mutation testing**. Tools can do it for you; for Java there's [PIT](https://pitest.org/), which is free. You don't need it today.

## 🆘 Stuck?

- **`UnnecessaryStubbingException`**: you told the mock to return something the test never used. Remove that `when(...)`; Mockito is pointing out a test that says more than it checks.
- **The mock returns `null`**: you didn't stub that call, or the argument doesn't match (`1` is an `int`, `1L` is a `long`).
- **No coverage report**: it's written in the `test` phase by the `jacoco-maven-plugin`. Run `mvn verify` (or `mvn test`), not just `mvn compile`.
- **Everything is mocked and the tests still pass when the app is broken**: that's the limit of unit tests. That's why the integration tests exist.

## ✅ Checklist
- [ ] Unit tests with a mocked repository
- [ ] Integration tests with real parts
- [ ] Tests for every failure, not just the happy path
- [ ] Read the coverage report and closed a gap
- [ ] Decided and tested what returning an available book does
- [ ] Broke `BookService` four ways and saw which tests noticed
- [ ] Committed code to Git

## ➡️ Next

Day 80 is a capstone: a Spring Boot app that predicts house prices with a model you train yourself.
