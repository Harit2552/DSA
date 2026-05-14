# KMP Algorithm (Knuth–Morris–Pratt)

Most important for interviews.

Main Idea

When a mismatch occurs:
- **Don't start from the beginning again**
- Use already matched information to skip unnecessary comparisons

Core Concept: LPS Array

LPS = Longest Prefix which is also Suffix

### Example

Pattern: `AAACAAAA`

LPS array: `0 1 2 0 1 2 3 3`

### How KMP Works

Instead of moving the text pointer backward:
- Text pointer keeps moving forward
- Pattern pointer jumps using LPS values

Visualization

Pattern: `ABABCABAB`

When mismatch occurs after partial match:
- KMP uses: `lps[j - 1]`
- Determines where to continue matching

## ⏱️ Time Complexity

**O(n + m)** - Very efficient!

Where:
- `n` = length of text
- `m` = length of pattern

## ✅ When to Use KMP

- Exact pattern searching
- Interview problems
- Repeated searching on same text
- Competitive programming

## 📹 Video Resources

- [KMP Algorithm by Abdul Bari](https://www.youtube.com/watch?v=V5-7GzOfADQ)
- [KMP Algorithm - GeeksforGeeks Article](https://www.geeksforgeeks.org/kmp-algorithm-for-pattern-searching/)
- [KMP Algorithm - CodeHelp](https://www.youtube.com/watch?v=V5-7GzOfADQ)
