# Maximum Subarray

## Problem

Given an integer array `nums`, find the contiguous subarray (containing at least one number) which has the largest sum and return its sum.

A **subarray** is a contiguous part of an array.

### Example

Input:
`nums = [-2, 1, -3, 4, -1, 2, 1, -5, 4]`

Output:
`6`

Explanation:
The subarray `[4, -1, 2, 1]` has the largest sum `6`.

---

## Logic

We can solve this problem efficiently using **Kadane's Algorithm**.

The core idea is to decide at each element whether it is better to:
- **Extend** the existing subarray by adding the current element (`currentSum + nums[i]`), or
- **Start a new subarray** at the current element (`nums[i]`), if the previous running sum makes the total smaller than `nums[i]` itself (i.e., when `currentSum` is negative).

We maintain two variables:

- `currentSum` → stores the maximum subarray sum ending at the current index.
- `maxSum` → stores the overall maximum subarray sum found so far.

At each index `i` from `1` to `nums.length - 1`:
1. Update `currentSum = Math.max(nums[i], currentSum + nums[i])`.
2. Update `maxSum = Math.max(maxSum, currentSum)`.

Initializing both `currentSum` and `maxSum` to `nums[0]` ensures the algorithm also works correctly when all numbers in the array are negative.

---

## Flow

Start
↓
Read the `nums` array
↓
Set `currentSum = nums[0]` and `maxSum = nums[0]`
↓
Traverse from `i = 1` to `nums.length - 1`
↓
Update `currentSum = Math.max(nums[i], currentSum + nums[i])`
↓
Is `currentSum > maxSum`?
├── Yes → Update `maxSum = currentSum`
└── No → Keep `maxSum`
↓
Are there more elements?
├── Yes → Continue loop
└── No → Return `maxSum`
↓
End

---

## Algorithm

1. Initialize `currentSum = nums[0]` and `maxSum = nums[0]`.
2. Traverse the `nums` array starting from index `i = 1` to `nums.length - 1`.
3. For each element `nums[i]`:
   - Compute `currentSum = Math.max(nums[i], currentSum + nums[i])`.
   - Update `maxSum = Math.max(maxSum, currentSum)`.
4. After the loop finishes, return `maxSum`.

---

## Dry Run

### Input

`nums = [-2, 1, -3, 4, -1, 2, 1, -5, 4]`

Initially:
`currentSum = -2`, `maxSum = -2`

| i | nums[i] | currentSum + nums[i] | currentSum = max(nums[i], currentSum + nums[i]) | maxSum = max(maxSum, currentSum) |
|---|---------|----------------------|-------------------------------------------------|----------------------------------|
| 1 | 1 | -2 + 1 = -1 | 1 | 1 |
| 2 | -3 | 1 + (-3) = -2 | -2 | 1 |
| 3 | 4 | -2 + 4 = 2 | 4 | 4 |
| 4 | -1 | 4 + (-1) = 3 | 3 | 4 |
| 5 | 2 | 3 + 2 = 5 | 5 | 5 |
| 6 | 1 | 5 + 1 = 6 | 6 | 6 |
| 7 | -5 | 6 + (-5) = 1 | 1 | 6 |
| 8 | 4 | 1 + 4 = 5 | 5 | 6 |

### Explanation

- Start with `currentSum = -2`, `maxSum = -2`.
- `i = 1`, `nums[1] = 1` → `1 > -1`, so start new subarray at `1`; `currentSum = 1`, `maxSum = 1`.
- `i = 2`, `nums[2] = -3` → extend `[1, -3]`; `currentSum = -2`, `maxSum` remains `1`.
- `i = 3`, `nums[3] = 4` → `4 > 2`, so start new subarray at `4`; `currentSum = 4`, `maxSum = 4`.
- `i = 4`, `nums[4] = -1` → extend `[4, -1]`; `currentSum = 3`, `maxSum` remains `4`.
- `i = 5`, `nums[5] = 2` → extend `[4, -1, 2]`; `currentSum = 5`, `maxSum = 5`.
- `i = 6`, `nums[6] = 1` → extend `[4, -1, 2, 1]`; `currentSum = 6`, `maxSum = 6`.
- `i = 7`, `nums[7] = -5` → extend `[4, -1, 2, 1, -5]`; `currentSum = 1`, `maxSum` remains `6`.
- `i = 8`, `nums[8] = 4` → extend `[4, -1, 2, 1, -5, 4]`; `currentSum = 5`, `maxSum` remains `6`.

Therefore:

**Maximum Subarray Sum = 6**

The contiguous subarray with the largest sum is `[4, -1, 2, 1]`.

---

## Time Complexity

**O(n)**

We traverse the array only once, performing constant-time work at each element.

---

## Space Complexity

**O(1)**

Only `currentSum`, `maxSum`, and the loop index `i` are used, requiring constant extra space.

