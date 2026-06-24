# String Fucntions

### **Section 1: `split()`**

```python
text = "apple banana cherry"
words = text.split(" ")
# Output: ['apple', 'banana', 'cherry']

text = "apple banana cherry"
print(text.split(' ')[0])
# Output: apple

```

***

### **Section 2: `join()`**

```python
words = ['apple', 'banana', 'cherry']
result = " ".join(words)
# Output: 'apple banana cherry'

csv = ",".join(['name', 'age', 'city'])
# Output: 'name,age,city'
```

**Use Case:** Convert list to string, create CSV format

***

### **Section 3: `replace()`**

```python
text = "hello world"
new_text = text.replace("hello", "hi")
# Output: 'hi world'

# Replace only first occurrence
text = "aaa"
result = text.replace("a", "b", 1)
# Output: 'baa'
```

**Use Case:** Text substitution, remove characters

***

### **Section 4: `strip()` / `lstrip()` / `rstrip()`**

```python
text = "  hello world  "
text.strip()    # 'hello world'
text.lstrip()   # 'hello world  '
text.rstrip()   # '  hello world'
```

**Use Case:** Clean user input, remove whitespace

***

### **Section 5: `upper()` / `lower()` / `title()` / `capitalize()`**

```python
text = "hello world"
text.upper()       # 'HELLO WORLD'
text.lower()       # 'hello world'
text.title()       # 'Hello World'
text.capitalize()  # 'Hello world'
```

***

### **Section 6: `find()` vs `index()`**

```python
text = "hello world"
text.find("o")    # 4 — returns -1 if not found
text.index("o")   # 4 — raises ValueError if not found
text.find("xyz")  # -1
# text.index("xyz") → ValueError!
```

> **Key difference:** Use `find()` when you want a safe check. Use `index()` only when you expect the substring to always exist.

**Use Case:** Find position of substring

***

### **Section 7: `count()`**

```python
text = "apple apple banana apple"
text.count("apple")  # 3
text.count("a")      # 5
```

**Use Case:** Count occurrences of a character or substring

***

### **Section 8: `startswith()` / `endswith()`**

python

```python
url = "https://example.com"
url.startswith("https")  # True
url.endswith(".com")     # True

filename = "document.pdf"
filename.endswith(".pdf")  # True
```

**Use Case:** File validation, URL checking

***

### **Section 9: `is*` methods**

```python
"123".isdigit()     # True
"abc".isalpha()     # True
"abc123".isalnum()  # True
"   ".isspace()     # True
"HELLO".isupper()   # True
"hello".islower()   # True
```

**Use Case:** Input validation

***

### **Section 10: `format()` and f-strings**

```python
name = "John"
age = 25

# .format() method
"Name: {}, Age: {}".format(name, age)
# 'Name: John, Age: 25'

# f-string (modern, preferred)
f"Name: {name}, Age: {age}"
# 'Name: John, Age: 25'
```

> **Tip:** f-strings are faster and more readable — always prefer them in Python 3.6+

**Use Case:** String formatting and interpolation

***

### **Section 11: Slicing**

```python
text = "hello"
text[1:4]   # 'ell'
text[::-1]  # 'olleh'  ← reverse
text[::2]   # 'hlo'    ← every 2nd character
```

**Use Case:** Substring extraction, string reversal

***

