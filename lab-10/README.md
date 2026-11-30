# Lab 10: Search and Recursion — Detailed Study Guide

**Course:** COMP1010 - Introduction to Programming

**Preparation:** Lecture 18 (Binary Search) and Lecture 19 (Recursion), along with functions, lists, strings, conditions, and loops from earlier lectures.

This guide supports **IPRFAL261–IPRFAL264**. It uses independent examples to explain the ideas behind the lab, including boundary cases and debugging techniques. Use the official Lab 10 handout for your section: each section has its own problem contexts and function requirements.

The lab has **three problems**. Problem 1 asks for iterative binary search; Problems 2 and 3 each have an iterative part and a recursive part. Submit the same three Python 3 files to both Codeforces and Canvas, following the official instructions.

## What you should be able to do

- Search a sorted list by narrowing an inclusive interval.
- Explain what `low`, `high`, and `mid` mean and identify when a search has failed.
- Design an iterative function and a recursive function for the same task.
- Identify a base case, make progress toward it, and use the value returned by a recursive call.
- Work with numerical sequences and string positions without confusing indexes and values.
- Test the smallest and largest permitted inputs, missing targets, odd and even lengths, and other boundary cases.
- Return results from functions and print exactly the output requested by the handout.

## 1. Read the contract first

Before writing code, identify what the program receives, which functions it must define, what each function returns, and what the program prints. A function's return value and a program's printed output are related but are not the same thing.

| Check | Questions to ask |
| --- | --- |
| Input | How many lines are there? Is each line a number, a list of numbers, a string, or one character? |
| Assumptions | Is the list already sorted? Are entries distinct? Which inputs are guaranteed valid? |
| Function | What are its exact name and parameters? What does it return? |
| Method | Does the part require a loop or recursion? Are certain operations forbidden? |
| Boundaries | What is the smallest allowed input? What does zero mean in this problem? |
| Output | How many lines are required? Are labels, spaces, or specific capitalization needed? |

Use your section's handout as the source of truth. The examples below teach the concepts; they are not the lab questions.

## 2. Functions, annotations, and docstrings

```python
def rectangle_area(width: int, height: int) -> int:
    """Return the area of a rectangle with the given width and height.

    width and height are non-negative integers. The result is an integer.
    """
    return width * height


area = rectangle_area(3, 5)
print(area)  # 15
```

- `width: int` and `height: int` describe the parameter types. The annotations do not read input or automatically check its type.
- `-> int` describes the type of value the function returns. For a Boolean result, use `-> bool`; for a string, use `-> str`.
- `return` sends a value to the caller. `print` displays something on the screen. A function with no executed `return` statement returns `None`.
- The handout asks for a docstring for **every function**, including helpers. Explain its purpose, parameters, and return value.
- Type annotations are useful documentation; follow your handout's exact requirements for function names and behavior.

For example, `print(rectangle_area(3, 5))` prints `15`. If the function itself only printed the area and did not return it, using its result in a calculation would not work as intended.

## 3. Input and output without surprises

One call to `input()` reads one line as a string. Choose the conversion that matches the specified line:

```python
length = int(input())
numbers = list(map(int, input().split()))
target = int(input())
```

Here the second line contains space-separated integers. The count `length` is a separate input; if the handout guarantees exactly that many numbers, do not invent extra error messages.

When a whole line can contain spaces, use `message = input()`. Calling `input().split()` creates a list of words and changes how spaces are represented. Preserve the original line until the task tells you how to process it.

In judged programs, avoid prompts such as `input("Enter a number: ")`: prompts are extra output. Follow the requested line count and labels exactly. For example, `print("Result:", 12)` produces `Result: 12`, while `print(12)` produces `12`. Python prints Boolean values as `True` and `False`.

## 4. Indexes and list boundaries

For `data = [4, 10, 17, 26]`, the indexes are `0, 1, 2, 3`. The number `17` is the **value** at index `2`; it is not the index itself. `len(data)` is `4`, while the last valid index is `3`.

