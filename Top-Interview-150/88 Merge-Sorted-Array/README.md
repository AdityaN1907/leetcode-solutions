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



## Why is the condition nums1[i] > nums2[j] and not >=?

When both elements are equal:

nums1[i] = 2
nums2[j] = 2

The condition 2 > 2 is false, so the else block executes and the element from nums2 is copied.

This is completely correct because both values are identical. Choosing either one first gives the same final sorted array.

Using > or >= both produce a correct answer; the only difference is which equal element gets copied first.


## Why does the loop stop when j becomes -1?

The loop condition is:

while (j >= 0)

As soon as all elements of nums2 are placed, the loop ends.

Any remaining elements of nums1 are already in their correct positions because they were never overwritten—they are already smaller than or equal to the elements placed after them.

Hence, there is no need to copy the remaining elements of nums1.

## Example (Equal Elements)
nums1 = [1,2,0]
nums2 = [2]

i = 1
j = 0
k = 2

Comparison:

2 > 2 ?  → False

So,

nums1[2] = 2   (copy from nums2)

nums1 becomes:

[1,2,2]

j = -1

The loop stops because j < 0.

Notice that the original 2 in nums1 is already at the correct position (index 1), so nothing else needs to be done.
