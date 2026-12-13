> **Resource assumptions:** TY Computing, Week 1 of 6 | All students completed JC Coding | Introduction to text based Python | codepad.app | One sheet: core tasks for everyone, extensions at the end | Key terms box included | Separate teacher solutions sheet

# Week 1: Secret Codes, Practical Worksheet
### TY Computing  |  Make It, Break It, Build It  |  Transition Year
**Module learning outcomes:** 1.1, 1.3, 2.1, 2.2

## Learning Outcomes
By the end of this lesson, you will be able to:
- Explain how a Caesar cipher encrypts and decrypts a message
- Read, run and change a Python program that uses a loop and strings
- Write a program that cracks a secret message by trying every key

## Success Criteria
- [ ] I predicted the output of the code before running it
- [ ] My program can encrypt a message that has spaces in it
- [ ] My program can decrypt a message when I know the key
- [ ] My cracker program found the key to a classmate's message

## Key Terms

| Term | Meaning |
| --- | --- |
| Encryption | Scrambling a message so only someone with the key can read it |
| Decryption | Unscrambling a message back to the original |
| Plaintext | The original, readable message |
| Ciphertext | The scrambled message |
| Key | The secret value used to encrypt and decrypt. In a Caesar cipher, the key is the shift |
| Caesar cipher | A cipher that shifts every letter the same number of places along the alphabet |
| Brute force attack | Cracking a code by trying every possible key until one works |
| String | Text in Python, written inside quotes, for example `"hello"` |
| Index | The position of an item in a string. Python starts counting at 0 |
| `%` (modulus) | Gives the remainder after dividing. `28 % 26` is `2`. It makes the alphabet wrap round from z back to a |

---

## 1. Predict

You used a paper cipher wheel at the start of class. The program below does the same job.

```python
alphabet = "abcdefghijklmnopqrstuvwxyz"
message = "hello"
shift = 3
secret = ""
for letter in message:
    position = alphabet.index(letter)
    new_position = (position + shift) % 26
    secret = secret + alphabet[new_position]
print(secret)
```

Do not run it yet.

**1.1** Write down what you think the program will print.

**1.2** Explain your thinking in one or two sentences.

---

## 2. Run

Open **codepad.app**, start a new Python file and type the code in exactly as shown. Run it.

**2.1** Was your prediction correct? If not, what did you get wrong?

---

## 3. Investigate

**3.1** Which line makes the program look at one letter at a time? What is stored in `letter` the **second** time round the loop?

**3.2** Complete the table for the first two times round the loop.

| Time round loop | `letter` | `position` | `new_position` | `secret` after this line runs |
| --- | --- | --- | --- | --- |
| 1 | h | | | |
| 2 | e | | | |

**3.3** `alphabet.index("h")` gives `7`, but h is the 8th letter of the alphabet. Why is the answer 7?

**3.4** Change `message` to `"zebra"`. Before you run it, predict what happens to the letter z when you add 3. Now run it. What job does `% 26` do?

**3.5** Change `message` to `"hello world"` and run it. You will get an error. Which character causes the problem, and why?

---

## 4. Modify

Change the program you already have. Each task only needs a small change.

**4.1** Change the key to `7` and encrypt your own first name (in lowercase).

**4.2** Fix the error from 3.5 so the program can encrypt `"meet me at lunch"`. Characters that are not in the alphabet, like spaces, should be added to `secret` unchanged.

Hint: your loop needs this shape.

```python
    if letter in alphabet:
        # the three lines that shift the letter go here
    else:
        # add the letter to secret without changing it
```

**4.3** Change **one character** in the program so that it **decrypts** instead. Test it: the ciphertext `"khoor"` with a key of 3 should give back `"hello"`.

**4.4** Change the program so the user types in the message and the key when it runs. You will need `input()` and `int()`.

---

## 5. Make

**5.1 Decoder.** Write a program that decrypts this message. The key is 3.

```
zhofrph wr wb frpsxwlqj
```

**5.2 Spy swap.** Use your program to encrypt a short message (lowercase, no punctuation) with a secret key between 1 and 25. Write **only the ciphertext** on a sticky note and swap it with a classmate. Do not tell them the key.

**5.3 Cracker.** You don't know your classmate's key, but there are only 25 possible keys. Write a program that tries every key from 1 to 25 and prints each attempt with its key number. Read the output to find the real message.

Hint: put your decoder inside this loop.

```python
for shift in range(1, 26):
```

Test your cracker on this message before you try your classmate's:

```
aol aylhzbyl pz bukly aol klzr
```

### Extensions

**E1 Make it reusable.** Turn your cipher into a function called `caesar(text, shift)` that returns the result. Use it once to encrypt a message and once to decrypt it again with a negative shift.

**E2 Keep the capitals.** Change your program so `"Hello World"` encrypts to `"Khoor Zruog"`. Capital letters should stay capital.

**E3 Smart cracker.** Change your cracker so it only prints the attempt that contains the word `the`, along with the key it used.

**E4 Think like a security expert.** Your cracker beat the Caesar cipher in a fraction of a second. Real encryption, like the kind protecting your messaging apps, has so many possible keys that even the fastest computers could not try them all in a lifetime. In two or three sentences, explain why the number of possible keys matters so much.

---

## Save Point

Before the end of class:
1. Take a screenshot of your cracker's output showing the message you cracked.
2. Post it to Google Classroom with two lines: **What worked?** and **What would I change?**
3. Fill in your rating slip for today.