| Expression | Result | Why |
| --- | --- | --- |
| `data[0]` | `4` | The first position is zero. |
| `data[len(data) - 1]` | `26` | The last index is one less than the length. |
| `data[-1]` | `26` | Python permits negative indexes, but a task may require non-negative positions. |
| `data[4]` | `IndexError` | Index 4 is outside this list. |

When an algorithm returns `-1` to mean “not found,” treat that as a marker. Do not immediately use it as `data[-1]`: Python would read the last element instead.

## 5. Binary search: the idea

Binary search works on values already sorted in the required order. With ascending numbers, comparing the target with the middle value tells us which half can be discarded. This avoids checking every entry one by one.

Suppose the list is `[2, 6, 11, 15, 22, 29, 34, 41, 48]` and we want `41`:

```text
Index:  0  1   2   3   4   5   6   7   8
Value:  2  6  11  15  22  29  34  41  48
```

Use `low` and `high` as **inclusive indexes**: both ends still belong to the search interval.

| Step | low | high | mid | Value at mid | Decision |
| --- | ---: | ---: | ---: | ---: | --- |
| 1 | 0 | 8 | 4 | 22 | `41 > 22`; continue to the right. |
| 2 | 5 | 8 | 6 | 34 | `41 > 34`; continue to the right. |
| 3 | 7 | 8 | 7 | 41 | Found at index 7. |

For integer indexes, `mid = (low + high) // 2`. In the second step, `(5 + 8) // 2` is `6`, not `6.5`.

If the middle value is too small, the next candidate interval begins at `mid + 1`. If it is too large, the interval ends at `mid - 1`. The middle position was just checked, so it is excluded. If `low > high`, the interval is empty and the target is absent.

For an independent missing-target trace, searching for `12` in the same list checks indexes `4`, `1`, `2`, and `3`; the remaining interval then becomes empty. Notice that `12` could fall between two values without being present.

### Visualization: target found at the edge

Suppose the target is `18` in this shorter list:

```text
Index:     0    1    2    3    4    5    6
Value:     3    7   12   18   25   31   44
          low             mid            high
```

The middle value is already the target, so return index `3`. Now search for `44` instead:

```text
Step 1: [3, 7, 12, 18, 25, 31, 44]   middle = 18; 44 is larger
                   ^
Step 2:                [25, 31, 44]   middle = 31; 44 is larger
                            ^
Step 3:                         [44]   middle = 44; found at index 6
                                 ^
```

The brackets show the part still under consideration. The indexes are still those of the **original** list. A target at either end must not be accidentally excluded.

### Visualization: target between two values

Search for `14` in `[2, 5, 9, 16, 21, 30]` using inclusive endpoints:

| Step | Current interval | `low` | `high` | `mid` | Decision |
| --- | --- | ---: | ---: | ---: | --- |
| 1 | `[2, 5, 9, 16, 21, 30]` | 0 | 5 | 2 | `9 < 14`: move `low` to 3. |
| 2 | `[16, 21, 30]` | 3 | 5 | 4 | `21 > 14`: move `high` to 3. |
| 3 | `[16]` | 3 | 3 | 3 | `16 > 14`: move `high` to 2. |
| Stop | empty | 3 | 2 | — | `low > high`; there is no match. |

```text
Index:  0   1   2   3   4   5
Value:  2   5   9  16  21  30
                   ^
              last candidate

After the last comparison: high = 2, low = 3
                                     empty interval
```

The final `mid` was a valid position, but the target was absent. Return the specified missing-value marker rather than the closest item or the position where the target could be inserted.

### Check a single remaining item

For `[9]`, the interval starts with `low = high = mid = 0`. Searching for `9` succeeds; searching for `4` moves `high` to `-1`, so the interval becomes empty. The condition `low < high` would skip the only item under the inclusive convention. Likewise, an unsuccessful search can finish with `low` equal to the list length; never read `data[low]` after the interval becomes empty without checking its validity.

### Inclusive versus half-open intervals

