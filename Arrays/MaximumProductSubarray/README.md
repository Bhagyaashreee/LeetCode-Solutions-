# 152. Maximum Product Subarray

## Problem

Given an integer array `nums`, find a contiguous non-empty subarray within the array that has the largest product, and return the product.

A **subarray** is a contiguous part of an array.

### Example 1

Input:
`nums = [2, 3, -2, 4]`

Output:
`6`

Explanation:
`[2, 3]` has the largest product `6`.

### Example 2

Input:
`nums = [-2, 0, -1]`

Output:
`0`

Explanation:
The result cannot be `2`, because `[-2, -1]` is not a contiguous subarray.

---

## Logic

Unlike the Maximum Subarray Sum problem, multiplying numbers can suddenly flip signs when negative numbers appear.

### Why we maintain both maximum and minimum products

- A **negative number** multiplied by a **negative product** becomes **positive** and can become the new maximum product.
- A **negative number** multiplied by a **positive product** becomes **negative** and can become the new minimum product.
- Zero (`0`) resets the running product, so starting fresh from `current` may also give a better result.

To handle this, we track three variables:

- `maxProduct` → the largest product of a subarray ending at the current index.
- `minProduct` → the smallest (most negative) product of a subarray ending at the current index.
- `result` → the overall maximum product found across the entire array.

At each index `i` (starting from `1`):
1. Store the new candidate maximum in a temporary variable `temp` before updating `maxProduct`, because `minProduct` still needs the previous `maxProduct` value.
2. Compute `temp = Math.max(current, Math.max(current * maxProduct, current * minProduct))`.
3. Compute `minProduct = Math.min(current, Math.min(current * maxProduct, current * minProduct))`.
4. Update `maxProduct = temp`.
5. Update `result = Math.max(result, maxProduct)`.

---

## Flow

Start
↓
Read the `nums` array
↓
Set `maxProduct = nums[0]`, `minProduct = nums[0]`, `result = nums[0]`
↓
Traverse from `i = 1` to `nums.length - 1`
↓
Let `current = nums[i]`
↓
Compute `temp = max(current, current * maxProduct, current * minProduct)`
↓
Compute `minProduct = min(current, current * maxProduct, current * minProduct)`
↓
Set `maxProduct = temp`
↓
Update `result = max(result, maxProduct)`
↓
Are there more elements?
├── Yes → Continue loop
└── No → Return `result`
↓
End

---

## Algorithm

1. Initialize `maxProduct = nums[0]`, `minProduct = nums[0]`, and `result = nums[0]`.
2. Loop `i` from `1` to `nums.length - 1`:
   - Set `current = nums[i]`.
   - Compute `temp = Math.max(current, Math.max(current * maxProduct, current * minProduct))`.
   - Update `minProduct = Math.min(current, Math.min(current * maxProduct, current * minProduct))`.
   - Set `maxProduct = temp`.
   - Update `result = Math.max(result, maxProduct)`.
3. After the loop finishes, return `result`.

---

## Dry Run

### Input

`nums = [2, 3, -2, 4]`

Initially:
`maxProduct = 2`, `minProduct = 2`, `result = 2`

| i | current | current * maxProduct | current * minProduct | temp (new maxProduct) | new minProduct | result |
|---|---------|----------------------|----------------------|-----------------------|----------------|--------|
| 1 | 3 | 3 × 2 = 6 | 3 × 2 = 6 | max(3, 6, 6) = 6 | min(3, 6, 6) = 3 | max(2, 6) = 6 |
| 2 | -2 | -2 × 6 = -12 | -2 × 3 = -6 | max(-2, -12, -6) = -2 | min(-2, -12, -6) = -12 | max(6, -2) = 6 |
| 3 | 4 | 4 × (-2) = -8 | 4 × (-12) = -48 | max(4, -8, -48) = 4 | min(4, -8, -48) = -48 | max(6, 4) = 6 |

### Explanation

- Start with `maxProduct = 2`, `minProduct = 2`, `result = 2`.
- `i = 1`, `current = 3` → extending `[2]` gives `6`, so `maxProduct = 6`, `minProduct = 3`, `result = 6`.
- `i = 2`, `current = -2` → starting at `-2` is better than `-12` or `-6`, so `maxProduct = -2`; the smallest product is `-12`, so `minProduct = -12`; `result` stays `6`.
- `i = 3`, `current = 4` → starting at `4` gives `4`, so `maxProduct = 4`, `minProduct = -48`; `result` stays `6`.

Therefore:

**Maximum Product = 6**

The contiguous subarray with the largest product is `[2, 3]`.

---

## Time Complexity

**O(n)**

We traverse the array once, performing constant-time operations at each element.

---

## Space Complexity

**O(1)**

Only a fixed number of variables (`maxProduct`, `minProduct`, `result`, `current`, `temp`, `i`) are used regardless of input size.
