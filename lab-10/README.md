# Lab 10: Sorting and Binary Search — Detailed Study Guide

**Course:** COMP1010 - Introduction to Programming

**Preparation:** Sorting and algorithm design from Lecture 17, binary search from Lecture 18, and functions, lists, conditions, and loops from earlier lectures.

This guide supports **IPRFAL261–IPRFAL264**. It uses independent examples to explain the ideas behind the lab, including boundary cases and debugging techniques. Use the official handout for your own section: the sorting rules, search tasks, and input constraints differ between sections.

The lab has **three problems**: Problem 1 is sorting (Easy), Problem 2 is exact binary search (Medium), and Problem 3 is a binary search application (Hard). Submit the same three Python 3 files to both Codeforces and Canvas, following the official instructions.

## What you should be able to do

- Sort a list of integers in a small range using frequency counts and preserve repeated values.
- Search a sorted list by narrowing an interval.
- Explain what `low`, `high`, and `mid` mean and identify when a target is missing.
- Interpret duplicate values, range endpoints, neighbouring values, and tie rules.
- Test single items, first and last positions, absent targets, duplicates, and maximum inputs.
- Return results from functions and print exactly the output requested by the handout.

## 1. Read the contract first

Before writing code, identify what the program receives, which functions it must define, what each function returns, and what the program prints. A function's return value and a program's printed output are related but are not the same thing.

| Check | Questions to ask |
| --- | --- |
| Input | How many lines are there? Is each line a number, a list of numbers, a string, or one character? |
| Assumptions | Is the list already sorted? Are entries distinct? Which inputs are guaranteed valid? |
| Function | What are its exact name and parameters? What does it return? |
| Method | Which sorting or search method is required? Are certain operations forbidden? |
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
- **What if values repeat?** A normal binary search can find a matching position, but not necessarily the first or last duplicate. Check the contract. The Medium search list has distinct values; check your Hard problem because its rules can differ.
- **What if the list is empty?** This lab's search input has at least one item, but in a general function `low = 0`, `high = -1` represents an empty interval.

## 6. Why the search is efficient

At each unsuccessful comparison, roughly half of the remaining interval is discarded. Searching a sorted list of 100,000 entries requires at most about 17 middle checks with this inclusive approach; a linear scan could examine all 100,000. Binary search takes `O(log n)` comparisons in the worst case; iterative search uses `O(1)` additional working space.

Avoid slicing the list repeatedly if the function must return an index in the original list: a sliced list has new local indexes and copying it also costs extra time and memory.

## 7. Sorting by counting values

Sorting arranges values according to a rule. For ascending integer order, smaller values come first, and repeated values remain in the result.

When all numbers come from a **small known range**, one approach is counting sort: record how many times each value appears, then read those counts in order. This is different from the comparison-based sorts practised in Lab 9. The range matters: allocating a count for every possible number is not practical if values can be extremely far apart.

### An independent example

Suppose a small game records numbers from `0` to `5`:

```text
Original values:  [4, 1, 3, 1, 0, 4, 2]

Possible value:     0   1   2   3   4   5
Frequency:          1   2   1   1   2   0
                    |   |   |   |   |
Sorted values:      0   1 1 2   3   4 4
```

The frequency of `1` is `2`, so `1` appears twice in the sorted list. The frequency of `5` is `0`, so it does not appear. Reading the frequencies from `0` through `5` produces `[0, 1, 1, 2, 3, 4, 4]`. Seven input values produce seven output values.

To trace how frequencies change, start with a separate counter for each possible value:

| Value read | Frequency table for 0 through 5 |
| --- | --- |
| Before reading | `[0, 0, 0, 0, 0, 0]` |
| `4` | `[0, 0, 0, 0, 1, 0]` |
| `1` | `[0, 1, 0, 0, 1, 0]` |
| `3` | `[0, 1, 0, 1, 1, 0]` |
| `1` | `[0, 2, 0, 1, 1, 0]` |