This guide uses an inclusive interval `[low, high]`, initialized with `high = len(data) - 1`. Some references instead use `[low, high)`, where `high` is excluded and can equal `len(data)`. Both conventions can work, but their loop conditions and updates differ. Pick one convention and keep it consistent; do not mix formulas from the two.

### Common binary search questions

- **Can I binary-search an unsorted list?** The comparisons do not safely eliminate a half unless the list has the required ordering.
- **Can I sort it first?** Sorting changes positions. If a task asks for an index in the original list, sorting it without tracking original positions changes the meaning of the answer. Follow the handout.
- **What if the target is at the first or last index?** Include those cases in your tests; an incorrect interval update can accidentally skip either boundary.
- **What if there is one element?** Initially `low == high`; the loop must still examine it.
- **What if values repeat?** A normal binary search can find a matching position, but not necessarily the first or last duplicate. Check the contract. Lab 10's search lists contain distinct values.
- **What if the list is empty?** This lab's search input has at least one item, but in a general function `low = 0`, `high = -1` represents an empty interval.

## 6. Why the search is efficient

At each unsuccessful comparison, roughly half of the remaining interval is discarded. Searching a sorted list of 100,000 entries requires at most about 17 middle checks with this inclusive approach; a linear scan could examine all 100,000. Binary search takes `O(log n)` comparisons in the worst case; iterative search uses `O(1)` additional working space.

Avoid slicing the list repeatedly if the function must return an index in the original list: a sliced list has new local indexes and copying it also costs extra time and memory.

## 7. Iteration and recursion

Iteration repeats a body using a loop. Recursion solves a problem by calling the same function on a smaller instance. Both need a stopping condition.

| Iteration | Recursion |
| --- | --- |
| Keep track of the current state in variables. | Pass the smaller state to another function call. |
| The loop condition controls when to stop. | A base case returns without another recursive call. |
| Update the state on each iteration. | Make each recursive call move toward a base case. |

For each recursive design, answer these questions before coding:

1. What does the function return for its current input?
2. What input is simple enough to answer immediately?
3. How does the next call make the problem smaller?
4. How is the smaller result used to produce the current result?

Missing a base case, moving away from it, or failing to use the returned result are common sources of errors.

## 8. An independent recursive example: factorial

For a non-negative integer, factorial is defined by `0! = 1` and `n! = n * (n - 1)!` for `n > 0`. This is a lecture example and is not a Lab 10 question.

```python
def factorial_iterative(n: int) -> int:
    """Return n factorial for a non-negative integer n using a loop."""
    result = 1
    for number in range(1, n + 1):
        result *= number
    return result


def factorial_recursive(n: int) -> int:
    """Return n factorial for a non-negative integer n using recursion."""
    if n == 0:
        return 1
    return n * factorial_recursive(n - 1)


print(factorial_iterative(4))  # 24
print(factorial_recursive(4))  # 24
```

`factorial_recursive(4)` does not immediately know its final value. It waits for a smaller call:

```text
factorial_recursive(4)
  = 4 * factorial_recursive(3)
  = 4 * 3 * factorial_recursive(2)
  = 4 * 3 * 2 * factorial_recursive(1)
  = 4 * 3 * 2 * 1 * factorial_recursive(0)
  = 4 * 3 * 2 * 1 * 1 = 24
```

Each call has its own `n`. At the base case the calls start returning; the multiplication happens as the waiting calls finish. Test `n = 0` as well as `n = 1` and larger values. Starting the iterative accumulator at `0` would make every product zero, including values that should not be zero.

### Visualization: calls go down, values come back up

For the same factorial function, imagine each call pausing until the call beneath it finishes:

```text
Calls made                         Values returned
factorial_recursive(3)  ---- waits ---->  3 * 2 = 6
  factorial_recursive(2) ---- waits --->  2 * 1 = 2
    factorial_recursive(1) -- waits -->  1 * 1 = 1
      factorial_recursive(0) -------->  1   (base case)
```

The base case returns first. Then the call for `1` returns, followed by the call for `2`, and finally the call for `3`. A call does not continue past the recursive expression until the smaller call returns.

