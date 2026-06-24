# Regex in python

## `re.search() -` Find first match anywhere

```python
import re
match = re.search(pattern, string)
```

* Searches for the FIRST occurrence of a pattern ANYWHERE in the string
* Returns a match object if found, or `None` if not found

```python
txt = 'apple banana candy'
pattern = r'banana'
match = re.search(pattern, txt)

if match:
    print(match.group())  # banana
    print(match.span())   # (6, 12) - position
```

**When to use:**

* Check if a pattern exists in text
* Find first occurrence of a pattern
* Extract specific data from larger text

***

## `re.findall() -` Find all matches

```python
import re
matches = re.findall(pattern, string)
```

* Finds ALL non-overlapping matches of a pattern in the string
* Returns a LIST of all matched strings

python

```python
txt = 'apple banana candy'
matches = re.findall(r'[a-z]+', txt)
print(matches)  # ['apple', 'banana', 'candy']

# [a-z]  = any single lowercase letter
# +      = one or more of the previous element
# [a-z]+ = one or more consecutive lowercase letters
```

python

```python
# Extract all numbers
text = "I have 2 apples and 5 oranges"
numbers = re.findall(r'\d+', text)
print(numbers)  # ['2', '5']

# Extract all email addresses
text = "Contact john@example.com or jane@test.com"
emails = re.findall(r'[a-zA-Z0-9]+@[a-zA-Z0-9]+\.[a-zA-Z]+', text)
print(emails)  # ['john@example.com', 'jane@test.com']
```

**When to use:**

* Extract all occurrences of a pattern
* Get a list of all matching elements
* Count how many matches exist (use `len()`)

***

## `re.sub()` - Replace matches

python

```python
import re
new_string = re.sub(pattern, replacement, string)
```

* Finds ALL matches of a pattern and REPLACES them with replacement text
* Returns a NEW string with replacements
* Original string is NOT modified (strings are immutable in Python)

python

```python
txt = 'apple banana candy'
new_txt = re.sub(r'banana', 'orange', txt)

print(new_txt)  # apple orange candy
print(txt)      # apple banana candy (unchanged!)

# Replace multiple occurrences
text = "banana, banana, orange, banana"
result = re.sub(r'banana', 'apple', text)
print(result)  # apple, apple, orange, apple
```

python

```python
# Remove extra spaces
text = "hello    world  python"
clean = re.sub(r'\s+', ' ', text)
print(clean)  # hello world python

# Remove digits
text = "abc123def456"
clean = re.sub(r'\d+', '', text)
print(clean)  # abcdef

# Convert to uppercase
text = "hello world"
result = re.sub(r'[a-z]+', lambda m: m.group().upper(), text)
print(result)  # HELLO WORLD
```

**When to use:**

* Find and replace text based on patterns
* Clean up messy data
* Remove unwanted characters or words

***

## `re.split() -` Split string by pattern

python

```python
import re
parts = re.split(pattern, string)
```

* Splits a string wherever the pattern matches
* Returns a LIST of string parts between matches
* More powerful than `.split()` because it uses patterns

python

```python
txt = 'apple banana candy'
parts = re.split(r' ', txt)
print(parts)  # ['apple', 'banana', 'candy']

# r' ' = single space character
```

python

```python
# With multiple spaces (advantage of regex)
txt2 = "apple    banana  candy"
parts1 = txt2.split(' ')         # ['apple', '', '', '', 'banana', '', 'candy']
parts2 = re.split(r'\s+', txt2)  # ['apple', 'banana', 'candy'] — better!

# Split by multiple delimiters
text = "apple,banana;orange:grape"
result = re.split(r'[,;:]', text)
print(result)  # ['apple', 'banana', 'orange', 'grape']

# Split by mixed delimiters
text = "name:John age-30 city,NYC"
result = re.split(r'[:,\-]', text)
print(result)  # ['name', 'John age', '30 city', 'NYC']
```

**When to use:**

* Split by multiple delimiters (not just one character)
* Handle multiple consecutive delimiters
* Split by complex patterns (not just simple strings)

***

## `re.match() -` Match at start of string

python

```python
import re
match = re.match(pattern, string)
```

* Checks if pattern matches at the BEGINNING of the string ONLY
* Does NOT search the entire string
* Returns a match object if found, or `None` if not found

python

```python
txt = 'apple banana candy'

# Check if starts with 'apple'
match1 = re.match(r'^apple', txt)
print(bool(match1))  # True

# Check if starts with 'banana'
match2 = re.match(r'^banana', txt)
print(bool(match2))  # False — banana not at start

# ^ = anchor: start of string
```