The table shows only the first four values; continue the same idea for the rest. These are independent examples rather than the assigned inputs.

### Boundary cases and efficiency

- A value can appear once, many times, or not at all. Do not drop duplicates.
- Include **both** ends of the stated value range. If possible values are from `0` through `5`, six counters are needed, including index `5`.
- With one input value, the output has that same value. If all values are equal, it has the same number of copies.
- Reading the values takes time proportional to the number of inputs, while reading the counters takes time proportional to the range size. For range size `k` and `n` input values, the approach uses `O(n + k)` time and `O(k)` counting space, plus the output list if one is created.
- A function may construct a new list or change an existing list; follow the handout's return requirement. `return` and `print` have different purposes.
- Follow any restrictions on built-in sorting functions in the handout.

### Descending order and negative values

The order in which counts are read determines the output order. With possible values `0` through `5`, reading counts from `5` down to `0` gives descending order; every occurrence is still included.

For a small range containing negative values, map each allowed value to a non-negative counter index. Suppose the allowed values are `-2` through `2`:

```text
Value:         -2  -1   0   1   2
Counter index:  0   1   2   3   4
```

Adding `2` maps a value to its counter index; subtracting `2` maps the index back to the original value. Check both endpoints and make sure the final output contains the **values**, not the counter indexes. Do not use the value directly as an index when it can be negative: Python would treat `-1` as the last list position.

### Sorting by groups

A rule may ask for one group before another, with each group sorted internally. For example, if a task asks for multiples of three before other values, check both the group rule and the order *within* each group. Repeated values should stay in their assigned group. Also test inputs containing only one group.


## 8. Binary search with repeated values

In the Medium problem, values are distinct and a normal binary search finds the unique index. In some Hard problems, values may repeat and any matching index is not necessarily the first or last one.

```text
Index:  0  1  2  3  4  5  6  7
Value:  1  3  3  3  7  9  9  12
           |-----|
           three copies of 3
```

If an equality check finds a `3` in the middle, that only proves there is a match at that position. Whether the search should continue depends on the requested result: first match, last match, number of items, or a neighbouring value are different questions. Keep the candidate range and the meaning of each boundary clear. Indexes begin at zero even when the same value appears several times.

### Boundaries versus positions holding values

Consider the list above and the value `5`. The split between values smaller than `5` and values at least `5` is at position `4`:

```text
Index:    0  1  2  3 | 4  5  6  7
Value:    1  3  3  3 | 7  9  9 12
         smaller than 5 | at least 5
```

The boundary can also be `0` (nothing is smaller) or the list length (everything is smaller). A boundary equal to the length is meaningful as a position **between** elements, but it is not a valid index to read. A boundary does not by itself mean the target exists.

For repeated entries, distinguish “strictly less than” from “less than or equal to.” For example, in `[1, 3, 3, 3, 7]`, four values are less than or equal to `3`, while only one is strictly less than `3`. Write the comparison carefully and check duplicates at both ends.

## 9. Comparing distances and range endpoints

When comparing a request to two candidate numbers, absolute difference measures distance: `abs(14 - 11)` and `abs(17 - 14)` are both `3`. If the problem gives a tie rule, apply it explicitly; do not rely on the order in which candidates happen to be examined.

When checking a closed range, both endpoints are included. For example, in `[1, 4, 4, 8, 10, 13]`, the values in `[4, 10]` are `4, 4, 8, 10`. Repeated values count individually. A range that contains no list values has count `0`, and an endpoint need not appear in the list.

If a task asks for the nearest value below or above a target, consider exact matches and targets outside the list's minimum and maximum. A nonexistent neighbour and an existing value of `-1` are different: follow the handout's missing-value output. Do not use `-1` as a Python list index when it is an absence marker.

## 10. More than one query