The corresponding loop for `n = 4` also begins with the base value `1`:

| Before or after step | `number` | `result` |
| --- | ---: | ---: |
| Before the loop | — | 1 |
| After multiplying by 1 | 1 | 1 |
| After multiplying by 2 | 2 | 2 |
| After multiplying by 3 | 3 | 6 |
| After multiplying by 4 | 4 | 24 |

When `n = 0`, the loop has no iterations and returns its initial value `1`. This is a useful way to compare an iterative starting state with a recursive base case.

## 9. Return values and recursive calls

Compare these patterns:

```python
# Uses the value returned by the smaller call
return current_value + process(smaller_input)

# Calls the function but discards its return value
process(smaller_input)
```

The second line does not automatically return the recursive result. Similarly, `print(process(smaller_input))` displays a value but does not return it from the current function.

For debugging, trace on paper first. Temporary diagnostic prints can show the current arguments and when each call returns, but remove them before submitting if they are not part of the required output.

### Helpers and state

A helper function can carry extra state while the required public function keeps the exact parameters in the handout. For instance, an independent recursive sum of a list may use a helper receiving the list and a position. Its base case must be checked **before** reading an index outside the list. Give the helper a docstring too.

Do not rely on a mutable global counter across separate calls: a second call can inherit the first call's state. Parameters and return values make the computation easier to test independently.

## 10. Designing numerical recurrences

A recurrence describes a value in terms of smaller values. Read its indexing carefully: is the first position `0` or `1`? Are there one or two initial values? Does the input mean a position, a count of steps, or a value to be accumulated?

Independent example: a staircase model starts with `T(0) = 2`, and `T(k) = T(k - 1) + 3` for `k > 0`.

| k | 0 | 1 | 2 | 3 | 4 |
| --- | ---: | ---: | ---: | ---: | ---: |
| T(k) | 2 | 5 | 8 | 11 | 14 |

An iterative approach starts at the initial value and performs the specified number of updates. A recursive approach must return the initial value for `k = 0` and relate `T(k)` to `T(k - 1)`. Test zero updates and one update separately; they often reveal off-by-one errors.

### Visualization: one update per step

For `T(0) = 2` and `T(k) = T(k - 1) + 3`, the value after **three** updates is `11`:

```text
position:     0       1       2       3
value:        2  -->  5  -->  8  -->  11
                   +3      +3      +3
```

The iterative state begins at position `0`. After the first update it represents position `1`, not position `0` again. The recursive definition follows the same relationship in the other direction:

```text
T(3) = T(2) + 3
     = (T(1) + 3) + 3
     = ((T(0) + 3) + 3) + 3
     = 11
```

For `k = 0`, there are zero arrows and the answer is the initial value. Write down which step your variables represent before and after an update; this helps avoid an extra or missing iteration.

For a sequence depending on **two** earlier terms, keep the two positions distinct and check both initial cases. Do not replace a required recursive implementation with a loop or a closed-form formula.

### Repeated calls and performance

Some recursive definitions make two calls at each level and recompute the same smaller values many times. Such a direct implementation can grow exponentially; a loop keeping only the necessary previous values can be much faster. Memoization stores previous results and can reduce repeated work, but only use it if it is consistent with the requested method and course rules. Do not assume every recursive algorithm has logarithmic running time: that property depends on how the problem is divided.

For a small independent two-branch recurrence, suppose `R(0) = R(1) = 1` and `R(k) = R(k - 1) + R(k - 2)` for `k >= 2`. Its call tree for `R(4)` contains repeated subproblems:

```text
                       R(4)
                    /        \
                 R(3)        R(2)  <-- calculated again
                /    \       /   \
             R(2)   R(1)   R(1)  R(0)
             /  \
          R(1)  R(0)
```

The two `R(2)` calls have the same input but are separate calls in a direct recursive implementation. The two base cases are both needed, and the returned values must be combined according to the definition. This tree illustrates the cost of repetition; it is not a complete solution to an assigned question.

### Multiplication, addition, and zero

