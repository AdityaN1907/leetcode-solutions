# 01 Merge Sorted Array

Difficulty: Easy

## Approach
- Start from the end of both arrays.
- Compare the largest remaining elements.
- Place the larger element at the end of `nums1`.
- Continue until all elements from `nums2` are merged.

## Time Complexity
O(m + n)

## Space Complexity
O(1)