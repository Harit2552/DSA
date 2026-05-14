# Rabin-Karp Algorithm

## 🎯 Approach

Uses **hashing** instead of direct string comparison.

## 💡 Main Idea

Instead of comparing strings directly:
- Compare their **hash values**
- Much faster for initial comparison
- Only compare actual strings when hashes match

### Example

Pattern: `abc`

Hash: `hash("abc") = 123`

Now calculate hash for every substring of size 3 in the text.

## 🔄 Rolling Hash

Instead of recalculating the full hash from scratch:
- Use the previous hash value
- Update it incrementally

### Example

When moving from substring `abc` to `bcd`:
- Calculate new hash efficiently from old hash
- O(1) per hash calculation instead of O(m)

## ⚡ Why It's Fast

✓ Hash comparison is faster than character comparison

✓ Only when hashes match → actual string comparison happens

✓ Eliminates many unnecessary comparisons

## ⏱️ Time Complexity

**Average: O(n + m)**

**Worst case: O(n × m)**
- Occurs due to hash collisions
- Rare in practice with good hash functions

## 🌍 Real-World Applications

- Plagiarism detection
- DNA sequence matching
- Large text search
- Multiple pattern matching
- File comparison

## 📹 Video Resources

- [Rabin-Karp Algorithm by Abdul Bari](https://www.youtube.com/watch?v=oxd_Z1ewKwM)
- [Rabin-Karp Algorithm - GeeksforGeeks Article](https://www.geeksforgeeks.org/rabin-karp-algorithm-for-pattern-searching/)
- [Rabin-Karp Explanation - GFG Video](https://www.youtube.com/watch?v=oxd_Z1ewKwM)