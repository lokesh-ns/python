# Interview Questions

**Q1 — Reverse a string**



```python
def reverse_string(s):
    return s[::-1]

reverse_string("hello")  # 'olleh'
```

**Q2 — Check if palindrome**

```python
def is_palindrome(s):
    s = s.replace(" ", "").lower()
    return s == s[::-1]

is_palindrome("racecar")                      # True
is_palindrome("A man a plan a canal Panama")  # True
```

**Q3 — Check for anagrams**

```python
def are_anagrams(s1, s2):
    return sorted(s1.lower()) == sorted(s2.lower())

# O(n) alternative using Counter
from collections import Counter
def are_anagrams(s1, s2):
    return Counter(s1.lower()) == Counter(s2.lower())

are_anagrams("listen", "silent")  # True
```

**Q4 — Remove duplicates (keep order)**

```python
def remove_duplicates(s):
    seen = set()
    result = []
    for char in s:
        if char not in seen:
            result.append(char)
            seen.add(char)
    return ''.join(result)

remove_duplicates("aabbcc")  # 'abc'
```

**Q5 — Most common character**

```python
def most_common_char(s):
    from collections import Counter
    return Counter(s).most_common(1)[0][0]

most_common_char("aabbcc")  # 'a'
```

**Q6 — String compression**

```python
def compress_string(s):
    """'aaabbbcc' → 'a3b3c2'"""
    if not s:
        return ""
    compressed = []
    count = 1
    for i in range(len(s)):
        if i + 1 < len(s) and s[i] == s[i + 1]:
            count += 1
        else:
            compressed.append(s[i] + str(count))
            count = 1
    return ''.join(compressed)

compress_string("aaabbbcc")  # 'a3b3c2'
compress_string("aabbaa")    # 'a2b2a2'
```

**Q7 — Check unique characters**

```python
def has_unique_chars(s):
    return len(s) == len(set(s))

has_unique_chars("abcde")   # True
has_unique_chars("aabcde")  # False
```

**Q8 — First non-repeating character**

python

```python
def first_non_repeating(s):
    from collections import Counter
    freq = Counter(s)
    for char in s:
        if freq[char] == 1:
            return char
    return None

first_non_repeating("aabcdef")  # 'c'
first_non_repeating("aabbcc")   # None
```

**Q9 — Longest substring without repeating (sliding window)**

python

```python
def longest_substring(s):
    char_index = {}
    max_length = 0
    start = 0
    for i, char in enumerate(s):
        if char in char_index and char_index[char] >= start:
            start = char_index[char] + 1
        char_index[char] = i
        max_length = max(max_length, i - start + 1)
    return max_length

longest_substring("abcabcbb")  # 3
longest_substring("pwwkew")    # 3
```

**Q10 — Reverse words in a string**

```python
def reverse_words(s):
    return " ".join(s.split()[::-1])

reverse_words("hello world python")  # 'python world hello'
```

***

**Section 13: Key Tips**

```
Edge cases to always test:
  ""       → empty string
  "a"      → single character
  "aaa"    → all same characters
  "a@b#c"  → special characters

find()  → returns -1 if not found (safe)
index() → raises ValueError if not found (use in try/except)

Patterns that cover ~80% of string questions:
  - set()              → O(1) lookup for seen characters
  - Counter()          → frequency maps
  - Sliding window     → longest/shortest substring problems
  - Two pointers       → palindrome, reverse problems
```

***
