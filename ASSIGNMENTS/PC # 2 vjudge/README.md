# Competitive Programming Solutions (Java)

A small collection of problem statements with explained Java solutions.

| # | Problem | Technique | Complexity |
|---|---------|-----------|------------|
| A | [Numbers on the Board](#problem-a-numbers-on-the-board) | Math / Observation | O(1) per test |
| B | [Palindrome Maker](#problem-b-palindrome-maker) | Interval DP | O(n³) per test |

## How to run

```bash
javac Main.java
java Main < input.txt
```

Each solution uses the class name `Main` so it can be submitted directly to most online judges.

---

## Problem A: Numbers on the Board

### Problem statement

All integers from `l` to `r` inclusive are written on the board, each exactly once.

A number on the board is **beautiful** if it is equal to the sum of all numbers on the board, including itself. For example, if the board has `-4, -1, 2, 3, 5`, then `5` is beautiful.

You may erase any numbers, but at least one must remain. Find the minimum number of numbers to erase so that at least one beautiful number is on the board. Erasing nothing is allowed if a beautiful number already exists.

**Input**
- The first line contains `t` (1 ≤ t ≤ 10⁴), the number of test cases.
- Each test case has one line with two integers `l` and `r` (−100 ≤ l ≤ r ≤ 100).

**Output**
- For each test case, print the minimum number of numbers to erase.

### Sample

| Input | Output |
|-------|--------|
| `8` | |
| `0 0` | `0` |
| `2 6` | `4` |
| `-5 -3` | `2` |
| `-2 2` | `0` |
| `-2 3` | `0` |
| `-2 5` | `2` |
| `-6 2` | `3` |
| `0 4` | `3` |

### Approach

A number `x` is beautiful when `x` equals the sum of all remaining numbers. That is the same as saying **the other remaining numbers sum to 0**.

So the task becomes: keep one number `x`, plus as many other numbers as possible that sum to `0`. Erase everything else.

**Case 1: all numbers positive (`l > 0`) or all negative (`r < 0`)**

No non-empty set of same-sign numbers can sum to 0, so the "others" set must be empty. Only one number can stay, and the answer is:

```
r - l
```

**Case 2: the range contains 0 (`l ≤ 0 ≤ r`)**

Let `m = min(-l, r)`. Every pair `k` and `-k` for `k = 1..m`, together with `0`, can be kept. That is `2m + 1` numbers and their sum is `0`.

- If `-l ≠ r`, one extra number is left outside the symmetric range (`m+1` or `-(m+1)`). Keep it as the beautiful number, since the rest sums to 0. Kept = `2m + 2`.
- If `-l == r`, there is no extra number. Keep everything, and `0` is the beautiful number. Kept = `2m + 1`.

The answer is `(r - l + 1) - kept`.

The formula matches all eight sample outputs. The upper bound on `kept` is argued informally here rather than formally proven.

### Solution

```java
import java.util.*;
import java.io.*;

public class Main {
    public static void main(String[] args) throws IOException {
        BufferedReader br = new BufferedReader(new InputStreamReader(System.in));
        int t = Integer.parseInt(br.readLine().trim());
        StringBuilder sb = new StringBuilder();
        while (t-- > 0) {
            StringTokenizer st = new StringTokenizer(br.readLine());
            int l = Integer.parseInt(st.nextToken());
            int r = Integer.parseInt(st.nextToken());
            int ans;
            if (l > 0 || r < 0) {
                ans = r - l;
            } else {
                int m = Math.min(-l, r);
                int kept = 2 * m + 1 + ((-l != r) ? 1 : 0);
                ans = (r - l + 1) - kept;
            }
            sb.append(ans).append("\n");
        }
        System.out.print(sb);
    }
}
```

### Complexity

- Time: O(1) per test case, O(t) overall.
- Space: O(1) besides the output buffer.

---

## Problem B: Palindrome Maker

### Problem statement

A machine converts any string into a palindrome by **adding characters** (lowercase `a`-`z`) anywhere in the string, not only at the ends. The machine has two rules:

1. It always adds the **minimum number** of characters.
2. If several palindromes are possible with that minimum, it outputs the **lexicographically smallest** one.

For input `X`, the output is `N Y`, where `N` is the number of added characters and `Y` is the resulting palindrome.

**Input**
- The first line contains `T` (1 ≤ T ≤ 2000).
- Each of the next `T` lines contains a string `S` (1 ≤ |S| ≤ 100).

**Output**
- For each case print `Case i: N Y`.

### Sample

| Input | Output |
|-------|--------|
| `4` | |
| `ab` | `Case 1: 1 aba` |
| `aba` | `Case 2: 0 aba` |
| `abcd` | `Case 3: 3 abcdcba` |
| `bca` | `Case 4: 2 abcba` |

**Explanation**
- `ab`: adding one character gives `bab` or `aba`. Both need 1 insertion, and `aba` is smaller. A palindrome like `aabbaa` is smaller still but needs 4 insertions, so it is rejected because minimum insertions come first.
- `aba` is already a palindrome, so nothing is added.
- `bca` becomes `abcba` by inserting `a` at the front and `b` in the middle-right, so insertion is allowed at any position.

### Approach: interval DP

Let `dp[i][j]` be the best palindrome that contains `s[i..j]` as a subsequence, where "best" means:

1. shortest length, then
2. lexicographically smallest.

**Base cases**
- `i > j`: `dp[i][j] = ""`
- `i == j`: `dp[i][j] = s[i]`

**Transitions** (for `i < j`, with `a = s[i]`, `b = s[j]`)

| Candidate | When | Meaning |
|-----------|------|---------|
| `a + dp[i+1][j-1] + b` | `a == b` | Both ends match, so wrap the inner result |
| `a + dp[i+1][j] + a` | always | Insert a copy of `s[i]` on the right to mirror the left end |
| `b + dp[i][j-1] + b` | always | Insert a copy of `s[j]` on the left to mirror the right end |

Among the candidates, pick the shortest, and break ties by lexicographic order. The wrapper characters are identical for equal-length candidates of the same type, so taking the best inner string gives the best outer string.

The final answer for a string of length `n` is `Y = dp[0][n-1]` and `N = |Y| - n`.

### Solution

```java
import java.util.*;
import java.io.*;

public class Main {
    static String better(String a, String b) {
        if (a == null) return b;
        if (b == null) return a;
        if (a.length() != b.length()) return a.length() < b.length() ? a : b;
        return a.compareTo(b) <= 0 ? a : b;
    }

    public static void main(String[] args) throws IOException {
        BufferedReader br = new BufferedReader(new InputStreamReader(System.in));
        int t = Integer.parseInt(br.readLine().trim());
        StringBuilder sb = new StringBuilder();
        for (int tc = 1; tc <= t; tc++) {
            String s = br.readLine().trim();
            int n = s.length();
            String[][] dp = new String[n + 2][n + 2];
            // dp[i][j] for i > j is the empty string
            for (int i = 0; i <= n + 1; i++)
                for (int j = 0; j < i && j <= n + 1; j++)
                    dp[i][j] = "";
            for (int i = 0; i < n; i++) dp[i][i] = String.valueOf(s.charAt(i));
            for (int len = 2; len <= n; len++) {
                for (int i = 0; i + len - 1 < n; i++) {
                    int j = i + len - 1;
                    char a = s.charAt(i), b = s.charAt(j);
                    String best = null;
                    if (a == b) {
                        String inner = (i + 1 <= j - 1) ? dp[i + 1][j - 1] : "";
                        best = a + inner + b;
                    }
                    String c1 = a + dp[i + 1][j] + a;
                    String c2 = b + dp[i][j - 1] + b;
                    best = better(best, c1);
                    best = better(best, c2);
                    dp[i][j] = best;
                }
            }
            String y = dp[0][n - 1];
            sb.append("Case ").append(tc).append(": ")
              .append(y.length() - n).append(" ").append(y).append("\n");
        }
        System.out.print(sb);
    }
}
```

### Complexity

- States: O(n²), and each stores a string of length up to 2n.
- Time: O(n³) per test case, due to string building and comparison. With n ≤ 100 and T ≤ 2000 this fits the 3 second limit.
- Space: O(n³) in the worst case for the stored strings, well within the memory limit.

---

## Repository structure (suggested)

```
.
├── README.md
├── A-NumbersOnTheBoard/
│   └── Main.java
└── B-PalindromeMaker/
    └── Main.java
```

## License

Free to use for learning purposes.
