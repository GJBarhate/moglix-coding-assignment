# Longest Valid Parentheses

A highly optimized Java solution to find the length of the longest valid (well-formed) parentheses substring.

## 🚀 Approach: Two-Pass Counter
Instead of using a Stack or Dynamic Programming (which require extra memory), this solution achieves the highest efficiency using two simple counters:
1. **Left-to-Right Scan:** Counts `(` and `)`. Updates the maximum length when they match. Resets the counters if `)` exceeds `(` to discard invalid segments.
2. **Right-to-Left Scan:** Resolves edge cases (like extra `(` brackets) by scanning the string in reverse with the exact same logic.

## 📊 Complexity Analysis
* **Time Complexity:** **O(N)** — We iterate through the string exactly twice, making it strictly linear.
* **Space Complexity:** **O(1)** — Only a few primitive integer variables are used, requiring zero additional memory allocation.

## ⚙️ How to Run

1. Ensure Java is installed on your system.
2. Save the provided code into a file named `LongestValidParentheses.java`.
3. Open your terminal or command prompt and compile the file:
   ```bash
   javac LongestValidParentheses.java