# Reasoning 17: Input and Output

Question code: IO1

## Class and practice

Questions marked **Class** are solved in class. Questions marked **Practice** are for the student to do alone.
The solved set is done in class.

## 1. Theory

### What these questions ask

A "machine" is given a line of words or numbers. This line is called the **input**. The machine rearranges the line little by little. Each rearrangement is called a **step**. The last step is the **output**.

The question shows one input with all its steps. From this you must **find the rule** the machine follows. Then a new input is given, and you answer questions about its steps.

### Finding the rule

Compare each step with the one before it. Ask:

1. **What moved?** Usually one item moves in each step.
2. **Where did it go?** To the left end, to the right end, or to both ends.
3. **Why that item?** It is the smallest number, or the word that comes first in the alphabet, and so on.
4. **What happened to the others?** They slide along to make room. Their order among themselves does not change.

Also look at the **last step**. It shows the final order the machine is working towards.

### The four common machines

**Machine 1: words in alphabetical order.** In each step, the word that should come next in alphabetical order is moved to its place from the left. The other words slide one place to the right.

**Machine 2: numbers in ascending order.** The same idea with numbers, smallest first.

**Machine 3: words and numbers alternately.** The line has words and numbers mixed. The final order is: first word, smallest number, second word, next number, and so on. One item is placed in each step.

**Machine 4: both ends at once.** In each step, the smallest number goes to the left side and the largest goes to the right side. Two items are placed in one step.

Some machines arrange in descending order, or start from the right. The method of finding the rule is the same.

### An item already in its place

If the item that should come next is **already in the right place**, the machine does nothing for it. **No step is used.** The machine goes on to the next item.

This is why two inputs of the same length can need different numbers of steps.

### How to answer quickly

- **A given step:** work the steps out one by one. Do not skip.
- **How many steps:** write the final order first. Then count how many items actually have to move.
- **Which step is this?** Check how many items at the left are already in their final places.
- **Position questions:** write the step fully and count.

### Going backwards is not possible

From an input, every step can be found. But from a step, the **input cannot be found**. Many different inputs lead to the same step, because the items not yet arranged could have been in a different order earlier.

So for "What was the input?", the answer is "cannot be determined".

Going **forward** from a step is possible. If step 2 is given, steps 3, 4 and so on can be found.

## 2. Formulas and rules

### Rule 1: Compare steps

Compare each step with the one before to find the rule.

### Rule 2: One move, the rest slide

The item moves to its place. The others keep their order and slide along.

### Rule 3: No wasted step

An item already in its place uses no step.

### Rule 4: Final order first

Write the final order. Then build the steps towards it.

### Rule 5: Most steps

A machine that places one item per step needs at most (number of items − 1) steps.

### Rule 6: Backwards

The input cannot be found from a step. Later steps can.

## 3. Solved examples

**Solved set.** A machine rearranges a line of words as shown.

| | Line |
|---|---|
| Input | tree go apple most kite sun |
| Step 1 | apple tree go most kite sun |
| Step 2 | apple go tree most kite sun |
| Step 3 | apple go kite tree most sun |
| Step 4 | apple go kite most tree sun |
| Step 5 | apple go kite most sun tree |

Finding the rule: in step 1, "apple" moved to the first place and the others slid right. In step 2, "go" moved to the second place. The last step is in alphabetical order. So the machine puts the words in alphabetical order, one word in each step, from the left.

Now take a new input: **night bat owl day sun moon**

Final order: bat day moon night owl sun.

| | Line |
|---|---|
| Input | night bat owl day sun moon |
| Step 1 | bat night owl day sun moon |
| Step 2 | bat day night owl sun moon |
| Step 3 | bat day moon night owl sun |

After step 3, "night", "owl" and "sun" are already in their places. No more steps are needed.

**Example 1.** What is step 2 for the new input?

Answer: bat day night owl sun moon

**Example 2.** How many steps are needed for the new input?

Answer: 3

**Example 3.** In step 1, which word is third from the right?

Step 1: bat night owl day sun moon. Counting from the right: moon, sun, day.
Answer: day

**Example 4.** If step 2 of some input is "bat day night owl sun moon", what was the input?

Answer: It cannot be determined.

## 4. Practice questions

### Basic questions

| No. | Level | Use | Question |
|---|---|---|---|
| IO1-01 | Easy | Practice | Arrange in alphabetical order: mango, apple, grape, banana. |
| IO1-02 | Easy | Practice | Arrange in ascending order: 34, 9, 71, 20. |
| IO1-03 | Easy | Practice | A machine puts words in alphabetical order, one word per step. How many steps does it need for the input "cup ball"? |
| IO1-04 | Easy | Practice | The same machine gets the input "ant bee cat". How many steps does it need? |
| IO1-05 | Easy | Practice | A machine places one item in each step. What is the greatest number of steps it can need for an input of 5 words? |
| IO1-06 | Easy | Practice | Only step 3 of an input is known. Can the input be found? |

