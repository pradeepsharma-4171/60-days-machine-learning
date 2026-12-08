# Two Sum – LeetCode 1

**Difficulty:** Easy  
**Topic:** Array, HashMap

### Problem Statement
Given an array of integers `nums` and an integer `target`, return the indices of the two numbers such that their sum is equal to the target.

- Each input has exactly one solution.
- You cannot use the same element twice.
- You can return the answer in any order.

### Example

**Input:**
```java
nums = [2, 7, 11, 15]
target = 9
```

**Output:**
```java
[0, 1]
```

**Explanation:**

The sum of `nums[0] + nums[1]` is `2 + 7 = 9`, which equals the target.

### Approach: HashMap

1. Create a HashMap to store array elements and their indices.
2. Traverse the array using a loop.
3. For every element, calculate its complement:

   `complement = target - nums[i]`

4. Check whether the complement already exists in the HashMap.
5. If it exists, return the current index and the stored index.
6. Otherwise, store the current element and its index in the HashMap.

### Java Code

```java
import java.util.*;

class Solution {
    public int[] twoSum(int[] nums, int target) {
        HashMap<Integer, Integer> map = new HashMap<>();

        for (int i = 0; i < nums.length; i++) {
            int complement = target - nums[i];

            if (map.containsKey(complement)) {
                return new int[]{map.get(complement), i};
            }

            map.put(nums[i], i);
        }

        return new int[]{};
    }
}
```

### Complexity Analysis

- **Time Complexity:** O(n) – We traverse the array only once, and HashMap operations take O(1) average time.
- **Space Complexity:** O(n) – In the worst case, we store all array elements in the HashMap.

### Key Learning
- Understanding HashMap and key-value pairs.
- Using complement logic to optimize searching.
- Reducing time complexity from O(n²) to O(n).




# Contains Duplicate – LeetCode 217

**Difficulty:** Easy  
**Topic:** Array, HashSet, Sorting

### Problem Statement
Given an integer array `nums`, return `true` if any value appears at least twice in the array, and return `false` if every element is distinct.

### Example 1

**Input:**
```java
nums = [1, 2, 3, 1]
```

**Output:**
```java
true
```

**Explanation:**

The element `1` appears twice in the array, so the output is `true`.

### Example 2

**Input:**
```java
nums = [1, 2, 3, 4]
```

**Output:**
```java
false
```

**Explanation:**

Every element appears only once, so the output is `false`.

### Approach: HashSet

1. Create an empty HashSet to store unique elements.
2. Traverse the array using a loop.
3. For every element, check whether it already exists in the HashSet.
4. If the element already exists, return `true` because a duplicate is found.
5. Otherwise, add the element to the HashSet.
6. If the loop completes without finding duplicates, return `false`.

### Java Code

```java
import java.util.*;

class Solution {
    public boolean containsDuplicate(int[] nums) {
        HashSet<Integer> set = new HashSet<>();

        for (int num : nums) {
            if (set.contains(num)) {
                return true;
            }

            set.add(num);
        }

        return false;
    }
}
```

### Complexity Analysis

- **Time Complexity:** O(n) – We traverse the array once, and HashSet operations take O(1) average time.
- **Space Complexity:** O(n) – In the worst case, all elements are unique and stored in the HashSet.

### Key Learning
- Understanding HashSet and how it stores unique elements.
- Identifying duplicate values efficiently.
- Using HashSet to optimize searching from O(n²) to O(n).
