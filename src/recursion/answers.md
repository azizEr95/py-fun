# C2: Recursion – Answers

## 2. sum()

1. **How many times is the "first element" stored? How much memory is used?**
   The first element `n1` is stored once per recursion level, i.e. *n* times for a
   list of *n* numbers (one copy in each stack frame). In addition, each level creates
   the slice `r = _numbers[1:]` (a new list of length n-1, n-2, ...), so with slicing
   memory is O(n²) in total; counting only the stored elements/frames it is O(n).

2. **Run-time estimate?**
   *n* recursive calls with constant work each → **O(n)** (slicing copies add
   another O(n) per call, giving O(n²) for this particular slicing implementation).

3. **How many stack-frames?**
   *n + 1* stack frames (one per element plus the base case `sum([])`).
   Python's default recursion limit (~1000) therefore limits the list length.

## 3. Fibonacci

1. **Generator concept:**
   A generator is a function containing `yield`. Calling it does not run the code
   but returns a generator object. Each `next()` runs the function until the next
   `yield`, returns that value and *pauses* the function (its state is kept).
   When the function ends, `StopIteration` is raised. Values are produced lazily,
   one at a time, instead of building everything in memory up front.

2. **Why can't `fib(60)` or `fib(90)` be computed recursively?**
   Each call `fib(n)` calls `fib(n-1)` and `fib(n-2)`, so the call tree grows
   exponentially (~1.6ⁿ calls). The same values are recomputed over and over.
   `fib(60)` needs ~10¹² calls, `fib(90)` ~10¹⁸ – that would take years.

3. **More limiting: memory or run time?**
   **Run time.** The recursion depth is only *n* (60 or 90 stack frames), so memory
   is no problem. The exponential number of calls is the problem.
   Memoization (`fib_memo`) stores each computed value in a dict, so each
   `fib(k)` is computed only once → O(n) calls.

## 4. Permutation

- **Growth of the number of permutations:**
  **n!** (factorial): 1, 1, 2, 6, 24, 120, 720, ... – each additional element
  multiplies the count by the new length *n*.

## 5. Powerset

- **Growth of the powerset size:**
  **2ⁿ** – every element is either in a subset or not; each additional element
  doubles the size.

## 6. Find Matching Pairs

| function        | best case | worst case | average   |
| --------------- | --------- | ---------- | --------- |
| `find`          | n steps   | n steps    | n steps   |
| `find_adjacent` | n steps   | n steps    | n steps   |
| `find_pairs`    | n² steps  | n² steps   | n² steps  |

`find` and `find_adjacent` must look at every element (every position) to find
*all* matches → always O(n) (O(n·k) for a pattern of length k).
`find_pairs` compares every element with every other element
(n·(n-1)/2 comparisons) → always O(n²). (With a hash set it could be done in O(n).)

## 7. Combinatorial Problem of Finding Numbers

- **How does the number of possible solutions to test grow?**
  Every subset of the input list is a candidate, so **2ⁿ** combinations must be
  tested (= size of the powerset). 20 numbers → ~10⁶, 64 numbers → ~1.8·10¹⁹,
  which is not feasible with brute force.

## 8. Hard Problem

Solved with a recursive decision tree (backtracking): numbers are sorted, at each
level the next number is either included or skipped, and a branch is **pruned** as
soon as the next number is larger than the remaining sum (all following numbers
are even larger). This cuts off almost all of the 2⁶⁴ branches.
