# Maximum Subarray – LeetCode 53

**Difficulty:** Medium  
**Topic:** Array, Dynamic Programming, Kadane's Algorithm

### Problem Statement

Given an integer array `nums`, find the subarray with the largest sum and return its sum.

A subarray is a contiguous, non-empty sequence of elements within an array.

### Example 1

**Input:**
```java
nums = [-2, 1, -3, 4, -1, 2, 1, -5, 4]
```

**Output:**
```java
6
```

**Explanation:**

The subarray `[4, -1, 2, 1]` has the maximum sum.

`4 + (-1) + 2 + 1 = 6`

### Example 2

**Input:**
```java
nums = [1]
```

**Output:**
```java
1
```

**Explanation:**

The only possible subarray is `[1]`, so the maximum sum is 1.

### Approach: Kadane's Algorithm

Kadane's Algorithm is an efficient approach to finding the maximum sum of a contiguous subarray.

**Steps:**

1. Initialize two variables:
   - `currentSum = nums[0]`
   - `maxSum = nums[0]`

2. Traverse the array starting from the second element.

3. At every index, decide whether to:
   - Start a new subarray from the current element.
   - Extend the previous subarray by adding the current element.

4. Update `currentSum` using:

   `currentSum = Math.max(nums[i], currentSum + nums[i]);`

5. Update `maxSum` whenever a larger sum is found.

6. Return `maxSum` after completing the traversal.

### Java Code

```java
class Solution {
    public int maxSubArray(int[] nums) {

        int currentSum = nums[0];
        int maxSum = nums[0];

        for (int i = 1; i < nums.length; i++) {

            currentSum = Math.max(
                nums[i],
                currentSum + nums[i]
            );

            maxSum = Math.max(maxSum, currentSum);
        }

        return maxSum;
    }
}
```

### Complexity Analysis

- **Time Complexity:** O(n) – We traverse the array only once.
- **Space Complexity:** O(1) – We use only two additional variables.

### Key Learning

- Understanding Kadane's Algorithm.
- Applying Dynamic Programming concepts.
- Finding the maximum sum of a contiguous subarray.
- Optimizing the brute-force approach to O(n) time complexity.

### Important Observation

At every index, we decide whether extending the previous subarray is beneficial or whether starting a new subarray gives a better sum.

This is the main idea behind Kadane's Algorithm.



# Valid Anagram – LeetCode 242

**Difficulty:** Easy  
**Topic:** String, HashMap, Sorting

### Problem Statement

Given two strings `s` and `t`, return `true` if `t` is an anagram of `s`, and `false` otherwise.

An anagram is a word or string formed by rearranging the characters of another word or string, using exactly the same characters with the same frequency.

### Example 1

**Input:**
```java
s = "anagram"
t = "nagaram"
```

**Output:**
```java
true
```

**Explanation:**

Both strings contain exactly the same characters with the same frequency, but in a different order.

### Example 2

**Input:**
```java
s = "rat"
t = "car"
```

**Output:**
```java
false
```

**Explanation:**

The strings contain different characters. String `s` contains `t`, while string `t` contains `c`.

Therefore, they are not anagrams.

### Approach: Character Frequency Array

We can solve this problem efficiently using an integer array to count the frequency of each character.

**Steps:**

1. First, check whether both strings have the same length. If not, return `false`.

2. Create an integer array of size 26 to store the frequency of lowercase English letters.

3. Traverse string `s` and increment the frequency of each character.

4. Traverse string `t` and decrement the frequency of each character.

5. If both strings are anagrams, every character's final frequency should be zero.

6. If any frequency is not zero, return `false`. Otherwise, return `true`.

### Java Code

```java
class Solution {
    public boolean isAnagram(String s, String t) {

        if (s.length() != t.length()) {
            return false;
        }

        int[] count = new int[26];

        for (int i = 0; i < s.length(); i++) {
            count[s.charAt(i) - 'a']++;
            count[t.charAt(i) - 'a']--;
        }

        for (int num : count) {
            if (num != 0) {
                return false;
            }
        }

        return true;
    }
}
```

### Complexity Analysis

- **Time Complexity:** O(n) – We traverse both strings and the frequency array. Since the frequency array has a fixed size of 26, the overall complexity is O(n).
- **Space Complexity:** O(1) – We use a fixed-size array of 26 elements.

### Key Learning

- Understanding character frequency counting.
- Working with strings and character arrays.
- Using ASCII values to map characters to array indices.
- Comparing two strings efficiently without sorting.
- Optimizing the solution to O(n) time complexity.

### Important Observation

The expression:

` s.charAt(i) - 'a' `

converts a lowercase English character into an array index between 0 and 25.

For example:
- `'a' - 'a' = 0`
- `'b' - 'a' = 1`
- `'z' - 'a' = 25`

By incrementing frequencies for the first string and decrementing them for the second string, we can determine whether both strings contain exactly the same characters.