The identity value for a repeated sum is `0`; the identity value for a repeated product is `1`. Zero repetitions therefore need careful handling. When a handout prohibits an operator or built-in function, the restriction applies even if a shortcut would produce the same answer. Python integers can represent values larger than fixed 32-bit limits, but the program still needs an efficient method for the stated input range.

## 11. Recursion depth and progress

Every active recursive call uses a stack frame. A chain of calls that reduces a parameter by one has depth proportional to the number of reductions; a binary search that halves its interval has logarithmic depth. Python has a recursion limit, which depends on the environment. Do not assume you can increase it safely or rely on a particular computer's settings.

Test a recursive function on the largest input **allowed by your handout** in the same Python environment you use for submission. Make sure the recursive argument moves toward a base case on every path. For example, `f(n)` calling `f(n)` again without changing anything cannot reach a new base case.

## 12. Strings and matching positions

Strings use zero-based indexing, just like lists. For `text = "planet"`, `text[0]` is `"p"` and `text[len(text) - 1]` is `"t"`. An index one beyond the end is invalid.

When comparing positions from opposite ends, an independent string `"cabac"` gives these pairs:

| Left index | Right index | Characters |
| ---: | ---: | --- |
| 0 | 4 | `c`, `c` |
| 1 | 3 | `a`, `a` |

The middle character at index 2 has no different partner. For even lengths there is no single middle character. For a one-character string, there are no distinct opposite-end pairs. A two-character string has one pair. Make sure each pair is processed once if the task counts pairs.

### Visualization: odd and even lengths

```text
Odd length:   index     0   1   2   3   4
              text      r   a   d   a   r
                        |-----------|
                            |---|
                                ^
                        middle: no distinct partner

Even length:  index     0   1   2   3   4   5
              text      c   o   l   o   u   r
                        |-------------------|
                            |-----------|
                                |---|
```

In the even example, the pairs are `(c, r)`, `(o, u)`, and `(l, o)`. The example only shows how positions are paired; a task decides what to do when a pair matches or differs. If the left and right positions have met or crossed, there are no more **distinct** pairs to examine.

### Cleaning is a separate decision

Some tasks compare text after changing case or removing spaces; others use the original characters. Follow the specified order. For example:

```python
message = "A b C"
print(message.lower())             # a b c
print(message.replace(" ", ""))   # AbC
```

`lower()` returns a new string; it does not change the original. `replace(" ", "")` removes ordinary space characters, while `split()` and `join()` have different whitespace behavior. Only use the transformation and input characters the problem specifies. Case conversion is not a reason to delete punctuation or digits unless the task says so.

### Counting and character membership

To count an event, start at zero and add one only when the event happens. Consider a target at the first or last position, repeated targets, and no occurrences. `"A"` and `"a"` are different strings unless the comparison first normalizes case. If a problem forbids `count()`, do not hide that operation in a helper; use the required approach.

### Visualization: a counter changes only on a match

In the independent text `"map-marker"`, suppose the event is seeing a hyphen `-`:

```text
Character:   m   a   p   -   m   a   r   k   e   r
Event?       no  no  no  yes  no  no  no  no  no  no
Count:        0   0   0   1    1   1   1   1   1   1
```

The final count is `1`. If no character matched, it would remain `0`. For a different task, define the event according to that task before writing the condition; the table is a way to trace state, not a complete lab implementation.

### Recursion on a shrinking range

A helper can represent unfinished work with two positions. The following drawing shows how a range shrinks; it does not decide what a particular lab function should return:

```text
text:       p   q   r   s   t   u
indexes:    0   1   2   3   4   5
call 1:     L-------------------R     L = 0, R = 5
call 2:         L-----------R         L = 1, R = 4
call 3:             L---R             L = 2, R = 3
next:               R   L             L = 3, R = 2: crossed
```

Decide the result for the completed range before reading positions outside it. When combining information from a recursive call, remember that each call must return the result for its own range.

## 13. Comparing iterative and recursive results