Some problems have a sorted list followed by `q` separate requests. Read the line containing `n` and `q`, read the list once, and then process exactly `q` lines in order. A query may have one value or two values; follow your section's input format.

```text
List:       [2, 6, 10, 15]
Requests:   6, then 3, then 15
Output:     one line for the first request
            one line for the second request
            one line for the third request
```

The diagram shows the output order, not the answers to a specific task. When `n` and `q` are both large, a fresh linear scan for every query can require up to `n * q` comparisons; a logarithmic search per query is much more practical. Do not print prompts or debugging lines between answers.

## 11. Test ideas

The following are categories to try with valid inputs. Consult your section's handout for exact bounds and expected values.

| Topic | Cases to check |
| --- | --- |
| Sorting | One value, already sorted, reverse order, all equal, duplicates, endpoints of the allowed range, negative numbers where allowed, and the largest allowed input. |
| Exact search | One item present or absent; first, middle and last item; target between neighbours or outside both ends. |
| Repeated values | All values equal; a group of duplicates at the beginning or end; target absent between groups. |
| Bounds and ranges | Exact endpoints, lower and upper outside the list, a single-value range, and a range containing no values. |
| Neighbours and distances | Exact match, missing neighbour, one-item list, equal distances, negative values, and large differences. |
| Multiple queries | `q = 1`, repeated requests, requests in different orders, and the maximum allowed number of requests. |
| Input/output | Required line count, single spaces, missing-value spelling, no prompts, and no extra debugging output. |

## 12. Debugging checklist

| Symptom | What to inspect |
| --- | --- |
| Sorting misses an element | Are the frequency counters initialized for every allowed value and read in ascending order? |
| Duplicates disappear | Does the program preserve every input value, including repeated values? |
| Search never stops | Does every unsuccessful comparison shrink the interval? |
| First or last item is missed | Are the interval ends handled consistently, including `low == high` for an inclusive interval? |
| `IndexError` | Did a boundary equal `len(values)` or become negative before it was used as an index? |
| Wrong result for duplicates | Does the search require the first, last, or any matching position? |
| Wrong tie or missing neighbour | Are the tie and absence rules implemented as stated? Is `-1` a marker or an actual value? |
| A function produces `None` | Does every path return the required value, rather than just printing it? |
| Judge rejects otherwise plausible output | Check input order, required algorithm, output formatting and maximum input sizes. |

## 13. Optional extra practice

These exercises are independent of the assigned problems:

1. Count and sort the values `[3, 1, 3, 0, 2]`, assuming the allowed range is `0` through `3`. Write down the frequency table first.
2. Search a sorted list for a value that is absent between two neighbours. Record `low`, `high`, and `mid` at every step.
3. In `[2, 2, 5, 8, 8, 8, 11]`, mark the split before the first value that is at least `6`; repeat for `0` and `20`.
4. Create a collection of small test lists and compare your own counting-sort result with Python's `sorted()` **in a separate local test**, even when the submitted function is not allowed to use it.

## 14. Submission checklist

- [ ] I used the official question sheet for my own section and completed all three problems.
- [ ] Problem 1 uses counting sort; Problems 2 and 3 use the binary search methods required by the handout.
- [ ] My functions have the specified names, parameters, return values, and docstrings, including helpers.
- [ ] I tested ordinary inputs, duplicates where allowed, missing targets, boundary values, and large inputs.
- [ ] My output matches the requested line count, spaces and capitalization, with no extra prompts or debug output.
- [ ] I saved one Python file per problem using the naming format in the handout and submitted the same files to both Codeforces and Canvas.

## Further reading

- [Python tutorial: defining functions](https://docs.python.org/3/tutorial/controlflow.html#defining-functions)
- [Python tutorial: lists](https://docs.python.org/3/tutorial/datastructures.html#more-on-lists)
- [Python tutorial: formatted string literals](https://docs.python.org/3/tutorial/inputoutput.html#formatted-string-literals)
