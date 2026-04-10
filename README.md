# Scramble-String-LeetCode
"C implementation of LeetCode #87: Scramble String using 3D Interval Dynamic Programming. Optimized for time and space to handle complex recursive string partitioning." 

# 🧩 LeetCode 87: Scramble String (C Solution)

A robust and efficient solution to the **Scramble String** problem on [LeetCode](https://leetcode.com/problems/scramble-string/), implemented in pure C using iterative **Dynamic Programming**.

## 📖 Problem Description
We can scramble a string `s` to get a string `t` by recursively splitting it into two non-empty substrings and optionally swapping them. Given two strings `s1` and `s2`, the goal is to determine if `s2` is a scrambled version of `s1`.

### Example
- **Input:** `s1 = "great"`, `s2 = "rgeat"`
- **Output:** `true`
- **Explanation:** One path is `"great" -> "gr/eat" -> "rg/eat" -> "r/g/eat"`, which results in `"rgeat"`.

## 🛠️ Technical Approach
This solution uses **3D Interval DP** to avoid the overhead of recursive memoization and string hashing in C.

- **State:** `dp[len][i][j]` stores whether `s1[i...i+len-1]` is a scramble of `s2[j...j+len-1]`.
- **Transitions:** For every split point `k`, we check two scenarios:
  1. **No Swap:** `dp[k][i][j]` AND `dp[len-k][i+k][j+k]`
  2. **Swap:** `dp[k][i][j+len-k]` AND `dp[len-k][i+k][j]`
- **Efficiency:** The iterative approach ensures all subproblems are solved exactly once.

## 📊 Complexity Analysis
- **Time Complexity:** $O(n^4)$ — Four nested loops: length, two starting positions, and one split point.
- **Space Complexity:** $O(n^3)$ — A 3D boolean table of size `n * n * n`.

## 🚀 How to Run
1.  Save the code as `scramble_string.c`.
2.  Compile using `gcc`:
    ```bash
    gcc -O3 scramble_string.c -o scramble
    ```
3.  Run the executable:
    ```bash
    ./scramble
    ```

---

