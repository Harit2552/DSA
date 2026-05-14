# Z Algorithm

## 🏆 Popularity

**Very popular in competitive programming!**

## 💡 Main Idea

Create a **Z-array** that efficiently computes pattern occurrences.

## 🔑 Z-Array Concept

**Z[i]** = Length of the longest substring starting from index `i` which matches the prefix of the string.

### Key Trick

Combine: `pattern + "$" + text`

#### Example

```
pattern = PAT
text = TEXT

Combined string: PAT$TEXT
```

Now compute the Z-array for this combined string.

**Whenever: `Z[i] == pattern_length` → Pattern found!**

## 💪 Why It's Powerful

✓ **Linear time matching** - O(n + m)
✓ Very elegant for competitive programming
✓ Prefix matching information pre-computed
✓ Single pass algorithm

## 📊 Z Algorithm Example

String: `aabxaabxcaabxaabxay`

The Z-array stores prefix match lengths at each position.

## ⏱️ Time Complexity

**O(n + m)** - Linear and very efficient!

## 🌍 Applications

- Competitive programming (CP)
- Prefix matching problems
- String analysis
- Pattern occurrence problems
- Substring search

## 📹 Video Resources

- [Z Algorithm by Tushar Roy](https://www.youtube.com/watch?v=V5-7GzOfADQ)
- [Z Algorithm - GeeksforGeeks Article](https://www.geeksforgeeks.org/z-algorithm-linear-time-pattern-matching-algorithm/)
- [GFG Practice Problem](https://practice.geeksforgeeks.org/problems/z-algorithm0688/1)
- [Search Pattern Using Z Algorithm](https://www.youtube.com/watch?v=V5-7GzOfADQ)