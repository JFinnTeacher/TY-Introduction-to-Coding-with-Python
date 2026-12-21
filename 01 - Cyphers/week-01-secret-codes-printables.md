![Adamstown Community College logo](acc-logo.png)

**Adamstown Community College** | TY Computing

# Week 1: Secret Codes, Printables
### TY Computing | Make It, Break It, Build It

Contents:
1. Cipher wheels: laser cut in the Engineering room, one per pair, reused each year. A paper version, `week-01-cipher-wheel.pdf` (A4, one per pair), is kept as a backup
2. Rating slip: the same slip is used every week. Print four to a page and cut
3. Catch-up card: for students who miss Week 1

---

## Rating slip (every week)

| Adamstown Community College: TY Computing rating slip | |
| --- | --- |
| Name: | Week: |
| Today's session: | |
| **How much did I enjoy it?** | 1 &nbsp;&nbsp; 2 &nbsp;&nbsp; 3 &nbsp;&nbsp; 4 &nbsp;&nbsp; 5 |
| **How confident did I feel?** | 1 &nbsp;&nbsp; 2 &nbsp;&nbsp; 3 &nbsp;&nbsp; 4 &nbsp;&nbsp; 5 |
| One thing I learned: | |
| One thing I found hard: | |

Keep your slips. At the end of the taster weeks you will use them to choose your track.

---

## Catch-up card: Week 1, Secret Codes

Adamstown Community College | TY Computing

**You missed:** how a Caesar cipher works, and how to crack one in Python.
**Time needed:** about 30 minutes. **Tool:** codepad.app

**Step 1. Understand the idea.** A Caesar cipher shifts every letter the same number of places. With a key of 3, a becomes d, b becomes e, and z wraps round to c.

**Step 2. Type and run this program.** It encrypts a message and keeps spaces as they are.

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

You should see `phhw ph dw oxqfk`.

**Step 3. Decrypt.** Change `+ shift` to `- shift` and set `message` to `"phhw ph dw oxqfk"`. Run it. You should get the original message back.

**Step 4. Crack it.** Put your decrypting code inside `for shift in range(1, 26):` so it tries every key, and print `shift` with each attempt. Use it to crack:

```
aol aylhzbyl pz bukly aol klzr
```

**Done when:** your program prints 25 attempts and you can point to the real message and its key. Post a screenshot to Google Classroom.