### Set 1

A machine rearranges a line of numbers as shown.

| | Line |
|---|---|
| Input | 45 12 78 33 9 61 |
| Step 1 | 9 45 12 78 33 61 |
| Step 2 | 9 12 45 78 33 61 |
| Step 3 | 9 12 33 45 78 61 |
| Step 4 | 9 12 33 45 61 78 |

Answer questions 7 to 12 for this input: **52 18 96 7 63 30 41**

| No. | Level | Use | Question |
|---|---|---|---|
| IO1-07 | Easy | Practice | What is step 1? |
| IO1-08 | Medium | Class | What is step 3? |
| IO1-09 | Medium | Practice | How many steps are needed? |
| IO1-10 | Medium | Class | In step 4, which number is fifth from the left? |
| IO1-11 | Medium | Practice | Which step is "7 18 52 96 63 30 41"? |
| IO1-12 | Medium | Practice | What is the last step? |

### Set 2

A machine rearranges a line of words as shown.

| | Line |
|---|---|
| Input | mango zebra apple house river cloud bird |
| Step 1 | apple mango zebra house river cloud bird |
| Step 2 | apple bird mango zebra house river cloud |
| Step 3 | apple bird cloud mango zebra house river |
| Step 4 | apple bird cloud house mango zebra river |
| Step 5 | apple bird cloud house mango river zebra |

Answer questions 13 to 17 for this input: **pencil cat window ant shop garden**

| No. | Level | Use | Question |
|---|---|---|---|
| IO1-13 | Medium | Practice | What is step 2? |
| IO1-14 | Medium | Practice | How many steps are needed? |
| IO1-15 | Medium | Practice | In step 3, which word is fourth from the left? |
| IO1-16 | Medium | Practice | In step 1, what is the position of "window" from the right? |
| IO1-17 | Medium | Practice | Which step is "ant cat garden pencil window shop"? |
| IO1-18 | Hard | Class | For the same machine, step 2 of another input is "ant bus tiger road cup fan". What is step 4 of that input? |
| IO1-19 | Hard | Class | For the input of question 18, how many steps are needed in all? |

### Set 3

A machine rearranges a line of words and numbers as shown.

| | Line |
|---|---|
| Input | rose 42 day 17 pen 85 cat 30 |
| Step 1 | cat rose 42 day 17 pen 85 30 |
| Step 2 | cat 17 rose 42 day pen 85 30 |
| Step 3 | cat 17 day rose 42 pen 85 30 |
| Step 4 | cat 17 day 30 rose 42 pen 85 |
| Step 5 | cat 17 day 30 pen rose 42 85 |
| Step 6 | cat 17 day 30 pen 42 rose 85 |

Answer questions 20 to 25 for this input: **goat 56 bell 23 lamp 91 axe 40**

| No. | Level | Use | Question |
|---|---|---|---|
| IO1-20 | Hard | Practice | What is step 1? |
| IO1-21 | Hard | Class | What is step 3? |
| IO1-22 | Hard | Practice | How many steps are needed? |
| IO1-23 | Hard | Practice | In step 2, what is third from the left? |
| IO1-24 | Hard | Practice | In the last step, what is second from the right? |
| IO1-25 | Hard | Class | In step 3, how many items are there between "bell" and "91"? |

### Set 4

A machine rearranges a line of numbers as shown.

| | Line |
|---|---|
| Input | 36 81 14 59 27 92 45 68 |
| Step 1 | 14 36 81 59 27 45 68 92 |
| Step 2 | 14 27 36 59 45 68 81 92 |
| Step 3 | 14 27 36 45 59 68 81 92 |

Answer questions 26 to 31 for this input: **50 12 77 31 95 24 63 48**

| No. | Level | Use | Question |
|---|---|---|---|
| IO1-26 | Hard | Practice | What is step 1? |
| IO1-27 | Hard | Class | What is step 2? |
| IO1-28 | Hard | Practice | How many steps are needed? |
| IO1-29 | Hard | Practice | In step 3, which number is fourth from the left? |
| IO1-30 | Hard | Class | Which numbers are in the same position in the input and in step 1? |
| IO1-31 | Hard | Practice | In the last step, what is the sum of the third and the sixth numbers from the left? |

### More questions

| No. | Level | Use | Question |
|---|---|---|---|
| IO1-32 | Medium | Practice | For the machine of Set 1, how many steps are needed for the input "8 3 5 1"? |
| IO1-33 | Medium | Practice | For the machine of Set 2, which of these inputs needs no step at all? (a) cat dog egg fan (b) dog cat egg fan (c) cat egg dog fan (d) fan egg dog cat |
| IO1-34 | Hard | Class | For the machine of Set 1, how many steps are needed for the input "60 50 40 30 20 10"? |

## 5. Answers

### Basic questions

**IO1-01. Answer: apple, banana, grape, mango**