## **`re.match()` vs `re.search()`:**

python

```python
txt = "I like banana"

re.match(r'banana', txt)   # None — banana not at start
re.search(r'banana', txt)  # Match object — found it!
```

python

```python
# Check file extension
filename = "document.pdf"
if re.match(r'.*\.pdf$', filename):
    print("It's a PDF file")

# Validate username (starts with letter)
username = "john123"
if re.match(r'^[a-zA-Z]', username):
    print("Valid username")

# Check if starts with number
text = "123abc"
if re.match(r'^\d', text):
    print("Starts with number")
```

**When to use:**

* Check if string starts with a specific pattern
* Validate file extensions
* Check prefixes

***

#### Pattern symbols

```
[a-z]      Any single lowercase letter
[A-Z]      Any single uppercase letter
[0-9]      Any single digit
\d         Digit (0-9)
\w         Word characters (a-z, A-Z, 0-9, _)
\s         Whitespace (space, tab, newline)
.          Any character except newline

+          One or more
*          Zero or more
?          Zero or one (optional)
{n}        Exactly n times
{n,m}      Between n and m times

^          Start of string
$          End of string
\b         Word boundary
|          OR operator

()         Grouping/Capturing
```

***

#### Practical examples

**Email validation**

python

```python
import re

pattern = r'^[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}$'

emails = ["user@example.com", "invalid@", "test@domain"]
for email in emails:
    if re.match(pattern, email):
        print(f"{email} - Valid")
    else:
        print(f"{email} - Invalid")
```

**Phone number validation**

python

```python
import re

pattern = r'^\d{3}-\d{3}-\d{4}$'  # Format: 123-456-7890

phones = ["123-456-7890", "1234567890", "123-456-789"]
for phone in phones:
    if re.match(pattern, phone):
        print(f"{phone} - Valid")
    else:
        print(f"{phone} - Invalid")
```

**Extract URLs**

python

```python
import re

text = "Visit https://example.com or http://test.org"
urls = re.findall(r'https?://[^\s]+', text)
print(urls)
# ['https://example.com', 'http://test.org']
```

**Remove digits**

python

```python
import re

text = "abc123def456ghi"
result = re.sub(r'\d+', '', text)
print(result)  # abcdefghi
```

**Extract numbers from text**

python

```python
import re

text = "I have 5 apples, 3 oranges, and 2 bananas"
numbers = re.findall(r'\d+', text)
print(numbers)  # ['5', '3', '2']
```

**Replace multiple spaces**

python

```python
import re

text = "hello     world    python"
clean = re.sub(r'\s+', ' ', text)
print(clean)  # hello world python
```

**Extract name and age**

python

```python
import re

text = "John:25 Jane:30 Bob:28"
pattern = r'(\w+):(\d+)'
matches = re.findall(pattern, text)
print(matches)
# [('John', '25'), ('Jane', '30'), ('Bob', '28')]

for name, age in matches:
    print(f"{name} is {age} years old")
```

**Password validation**

python

```python
import re

# Must contain: uppercase, lowercase, digit, 8+ chars
pattern = r'^(?=.*[a-z])(?=.*[A-Z])(?=.*\d).{8,}$'

passwords = ["MyPass123", "password", "Pass123"]
for pwd in passwords:
    if re.match(pattern, pwd):
        print(f"{pwd} - Strong")
    else:
        print(f"{pwd} - Weak")
```

***

#### Common patterns

python

```python
re.findall(r'\b\w+\b', text)            # Extract all words
re.findall(r'\S+@\S+\.\S+', text)       # Extract all emails
re.findall(r'https?://\S+', text)       # Extract all URLs
re.findall(r'\d+', text)                # Extract all numbers
re.findall(r'\d{3}-\d{3}-\d{4}', text) # Extract phone numbers
re.findall(r'\b[A-Z]\w+', text)         # Words starting with capital

re.sub(r'[^a-zA-Z0-9]', '', text)      # Remove special characters
re.sub(r'\s+', ' ', text)              # Replace multiple spaces

re.split(r'\s+', text)                 # Split by whitespace (flexible)

bool(re.match(r'^\d+$', text))         # Check if string is all digits
```

***

#### Quick reference

```
Method      Purpose                    Returns
---------   ------------------------   ----------------
search()    Find first match anywhere  Match or None
findall()   Find all matches           List
sub()       Replace matches            New string
split()     Split by pattern           List
match()     Match at start             Match or None
```
