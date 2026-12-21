![Adamstown Community College logo](acc-logo.png)

**Adamstown Community College** | TY Computing

# Week 1: Secret Codes, Teacher Notes
### TY Computing | Make It, Break It, Build It | NOT FOR DISTRIBUTION TO STUDENTS

## At a glance

| Item | Detail |
| --- | --- |
| Session | Week 1 of 8, 2 hours. Stands alone, no prior TY Computing lesson needed |
| Big idea | A computer can encrypt a message in a few lines of code, and can crack a weak cipher just as easily |
| Module outcomes | 1.1, 1.3, 2.1, 2.2 |
| Tool | codepad.app (Python) |
| Links to track | Taster for Code Breaker. Students who enjoy today should look at that track when choosing at the end of Week 4 |
| Pack | Slide deck (`week-01-secret-codes.pptx`), student worksheet, solutions sheet, laser cut cipher wheels (made in the Engineering room), rating slip and catch-up card. Laser cutting file: `week-01-cipher-wheel-laser.svg`. The cipher wheel PDF is kept as a paper backup |

## Before the lesson

- [ ] Laser cut cipher wheels ready, one per pair. Count them out at the start and back in at the end. If a set is short, print the paper backup (`week-01-cipher-wheel.pdf`), which needs scissors and a split pin
- [ ] Check the wheels match the slides: lowercase plaintext on the outer ring, capital ciphertext on the inner ring, index numbers 0 to 25 on the inner ring. If your design differs, adjust slide 2 and the hook script
- [ ] Print rating slips, one per student. Print a few catch-up cards
- [ ] Sticky notes, at least one per student, for the spy swap
- [ ] In codepad.app, check that `input()` works in a Python file. If it does not, skip Modify 4.4 and have students change the variable values instead
- [ ] Post the worksheet to Google Classroom so students can copy code from it

## Laser cutting the wheels

- File: `week-01-cipher-wheel-laser.svg`, 262 x 152 mm, units in mm. Both discs on one sheet: outer disc 140 mm, inner disc 104 mm
- Layers by colour: **red** = cut, **blue** = score (ring and sector lines), **black** = engrave (letters, numbers, labels). All text is already converted to paths
- Centre holes are 4.2 mm for an M4 bolt and wing nut, or a split pin. Change `HOLE` in the script or redraw the hole if you use a different fixing
- 3 mm plywood or acrylic both work. Run engrave and score before the cut so the discs do not move

## Lesson plan

| Time | Phase | What happens |
| --- | --- | --- |
| 0:00 to 0:10 | **Hook** | Hand out the laser cut cipher wheels and show how to set a key (slide 2). Decode message 1 with the key given (slide 3). Then try message 2 with no key (slide 4) |
| 0:10 to 0:25 | **Input** | Slides 5 to 9: encryption, how the Caesar cipher works, keys and brute force, where encryption is used now, Scratch to Python |
| 0:25 to 0:40 | **Predict and Run** | Slide 10 sets out the build and success criteria. Worksheet sections 1 and 2. Students predict on paper first, then type and run |
| 0:40 to 0:55 | **Investigate** | Section 3. Stop the class after 3.5 to discuss the error before Modify |
| 0:55 to 1:15 | **Modify** | Section 4. Model 4.2 on the board if more than a few students are stuck |
| 1:15 to 1:40 | **Make** | Section 5. Spy swap at about 1:25, so most students have a working decoder first. Extensions for fast finishers |
| 1:40 to 1:55 | **Show and tell** | Two or three students show their cracker cracking a swapped message. Ask: how long did the computer take, compared with you on the paper wheel? |
| 1:55 to 2:00 | **Save point** | Slide 11. Screenshot and two line reflection posted to Classroom (these feed the Digital Showcase page in Weeks 7 and 8). Rating slip completed |

## Hook script

1. **Set up (3 min).** Hand out one wheel per pair. The outer ring is the plaintext and the inner ring is the ciphertext. Show how turning the inner disc sets the key, and point out the index numbers: the number under outer `a` is the key.
2. **Message 1 (3 min).** Show slide 3: `zhofrph wr wb frpsxwlqj`, key 3. Turn the inner disc so `D` sits under outer `a` (a shift of 3), then find each ciphertext letter on the inner ring and read the outer letter. Answer: *welcome to ty computing*.
3. **Message 2 (4 min).** Show slide 4: `aol aylhzbyl pz bukly aol klzr` with no key. Ask pairs to crack it. Most will try keys one at a time, which is a brute force attack, the idea students code later. Answer: *the treasure is under the desk* (key 7). Don't reveal it. Students crack it in code in Make 5.3.

Tip: a common shortcut is to guess that a three letter word appearing twice (`aol`) is "the". That is frequency analysis. Praise it and name it.

## Key teaching points

- **Same logic as Scratch.** The `for letter in message:` loop matches a Scratch "for each item" loop. Indentation in Python does the job that the C shape of a Scratch block does. Slide 9 shows the two side by side.
- **Counting from 0.** Strings are indexed from 0. This catches out nearly everyone in 3.3.
- **Modulus as a clock.** `% 26` works like a clock face: after 12 comes 1 again. Use the cipher wheel to show it. After z you are back at a.
- **Building a string.** `secret = secret + ...` adds one letter at a time, like a "join" block in Scratch.
- **Decrypting is the same program.** Changing `+` to `-` reverses the cipher. Encryption and decryption use the same key, which is why the key has to stay secret.

## Common errors

| Error or symptom | Cause | Fix |
| --- | --- | --- |
| `ValueError: substring not found` | A space, capital letter or punctuation mark in the message | Modify 4.2 for spaces. Lowercase only, unless attempting E2 |
| `IndentationError` | Lines inside the loop or `if` not indented equally | Four spaces per level. Check the `else:` lines line up with `if` |
| `TypeError` adding str and int | `input()` used without `int()` for the key | `shift = int(input(...))` |
| Cracker output gets longer and longer | `message = ""` placed above the outer loop | Move it inside `for shift in range(1, 26):` |
| Program prints after every letter | `print` indented inside the loop | Move `print` back to the left margin |
| Cracker shows 24 attempts, not 25 | `range(1, 25)` used | The end number is not included, so use `range(1, 26)` |

## Differentiation

- **Support:** pair students with a driver (types) and a navigator (reads the worksheet and spots errors), swapping every 10 minutes. Give the 4.2 hint code on the board. A student who reaches 5.3 with help has met the core of the lesson.
- **Stretch:** extensions E1 to E4. E1 (functions) and E3 (smart cracker) are good preparation for the Code Breaker track.

## Catch-up for absent students

The catch-up card in the printables pack covers the minimum: the anchor code, the space fix (4.2) and the cracker (5.3). It takes about 30 minutes and can be done at home. A student who misses Week 1 can still take part fully from Week 2 onwards.
