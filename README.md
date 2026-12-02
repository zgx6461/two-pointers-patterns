# Two Pointers Template: The One Skeleton to Memorize, 6 Sub-Patterns With Working Code, and How to Tell Which One a Problem Needs

Most "two pointers template" articles hand you one snippet and leave. That leaves you stuck in the actual interview, when the problem isn't a textbook Two Sum and you have to decide which variation to reach for. This post fixes that: first a single universal skeleton with the five parts every two-pointer solution needs, then the six sub-patterns (opposite pointers, same-direction writer, fast–slow, sliding window, dedup enumeration, merge) each with a template, the invariant that makes it correct, and its classic LeetCode problems. A decision flowchart and a problem map tell you which pattern a new problem calls for, and the FAQ covers the questions people actually search for, like why 3Sum sorts first.

> **Quick take:** if the templates below are enough and you just want reps, free LeetCode practice is fine. If you want the patterns (two pointers included) packaged as a guided flowchart-to-problem path with company-specific question banks, AlgoMonster's Pro Annual is the plan most people need; the pricing page currently shows it at $99 with no monthly option. There's a free plan to test the style first: **👉 [Check AlgoMonster's current plans and pricing](https://algo.monster/subscribe?fpr=li69)**

## The universal skeleton

Every two-pointer solution, regardless of sub-pattern, has the same five parts. If you can name all five in a given problem, you have the template:

1. **Initialization** – set pointer positions by strategy (both ends, both at the start, one ahead).
2. **Invariant** – the condition that stays true and tells you how to move.
3. **Movement rules** – deterministic advancement, never random.
4. **Termination** – pointers meet, cross, or hit the end.
5. **Update** – record the answer when the condition is satisfied.

Here is the skeleton for the converging (opposite-pointer) case:

python
def two_pointer_template(seq, target):
    left, right = 0, len(seq) - 1   # 1. initialization
    result = None
    while left < right:             # 4. termination: stop when left >= right
        s = seq[left] + seq[right]
        if s == target:
            result = (left, right)  # 5. update
            return result
        if s < target:
            left += 1               # 3. movement, driven by the invariant
        else:
            right -= 1
    return result


The invariant for this form: **the valid solution space always lies between left and right.** Every pointer move is an elimination step that provably discards no valid candidate. That word "provably" matters, and we'll come back to the proof.

## Sub-pattern 1: Opposite pointers (two ends)

Use when the array is sorted and you need a pair with a target property, or the problem is symmetric (palindromes), or you're maximizing/minimizing a function of two positions.

The classic Two Sum on a sorted array:

python
def pair_with_target(arr, target):
    left, right = 0, len(arr) - 1
    while left < right:
        s = arr[left] + arr[right]
        if s == target:
            return True
        if s < target:
            left += 1   # arr[left] is too small for every remaining right
        else:
            right -= 1  # arr[right] is too big for every remaining left
    return False


Time is O(n): the loop runs at most n times, and each iteration moves one pointer or exits. Space is O(1). Brute force over all pairs is O(n²), so this is the whole point of the technique.

Representative problems: LC 167 (Two Sum II), LC 125 (Valid Palindrome), LC 680 (Valid Palindrome II, allow skipping one character), LC 11 (Container With Most Water, maximize `min(height[l], height[r]) * (r - l)`), LC 16 (3Sum Closest, track the closest sum instead of an exact match), and LC 42 (Trapping Rain Water, two pointers from both ends while tracking max heights).

## Sub-pattern 2: Same-direction writer

Use when you need to modify an array in place: remove duplicates, move zeros, filter elements. One pointer reads, one writes.

The invariant: **`arr[0:write]` already contains the valid, processed elements.** The pattern is stable, meaning kept elements keep their relative order, and it runs in O(n) time and O(1) space.

python
def remove_duplicates(nums):
    write = 0
    for read in range(1, len(nums)):
        if nums[read] != nums[write]:
            write += 1
            nums[write] = nums[read]
    return write + 1   # LC 26: count of unique elements


The fast runner does the scanning; the slow runner only advances when it sees something worth keeping. If a problem says "in-place" and "keep order," this is almost always the pattern.

## Sub-pattern 3: Fast–slow pointers

Use for cycle detection and midpoints, mostly on linked lists but also on implicit sequences.

The invariant: **if a cycle exists, the fast pointer eventually catches the slow one inside the cycle.** Termination is either fast hitting null (no cycle) or fast equaling slow (cycle).

python
def has_cycle(head):
    slow, fast = head, head
    while fast and fast.next:
        slow = slow.next
        fast = fast.next.next
        if slow is fast:
            return True
    return False   # LC 141


Two phases matter in interviews. Phase 1 detects the cycle. Phase 2 (Floyd's algorithm) finds where it starts: reset one pointer to the head and move both one step at a time until they meet again. LC 141 needs only phase 1; LC 142 needs both.

Other problems in this family: LC 876 (Middle of the Linked List, when fast reaches the end, slow sits at the middle), LC 202 (Happy Number, a cycle in an implicit sequence), and LC 287 (Find the Duplicate Number, cycle detection applied to the value sequence). A variant where fast moves a head start first solves LC 19 (Remove Nth Node From End): fast advances n steps, then both pointers walk together.

## Sub-pattern 4: Sliding window

Same direction, but the two pointers bound a contiguous window that grows and shrinks. This is the highest-traffic template of the family and the easiest to get wrong, so here is the full structure.

Three pieces of state:

- `counter`: a hashmap (`Counter` or `defaultdict`) recording the current window state.
- `count`: a condition checker, updated on key changes, that drives the inner loop.
- `res`: the answer, an int for max/min problems or a list for "all indices" problems.

python
def sliding_window(s):
    counter = Counter()
    start, end = 0, 0
    count = 0
    res = 0
    while end < len(s):
        # add s[end] to the window, update counter and count
        end += 1
        while count > 0:            # window is invalid
            # finding a MINIMUM: update res here
            # shrink from the left, update counter and count
            start += 1
        # finding a MAXIMUM: update res here
    return res


The rule people miss: **when finding a minimum, update `res` at the start of the inner loop; when finding a maximum, update it at the end of the outer loop.** Get this backwards and your answer is off by one window position.

For LC 76 (Minimum Window Substring), `count` starts at `len(t)` and `res` stores `[length, start_index]`; the update inside the inner loop captures the window right as it becomes valid. For LC 3 (Longest Substring Without Repeating Characters), it's a maximum problem, so the update is `res = max(res, end - start)` after the window is valid again.

## Sub-pattern 5: Dedup + sorted enumeration (the 3Sum family)

This one layers an outer loop on top of opposite pointers, with a skip step to avoid duplicate tuples. It handles 3Sum in O(n²) and 4Sum in O(n³); the general k-Sum cost is O(n^(k-1)), with O(1) extra space beyond sorting and output.

The key insight about sorting: since you're trying to beat O(n³), you can afford O(n log n) sorting for free. And sorting pays twice: it enables deterministic pointer movement **and** it makes duplicate skipping trivial.

python
def three_sum(nums):
    nums.sort()
    res = []
    for i in range(len(nums) - 2):
        if i > 0 and nums[i] == nums[i - 1]:
            continue                    # skip duplicate anchors
        j, k = i + 1, len(nums) - 1
        while j < k:
            s = nums[i] + nums[j] + nums[k]
            if s < 0:
                j += 1                  # need a bigger sum
            elif s > 0:
                k -= 1                  # need a smaller sum
            else:
                res.append([nums[i], nums[j], nums[k]])
                j += 1; k -= 1
                while j < k and nums[j] == nums[j - 1]:
                    j += 1              # skip duplicate second elements
    return res


Walk it through on `[-1, 2, 1, 2, -1, -3]`. Sorted: `[-3, -1, -1, 1, 2, 2]`. Fix i = 0 (-3), j = 1, k = 5. Sum is -2, too small, move j. Sum still -2, move j again. Now -3 + 1 + 2 = 0: record `[-3, 1, 2]`, move both pointers inward, skip duplicates. Repeat for i = 1, which yields `[-1, -1, 2]` among the results.

For 4Sum, add a pruning check inside the outer loops: if `nums[i] + nums[n-2] + nums[n-1] < target`, even the largest possible sum for this anchor is too small, so `continue`.

## Sub-pattern 6: Merge (and a note on partitioning)

Merging two sorted sequences uses one pointer per sequence plus a write pointer, with the invariant that **each step outputs the smallest unprocessed element**. Every element is compared at most once, so it's O(m + n).

python
def merge_sorted(a, b):
    i = j = 0
    out = []
    while i < len(a) and j < len(b):
        if a[i] <= b[j]:
            out.append(a[i]); i += 1
        else:
            out.append(b[j]); j += 1
    out.extend(a[i:]); out.extend(b[j:])
    return out


Representative problems: LC 21 (Merge Two Sorted Lists), LC 88 (Merge Sorted Array, which merges in place by writing from the tail so you never overwrite unread elements), and LC 977 (Squares of a Sorted Array, squares then merge from both ends).

Partitioning (Dutch National Flag) is a cousin: multiple pointers split the array by property. LC 75 (Sort Colors) is the canonical three-way version; LC 905 and 922 are two-way even/odd partitions; LC 215 (Kth Largest) uses partitioning inside quickselect.

## Why opposite pointers never skips a valid pair

Templates are cheap to copy; the part most writeups skip is the correctness argument. Here it is for the two-sum case.

Case 1: you do `left += 1` because `arr[left] + arr[right] < target`. Could some valid pair involve this `arr[left]`? Pairing it with anything before `arr[right]` gives an even smaller sum, so no. Pairing it with anything after `arr[right]`? You only moved `right` leftward earlier because `arr[right]` was too large, meaning the current `arr[left]` already can't pair with those elements. So dropping `arr[left]` is safe.

Case 2: `right -= 1` when the sum is too big, by symmetric reasoning. Each move eliminates an element only after proving it can't participate in any valid pair. That's why the O(n) scan matches the O(n²) brute force exactly.

## Which template does a new problem need?

Run this check:


Is the array sorted (or can it be sorted cheaply)?
├── No → Is it a linked-list cycle / sequence convergence problem?
│        ├── Yes → Fast–Slow Pointers
│        └── No  → Probably a hash map, not two pointers
└── Yes → What is the goal?
          ├── Find a pair with a target property → Opposite Pointers
          ├── Remove/deduplicate in place        → Same-Direction (Writer)
          ├── Partition by a property            → Dutch Flag
          ├── Find all unique tuples             → Dedup Enumeration
          └── Merge two sequences                → Merge Pattern


Signals in the problem statement that point here: sorted input, asks about pairs/subarrays/ranges rather than single elements, in-place modification required, cycle detection, or merging sorted sequences. If none apply, the answer is usually a hash map, and forcing two pointers is a common interview mistake.

## Complexity at a glance

| Pattern | Initialization | Termination | Time | Space | Main use |
| --- | --- | --- | --- | --- | --- |
| Opposite | `0, n-1` | `left >= right` | O(n) | O(1) | Sorted array pairs |
| Same-direction | `0, 0` | read reaches end | O(n) | O(1) | In-place modification |
| Fast–Slow | `head, head` | meet or null | O(n) | O(1) | Cycle detection |
| Partitioning | `0, 0, n-1` | `mid > high` | O(n) | O(1) | Dutch flag, quickselect |
| Dedup enumeration | `i, i+1, n-1` | all i processed | O(n²) | O(1)* | 3Sum, 4Sum |
| Merge | `0, 0` | both exhausted | O(m+n) | O(1) | Merging sorted sequences |

*excluding sorting and output. Sliding window sits with same-direction at O(n) per pass since each pointer only moves forward.

## LeetCode problem map

| Pattern | Problems |
| --- | --- |
| Opposite | LC 11, 15, 16, 42, 125, 167, 680 |
| Fast–Slow | LC 141, 142, 202, 287, 876 |
| Partitioning | LC 75, 215, 905, 922 |
| Merge | LC 21, 88, 977 |
| Sliding window | LC 76, LC 3, LC 30, plus most "substring search" problems |

## FAQ

**Why does 3Sum sort the array first?**
Two reasons, and sorting costs nothing because you're beating O(n³) anyway. First, an sorted array lets you move pointers *deterministically*: when the sum is too small you know incrementing j raises it, when too big decrementing k lowers it. Unsorted, you'd need to check every combination. Second, sorting puts duplicates adjacent so a one-line skip removes duplicate triplets.

**What's the difference between sliding window and opposite pointers?**
Both are two pointers, but sliding window is same-direction: both pointers advance forward and the region between them is a contiguous window whose validity you maintain. Opposite pointers converge and each move *eliminates* candidates. Window problems ask "best subarray/substring satisfying X"; opposite-pointer problems ask "best pair among candidates."

**Does the fast pointer always move exactly 2× the slow one?**
For cycle detection, yes, that's what guarantees a catch-up inside the loop. But the general fast–slow pattern allows the fast runner to grow each iteration while the slow runner advances only under a condition, like the writer pattern above. Adjust speeds to the problem.

## If you want these patterns turned into a study path

Knowing six templates is one thing; recognizing which applies under an unfamiliar story is the actual interview skill. AlgoMonster structures its prep around exactly that: pattern flowcharts that lead into problems, with templates for each pattern. On its current pricing page (checked against third-party reviews from October 2026), the plans look like this:

| Plan | Price | Billing | What's included | Link |
| --- | --- | --- | --- | --- |
| Free | $0 | — | Flowcharts free; templates section, company-specific OAs, and most lessons locked | ** [Try the free plan](https://algo.monster?fpr=li69)** |
| Pro Annual | $99 shown at 50% off | Yearly, **no monthly plan** | Core Patterns, Company Question Banks, AI Coding Interviews, Low-Level Design, Foundation, LLM Fundamentals, Agentic Workflows | ** [Get Pro Annual](https://algo.monster/subscribe?fpr=li69)** |
| Pro Lifetime | Price has moved with sales (a March 2026 review listed $459) | One-time | Everything in Annual plus lifetime updates | ** [Get Pro Lifetime](https://algo.monster/subscribe?fpr=li69)** |

Three billing details worth knowing before you pay. There is no monthly option, so full access means paying for at least a year up front. The discount is shown as a limited-time offer with no published end date, and prices have shifted between the site's own pages ($99 vs $119 for annual) and across reviews, so treat any price you see as that day's price. And the terms page had no refund or cancellation section when checked in October 2026; on AlgoMonster's own forum, one user reported that cancelling stopped only the next billing period, and refund requests emailed to support got a positive result for one user and no reply for another. If you buy the annual plan, set a renewal reminder before the date. Partner courses like Quant Interview Prep are sold separately either way.

## How to choose, by situation

- **You just want to internalize the six templates above.** Practice them against the problem map and skip paid prep entirely; the free plans everywhere, including AlgoMonster's, will let you test pattern fluency.
- **You have an interview in weeks and want pattern recognition drilled with company-specific question banks.** Pro Annual at $99 is the plan most people need; lifetime only wins if you expect to revisit interviews across years. A quick sanity check before paying: **👉 [see the current Pro pricing](https://algo.monster/subscribe?fpr=li69)**
- **You're mid-career and will interview periodically.** Lifetime, if the current price beats roughly three years of annual renewals, and confirm the coaching-session benefit is still attached before you click buy.

One last reminder either way: two pointers is a pattern family, not a single recipe. Being able to say the invariant out loud for whichever sub-pattern you pick is what converts a memorized template into an answer in the interview.
