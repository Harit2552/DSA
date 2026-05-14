# Comparison Table

## 📊 Algorithm Comparison

| Algorithm | Core Idea | Time Complexity | Space | Best Use Case |
|-----------|-----------|-----------------|-------|---------------|
| **Naive** | Check everywhere | O(n × m) | O(1) | Small inputs, learning |
| **KMP** | LPS array | O(n + m) | O(m) | Interviews, exact matching |
| **Rabin-Karp** | Hashing | Avg O(n + m) | O(1) | Multiple patterns, plagiarism |
| **Z Algorithm** | Z-array | O(n + m) | O(n) | Competitive programming |

## 🎯 Quick Decision Guide

### Choose KMP if:
- You're in an interview
- You need exact pattern matching
- You want a reliable O(n + m) solution

### Choose Rabin-Karp if:
- You need to search multiple patterns
- You're doing plagiarism detection
- Rolling hash benefits your use case

### Choose Z Algorithm if:
- You're in a competitive programming contest
- You need elegant prefix-based matching
- You're comfortable with the algorithm's complexity

### Choose Naive if:
- Text and pattern are very small
- You're learning the concept
- Performance isn't critical