For Problems 2 and 3, the two required functions should solve the same task using different methods. Test them with the **same input**, compare their returned values, then check both against the handout's definition. Two functions returning the same wrong answer do not prove correctness.

Build functions before adding the final input/output code. Call each function directly on small cases, including base cases. Then check the complete program's required line count and labels. A correct function can still fail a test if it prints extra debugging text or the main program displays the wrong variable.

## 14. Test ideas for all sections

The following are categories to try with valid inputs; consult your own handout for exact bounds and expected values.

| Topic | Cases to check |
| --- | --- |
| Sorted search | One item, target present and absent, first and last items, target between neighbours, target below the minimum or above the maximum, negative values, largest allowed list. |
| Numerical calculation | Zero and one step, minimum and maximum permitted parameters, results that stay zero or one, large results, and every stated initial condition. |
| Text comparison | One character, even and odd lengths, equal and different opposite-end pairs, differences close to a permitted threshold, and the maximum permitted length. |
| Text counting | Target absent, one occurrence, every character matching, target at either end, mixed case where allowed, and the maximum permitted length. |
| Input/output | Whole lines with spaces where allowed, exact labels and capitalization, correct number of lines, no input prompts or debugging prints. |

For a result that must be a Boolean, check both `True` and `False` cases. For a threshold, test one below, exactly at, and one above it **when those inputs are permitted**. Do not add invalid-input requirements to a problem that guarantees valid input.

## 15. Debugging checklist

| Symptom | What to inspect |
| --- | --- |
| Search never stops | Do `low` or `high` exclude the middle index on every unsuccessful comparison? |
| First or last item is missed | Are both interval ends included, and does the loop run when `low == high`? |
| `IndexError` | Did you use `len(items)` as an index, or read a string position before checking the base case? |
| `RecursionError` | Is there a reachable base case? Does every call make progress? Is recursion depth suitable for the largest input? |
| A function produces `None` | Does every intended path execute `return`? Did you print a value instead of returning it? |
| Only the recursive version is wrong | Are base cases correct? Is the smaller result returned or combined correctly? |
| Both versions disagree | Trace both on the smallest failing example; check the definition before deciding which is correct. |
| Local tests pass, judge rejects | Check whitespace, labels, capitalization, input line order, hidden assumptions, and all stated limits. |

## 16. Optional extra practice

These tasks are independent of the assigned lab problems:

1. **Recursive digit sum:** For a non-negative integer, return the sum of its decimal digits. Compare a loop with a recursive approach. Consider `0`, numbers ending in zero, and a single digit.
2. **Search trace:** For a sorted list of distinct integers, write down the values of `low`, `mid`, and `high` on paper while searching for a number that is absent. Try a one-element list as well as a longer list.
3. **Factorial comparison:** Adapt the factorial example to return the result without printing inside either function. Compare the two approaches for `0`, `1`, and `6`.
4. **Recursive greatest common divisor:** For non-negative integers, research the Euclidean rule `gcd(a, b) = gcd(b, a % b)` when `b != 0`. Identify the base case and explain why the process stops. Try cases where one input is zero.

## 17. Submission checklist

- [ ] I used the official question sheet for my own section and completed all three problems.
- [ ] Problem 1 uses the required iterative binary search; both parts of Problems 2 and 3 use their required methods.
- [ ] My functions have the specified names, parameters, return values, and docstrings, including any helpers.
- [ ] I tested ordinary inputs, base cases, boundary cases, and the largest allowed inputs.
- [ ] My output matches the requested line count, labels, spaces, and capitalization, with no extra prompts or debug output.
- [ ] I saved one Python file per problem using the naming format in the handout and submitted the same files to both Codeforces and Canvas.

## Further reading

- [Python tutorial: defining functions](https://docs.python.org/3/tutorial/controlflow.html#defining-functions)
- [Python tutorial: lists](https://docs.python.org/3/tutorial/datastructures.html#more-on-lists)
- [Python tutorial: formatted string literals](https://docs.python.org/3/tutorial/inputoutput.html#formatted-string-literals)
