<!-- markdownlint-disable -->
# str.startswith()

## My Notes
This method is regularly used but still easily ignored by many Python beginners, including me 😂.
So I highly recommend reading this note carefully so we can deepen our understanding together.

## Indexing Basics in Python

To fully understand how `startswith()`, `start`, and `end` work, it’s important to recall how indexing operates in Python.

### 1. Index starts from **0**
Python is zero-indexed, which means:

```python
s = "hello"
s[0]   # 'h'
s[1]   # 'e'
s[2]   # 'l'
s[3]   # 'l'
s[4]   # 'o'
```
The first character is at index 0, not 1 — this is a common source of mistakes for beginners.

### 2. Slicing follows the pattern [start : end)

- start is inclusive

- end is exclusive
```python
s[0:2]   # 'he'   (characters at index 0 and 1)
s[1:4]   # 'ell'  (1, 2, 3)


#This is crucial when comparing prefixes manually, e.g.:

greetings[0:5] == "hello"   # need 5 to include the 'o'
```

### 3. Negative indices count from the end

Python also allows reverse indexing:
```python
s[-1]    # 'o'
s[-2]    # 'l'
```
This is not directly used in startswith(), but helps reinforce the general indexing model used by Python strings.

### 5. Why this matters

If indexing rules are unclear, you may easily:

- slice one character short

- misjudge the boundaries

- misunderstand what start or end is actually checking

- compare the wrong substring

- write error-prone slicing logic instead of using startswith()

A solid understanding of Python’s indexing model helps you avoid subtle but common bugs.
## Function Definition

**self, prefix: str | tuple[str, ...], start: SupportsIndex | None = ..., end: SupportsIndex | None = ..., /) -> bool: ...**

### self
**self** means this is a string method.  
In other words, it operates on string objects like `"S"`, `"Hello"`, `"78"`, etc.

### prefix: str | tuple[str, ...]
**prefix** means the method accepts either:
- a **single string**, like `"A"` or `"hello"`.
- or a **tuple of strings**, like `("he", "hi")`.

The `|` means *"or"* — the method can take a string or a tuple of strings.

### start: SupportsIndex | None = ...
**SupportsIndex** can be roughly understood as something that behaves like an integer.  
For practical purposes, think of it as **start: int**, meaning the index where checking begins.

`| None` means this argument can either be a number **or** be left empty (which defaults to checking from the beginning of the string).

`= ...` indicates that the default value exists, but it is implemented in CPython (the C layer), not shown directly in Python.

### end: SupportsIndex | None = ...
Same idea as `start`:  
It specifies where the checking *ends* (non-inclusive), and can also be omitted.

### /
The `/` means everything before it (`self`, `prefix`, `start`, `end`) is a **positional-only parameter**.  
You **cannot** pass them using keyword arguments.

For example:
```python
s.startswith(prefix="he")   # ❌ not allowed
s.startswith("he")          # ✔ correct
```

## -> bool

The method returns a boolean value (True or False) indicating whether the string starts with the given prefix.

## ...

This final ... is not something you pass as an argument.
It simply represents that the default behavior is defined internally in CPython, not explicitly in Python code.


## Examples

### Basic usage

```python
"hello".startswith("he")     # True
"hello".startswith("hello")  # True
"hello".startswith("hi")     # False
```

### Case-insensitive check
```python 
"Hello".lower().startswith("he")  # True
```

### Tuple as prefix
```python 
"hello".startswith(("he", "hi"))          # True
"greetings".startswith(("hi", "hey"))     # False
"apple".startswith(("a", "b", "c"))       # True
```

### Using start index
```python
"hello".startswith("ell", 1)   # True
"hello".startswith("llo", 2)   # True
"hello".startswith("he", 1)    # False
```

### Using end index
```python 
"hello".startswith("ell", 1, 4)   # True   # checks "ell"
"hello".startswith("ello", 1, 5)  # True   # checks "ello"
"hello".startswith("llo", 2, 4)   # False  # checks "ll"
```

### start + end together
```python 
s = "abcdefg"
s.startswith("bc", 1, 3)   # True   # s[1:3] = 'bc'
s.startswith("cd", 2, 4)   # True   # s[2:4] = 'cd'
s.startswith("de", 2, 5)   # False
```

### Empty string behavior
```python
"hello".startswith("")     # True  # 空字符串是所有字符串的前缀
"".startswith("")          # True
"".startswith("a")         # False
```

### Very short strings
```python
"hi".startswith("hello")   # False  # returns False, no error
"hi".startswith("h")       # True
```

### Non-string prefix
```python
"hello".startswith(5)      # ❌ TypeError: must be str or tuple of str
```

## My Observations
- After seeing all the examples above, it becomes clear why `startswith()` is such an essential method in everyday Python usage.
- Using tuples makes matching multiple prefixes extremely convenient and much more elegant than writing several separate conditions.
- Unlike slicing (`s[0:5] == "hello"`), `startswith()` never raises IndexError and handles shorter strings gracefully.

- Still, the real key is to try these patterns in your own program. Only through hands-on practice does this method truly sink in — the wisdom of “practice makes perfect” holds true here 😁.
      

— written by HONGYE QU, on 2025-11-15