**IO1-02. Answer: 9, 20, 34, 71**

**IO1-03. Answer: 1**
"ball" moves to the first place. Then "cup" is already in its place.

**IO1-04. Answer: 0**
The words are already in alphabetical order.

**IO1-05. Answer: 4**
When four words have been placed, the fifth is already in its place.

**IO1-06. Answer: No**
Many inputs can lead to the same step.

### Set 1

Rule: the numbers are put in ascending order, one number per step, from the left.

| | Line |
|---|---|
| Input | 52 18 96 7 63 30 41 |
| Step 1 | 7 52 18 96 63 30 41 |
| Step 2 | 7 18 52 96 63 30 41 |
| Step 3 | 7 18 30 52 96 63 41 |
| Step 4 | 7 18 30 41 52 96 63 |
| Step 5 | 7 18 30 41 52 63 96 |

**IO1-07. Answer: 7 52 18 96 63 30 41**

**IO1-08. Answer: 7 18 30 52 96 63 41**

**IO1-09. Answer: 5**
After step 4, the number 52 is already in its place. Step 5 places 63, and then 96 is in its place.

**IO1-10. Answer: 52**

**IO1-11. Answer: Step 2**

**IO1-12. Answer: 7 18 30 41 52 63 96**

### Set 2

Rule: the words are put in alphabetical order, one word per step, from the left.

| | Line |
|---|---|
| Input | pencil cat window ant shop garden |
| Step 1 | ant pencil cat window shop garden |
| Step 2 | ant cat pencil window shop garden |
| Step 3 | ant cat garden pencil window shop |
| Step 4 | ant cat garden pencil shop window |

**IO1-13. Answer: ant cat pencil window shop garden**

**IO1-14. Answer: 4**
After step 3, "pencil" is already in its place. Step 4 places "shop", and then "window" is in its place.

**IO1-15. Answer: pencil**

**IO1-16. Answer: Third from the right**
Step 1: ant pencil cat window shop garden. From the right: garden, shop, window.

**IO1-17. Answer: Step 3**

**IO1-18. Answer: ant bus cup fan tiger road**
In step 2, "ant" and "bus" are placed. Step 3: ant bus cup tiger road fan. Step 4: ant bus cup fan tiger road.

**IO1-19. Answer: 5**
Step 5: ant bus cup fan road tiger. After that, "tiger" is in its place.

### Set 3

Rule: the final order is a word, then a number, then a word, and so on. The words are in alphabetical order and the numbers are in ascending order. One item is placed in each step, from the left.

| | Line |
|---|---|
| Input | goat 56 bell 23 lamp 91 axe 40 |
| Step 1 | axe goat 56 bell 23 lamp 91 40 |
| Step 2 | axe 23 goat 56 bell lamp 91 40 |
| Step 3 | axe 23 bell goat 56 lamp 91 40 |
| Step 4 | axe 23 bell 40 goat 56 lamp 91 |

**IO1-20. Answer: axe goat 56 bell 23 lamp 91 40**

**IO1-21. Answer: axe 23 bell goat 56 lamp 91 40**

**IO1-22. Answer: 4**
After step 4, "goat", 56, "lamp" and 91 are already in their places.

**IO1-23. Answer: goat**

**IO1-24. Answer: lamp**
Last step: axe 23 bell 40 goat 56 lamp 91.

**IO1-25. Answer: 3**
Step 3: axe 23 bell goat 56 lamp 91 40. Between "bell" and 91 are goat, 56 and lamp.

### Set 4

Rule: in each step, the smallest number that is not yet placed goes to the left side, and the largest goes to the right side. The numbers in between keep their order.

| | Line |
|---|---|
| Input | 50 12 77 31 95 24 63 48 |
| Step 1 | 12 50 77 31 24 63 48 95 |
| Step 2 | 12 24 50 31 63 48 77 95 |
| Step 3 | 12 24 31 50 48 63 77 95 |
| Step 4 | 12 24 31 48 50 63 77 95 |

**IO1-26. Answer: 12 50 77 31 24 63 48 95**

**IO1-27. Answer: 12 24 50 31 63 48 77 95**

**IO1-28. Answer: 4**

**IO1-29. Answer: 50**

**IO1-30. Answer: 77 and 31**
Input: 50 12 77 31 95 24 63 48. Step 1: 12 50 77 31 24 63 48 95. The third and fourth numbers are the same in both.

**IO1-31. Answer: 94**
Last step: 12 24 31 48 50 63 77 95. 31 + 63.

### More questions

**IO1-32. Answer: 3**
Step 1: 1 8 3 5. Step 2: 1 3 8 5. Step 3: 1 3 5 8.

**IO1-33. Answer: (a)**
"cat dog egg fan" is already in alphabetical order.

**IO1-34. Answer: 5**
Each of 10, 20, 30, 40 and 50 has to be moved. Then 60 is in its place.
