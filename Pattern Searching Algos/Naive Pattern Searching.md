# Naive Pattern Searching

## 🔍 Overview

This is the basic pattern matching approach. Most straightforward but least efficient.

## 💡 Core Idea

Check the pattern at every possible index in the text.

### Example

```
Text    = AABAACAADAABAABA
Pattern = AABA
```

Try matching from:
- index 0
- index 1
- index 2
- ... and so on

## ⏱️ Time Complexity

**O(n × m)**

Where:
- `n` = length of text
- `m` = length of pattern

## ⚠️ Problem with Naive Approach

Repeated comparisons happen unnecessarily.

### Example of Redundancy

```
Text    = AAAAAAB
Pattern = AAAAB
```

Many characters are rechecked multiple times, wasting computation.

## ✅ When to Use

- Small input sizes
- Learning pattern matching basics
- Quick prototyping