![Adamstown Community College logo](acc-logo.png)

**Adamstown Community College** | TY Computing

# Week 1: Secret Codes, Teacher Solutions Sheet
### NOT FOR DISTRIBUTION TO STUDENTS

TY Computing | Make It, Break It, Build It | All code tested in Python 3.

---

## 1. Predict

**1.1** `khoor`

**1.2** Each letter moves 3 places along the alphabet: h to k, e to h, l to o, l to o, o to r.

## 2. Run

**2.1** Answers vary. The usual mistake is predicting only one letter, or thinking the loop prints after every letter. `print` sits outside the loop, so it runs once at the end.

## 3. Investigate

**3.1** `for letter in message:`. The second time round, `letter` holds `"e"`.

**3.2**

| Time round loop | `letter` | `position` | `new_position` | `secret` after this line runs |
| --- | --- | --- | --- | --- |
| 1 | h | 7 | 10 | k |
| 2 | e | 4 | 7 | kh |

**3.3** Python counts positions from 0, so a is at index 0 and h is at index 7.

**3.4** Output is `cheud`. z is at index 25. 25 + 3 = 28, and `28 % 26` is 2, which is c. The `% 26` wraps the count back to the start of the alphabet so the index never goes past z.

**3.5** The space. `alphabet.index(" ")` fails because a space is not in the alphabet string, giving `ValueError: substring not found`.

## 4. Modify

**4.1** Change `shift = 3` to `shift = 7`. Example: `"jim"` gives `qpt`.

**4.2**

```python
alphabet = "abcdefghijklmnopqrstuvwxyz"
message = "meet me at lunch"
shift = 3
secret = ""
for letter in message:
    if letter in alphabet:
        position = alphabet.index(letter)
        new_position = (position + shift) % 26
        secret = secret + alphabet[new_position]
    else:
        secret = secret + letter
print(secret)
```

Output: `phhw ph dw oxqfk`

**4.3** Change `+` to `-` on the `new_position` line:

| Original | Modified |
| --- | --- |
| `new_position = (position + shift) % 26` | `new_position = (position - shift) % 26` |

With `message = "khoor"`, output is `hello`. Python's `%` always gives a positive result here, so a negative index wraps round correctly.

**4.4**

```python
message = input("Enter your message: ")
shift = int(input("Enter the key: "))
```

These replace the `message` and `shift` lines. Without `int()`, the key is a string and `position + shift` gives a `TypeError`.

## 5. Make

**5.1**

```python
alphabet = "abcdefghijklmnopqrstuvwxyz"
secret = "zhofrph wr wb frpsxwlqj"
shift = 3
message = ""
for letter in secret:
    if letter in alphabet:
        position = alphabet.index(letter)
        new_position = (position - shift) % 26
        message = message + alphabet[new_position]
    else:
        message = message + letter
print(message)
```

Output: `welcome to ty computing`

**5.2** No fixed answer. Check that the message is lowercase with no punctuation and that students keep their key to themselves.

**5.3**

```python
alphabet = "abcdefghijklmnopqrstuvwxyz"
secret = "aol aylhzbyl pz bukly aol klzr"
for shift in range(1, 26):
    message = ""
    for letter in secret:
        if letter in alphabet:
            position = alphabet.index(letter)
            new_position = (position - shift) % 26
            message = message + alphabet[new_position]
        else:
            message = message + letter
    print(shift, message)
```

Line 7 of the output: `7 the treasure is under the desk`. The key is 7.

Key point to check: `message = ""` must be **inside** the outer loop. If it sits above the loop, each attempt is added onto the end of the last one.

## Extensions

**E1**

```python
alphabet = "abcdefghijklmnopqrstuvwxyz"

def caesar(text, shift):
    result = ""
    for letter in text:
        if letter in alphabet:
            position = alphabet.index(letter)
            new_position = (position + shift) % 26
            result = result + alphabet[new_position]
        else:
            result = result + letter
    return result

secret = caesar("meet me at lunch", 5)
print(secret)
print(caesar(secret, -5))
```

Output: `rjjy rj fy qzshm` then `meet me at lunch`

**E2**

```python
alphabet = "abcdefghijklmnopqrstuvwxyz"
message = "Hello World"
shift = 3
secret = ""
for letter in message:
    lower = letter.lower()
    if lower in alphabet:
        position = alphabet.index(lower)
        new_letter = alphabet[(position + shift) % 26]
        if letter.isupper():
            new_letter = new_letter.upper()
        secret = secret + new_letter
    else:
        secret = secret + letter
print(secret)
```

Output: `Khoor Zruog`. Another accepted approach: a second string `"ABCDEFGHIJKLMNOPQRSTUVWXYZ"` with its own `if` branch.

**E3** Replace the `print` in the 5.3 solution with:

```python
    if " the " in " " + message + " ":
        print("Key found:", shift)
        print(message)
```

Output: `Key found: 7` then `the treasure is under the desk`. Padding with spaces stops words like "other" or "then" giving a false match. A simpler `if "the" in message:` is acceptable, but students should notice it can print wrong answers.

**E4** Indicative answer: a brute force attack has to try keys one at a time, so the time it takes depends on how many keys there are. With 25 keys a computer finishes instantly. Modern encryption uses keys with so many possible values that trying them all would take far longer than a lifetime, so brute force becomes useless.
