# The Pole and the Octopus — voiceover script

Read this over `pole-octopus-silent.mp4` (1080p, 2:19, no audio). The cue times are where each step begins in that silent cut, so you can pace yourself. Each step holds on screen a little past its motion, so you have room to land the last line.

Natural reading notes: say the register names as words ("E-I-P", "E-S-P", "E-B-P"), "strcpy" as "stir-copy" or just "the string-copy function", and read 41414141 and 42424242 as "four A's" and "four B's" if that flows better than the digits.

---

## 0:00 — Cold open  (~10 s)

A stack buffer overflow is the classic way to take over a program. Here it is with two characters: a pole, and an octopus.

## 0:09 — Step 1: A pole and an octopus  (~28 s)

The stack is a pole. The octopus is the CPU. Its eight arms are the registers, the little hands that hold the machine's working data. Two of them rest on the pole: ESP on top, EBP at the base of the frame. And its eyes are EIP, the one part that decides where the program goes next. At the bottom of the pole is the buffer, a shelf for your input, and just above it, the return note that tells the program the way home.

## 0:38 — Step 2: Normal input fits  (~23 s)

First, the normal case. A short input drops into the buffer and fits with room to spare. The function finishes, the octopus looks at the return note, reads the real address, and the program goes home. Every arm just rests. Nothing above the buffer is touched. This is the machine working exactly as it was designed to.

## 1:01 — Step 3: Too much input  (~23 s)

Now, too much input. strcpy pours it in without ever checking the size of the shelf. It fills the buffer and keeps climbing, up and over the edge. It reaches the arm resting on the saved EBP and buries it. That slot now reads 41414141, four A's. The pole is holding far more than it was built to.

## 1:23 — Step 4: The return note is buried  (~20 s)

The flood climbs one notch higher and reaches the return note itself. The next four bytes land exactly on it. The note that said home now reads 42424242. Landing precisely on that ring is the whole point of finding the offset. The real way home is gone, replaced by a value your input chose.

## 1:43 — Step 5: The eyes are fooled  (~28 s)

The function ends, and the octopus does what it always does. It looks at the return note and trusts it completely. But the note is a forgery now, so the eyes turn and look somewhere else entirely, wherever the attacker wrote. Whoever controlled the input now controls where the program goes next. That single fact is why this bug is taken so seriously, and the reason whole languages were later built to make it impossible.

## 2:11 — Outro  (~7 s)

A pole, an octopus, and one buried note. That is a stack buffer overflow.

---

## Cue sheet

| Cue | Step |
|---|---|
| 0:00 | Cold open |
| 0:09 | Step 1 — A pole and an octopus |
| 0:38 | Step 2 — Normal input fits |
| 1:01 | Step 3 — Too much input |
| 1:23 | Step 4 — The return note is buried |
| 1:43 | Step 5 — The eyes are fooled |
| 2:11 | Outro |
| 2:19 | End |

If your recording runs long or short against these cues, send me your actual per-step times and I'll re-cut the silent video to fit your voice exactly.
