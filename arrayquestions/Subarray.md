# ⚡ Maximum Subarray (Kadane’s Algorithm) in C++

## 🧠 What Is the Maximum Subarray Problem?

The **Maximum Subarray Problem** is about finding the **contiguous subarray** within a one-dimensional array of numbers that has the **largest sum**.

Example:
```
Input:  [-2, 1, -3, 4, -1, 2, 1, -5, 4]
Output:  6
Explanation: The subarray [4, -1, 2, 1] has the largest sum = 6
```

---

## 🎯 Naive Approach (O(n²))

We check all possible subarrays and compute their sums — very slow for large arrays.

```cpp
#include <iostream>
#include <vector>
#include <climits>
using namespace std;

int maxSubArray(vector<int> &arr) {
    int n = arr.size();
    int maxSum = INT_MIN;

    for (int i = 0; i < n; i++) {
        int currSum = 0;
        for (int j = i; j < n; j++) {
            currSum += arr[j];
            maxSum = max(maxSum, currSum);
        }
    }
    return maxSum;
}

int main() {
    vector<int> arr = {-2, 1, -3, 4, -1, 2, 1, -5, 4};
    cout << maxSubArray(arr); // Output: 6
}
```

❌ **Drawback:**  
This approach takes **O(n²)** time due to the nested loops.

---

## 🚀 Kadane’s Algorithm (O(n))

Kadane’s algorithm is an **optimized approach** that solves this in **linear time**.

### 🧩 Idea:
We keep track of:
- **Current Sum (currSum)**: Sum of the current subarray.
- **Max Sum (maxSum)**: The best sum seen so far.

If `currSum` becomes negative, we reset it to zero — because a negative sum would only make future subarrays smaller.

---

### ⚙️ Algorithm Steps:
1. Initialize `maxSum = INT_MIN`, `currSum = 0`
2. Loop through each element:
   - Add the current element to `currSum`
   - Update `maxSum` if `currSum` is greater
   - If `currSum` becomes negative → reset it to `0`
3. Return `maxSum`

---

### 💻 Code Implementation
```cpp
#include <iostream>
#include <vector>
#include <climits>
using namespace std;

int kadane(vector<int> &arr) {
    int maxSum = INT_MIN;
    int currSum = 0;

    for (int num : arr) {
        currSum += num;
        maxSum = max(maxSum, currSum);
        if (currSum < 0)
            currSum = 0;
    }
    return maxSum;
}

int main() {
    vector<int> arr = {-2, 1, -3, 4, -1, 2, 1, -5, 4};
    cout << kadane(arr); // Output: 6
}
```

---

## 🔍 Step-by-Step Dry Run

| Step | num | currSum (after adding) | maxSum | Action |
|------|------|-------------------------|---------|---------|
| 1 | -2 | -2 | -2 | currSum < 0 → reset to 0 |
| 2 | 1 | 1 | 1 | keep |
| 3 | -3 | -2 | 1 | reset to 0 |
| 4 | 4 | 4 | 4 | keep |
| 5 | -1 | 3 | 4 | keep |
| 6 | 2 | 5 | 5 | keep |
| 7 | 1 | 6 | 6 | keep |
| 8 | -5 | 1 | 6 | keep |
| 9 | 4 | 5 | 6 | keep |

✅ Final Answer → `maxSum = 6`

---

## 🧩 To Print the Subarray Itself

To track the actual subarray, keep start and end indices:

```cpp
#include <iostream>
#include <vector>
#include <climits>
using namespace std;

void kadaneSubarray(vector<int> &arr) {
    int maxSum = INT_MIN, currSum = 0;
    int start = 0, end = 0, s = 0;

    for (int i = 0; i < arr.size(); i++) {
        currSum += arr[i];

        if (currSum > maxSum) {
            maxSum = currSum;
            start = s;
            end = i;
        }

        if (currSum < 0) {
            currSum = 0;
            s = i + 1;
        }
    }

    cout << "Max Sum: " << maxSum << endl;
    cout << "Subarray: ";
    for (int i = start; i <= end; i++)
        cout << arr[i] << " ";
}

int main() {
    vector<int> arr = {-2, 1, -3, 4, -1, 2, 1, -5, 4};
    kadaneSubarray(arr);
}
```

Output:
```
Max Sum: 6
Subarray: 4 -1 2 1
```

---

## 🧠 Key Takeaways
- Kadane’s Algorithm → **O(n)** time, **O(1)** space.
- Works only for **contiguous** subarrays.
- If all numbers are negative → choose the **largest single element**.

---

## ⚡ Summary

| Approach | Time Complexity | Space | Logic |
|-----------|----------------|--------|--------|
| Naive | O(n²) | O(1) | Try all subarrays |
| Kadane’s | O(n) | O(1) | Track max sum dynamically |

---

## 💡 Bonus: Handle All Negative Numbers
Modify Kadane slightly to handle all-negative arrays correctly:

```cpp
int kadaneModified(vector<int> &arr) {
    int maxSum = arr[0];
    int currSum = arr[0];

    for (int i = 1; i < arr.size(); i++) {
        currSum = max(arr[i], currSum + arr[i]);
        maxSum = max(maxSum, currSum);
    }
    return maxSum;
}
```

---

## ✅ Final Thoughts
Kadane’s algorithm is one of the most elegant examples of **Dynamic Programming** — it reduces a brute-force problem to a linear scan using simple cumulative logic.
