# Reasoning 15: Cubes and Dice

Question code: CU1

## Class and practice

Questions marked **Class** are solved in class. Questions marked **Practice** are for the student to do alone.
Solved examples 1, 3, 4, 5, 6 and 7 are done in class. The others are for self-study.

## 1. Theory

This chapter has two parts. Part A is about a painted cube cut into small cubes. Part B is about dice.

A cube has **6 faces**, **12 edges** and **8 corners**. Each face has one face opposite to it and four faces next to it.

## Part A: Painted cubes

### The question

A big cube is painted on all its faces. Then it is cut into small equal cubes. How many small cubes have paint on 3 faces, on 2 faces, on 1 face, or on no face?

![A painted cube cut into 27 small cubes](painted-cube.svg)

### Where each kind of small cube sits

Let the big cube be cut into n small cubes along each edge. The number of small cubes is n × n × n.

| Paint on | Where they sit | How many |
|---|---|---|
| 3 faces | At the corners | 8 (always) |
| 2 faces | Along the edges, not at the corners | 12 × (n − 2) |
| 1 face | In the middle of each face | 6 × (n − 2)^2 |
| No face | Hidden inside | (n − 2)^3 |

Why (n − 2)? Each edge has n small cubes. The two at its ends are corner cubes. That leaves n − 2.

The hidden cubes form a smaller cube inside, with n − 2 along each edge.

**Check:** the four numbers must add up to n^3.

For n = 3: 8 + 12 + 6 + 1 = 27.
For n = 4: 8 + 24 + 24 + 8 = 64.

### Finding n

- If the big cube has side 12 cm and the small cubes have side 3 cm, then n = 12/3 = 4.
- If there are 125 small cubes, then n = 5, because 5 × 5 × 5 = 125.

### Number of cuts

To get n pieces along one direction, n − 1 cuts are needed. A cube is cut in three directions.

Total cuts = 3 × (n − 1)

### "At least" questions

- At least one face painted = total − cubes with no paint.
- At least two faces painted = cubes with 2 faces + cubes with 3 faces.

### A cube painted in three colours

Often the cube is painted with one colour on each pair of opposite faces: red on two opposite faces, blue on two others, green on the last two.

- **All three colours:** the corner cubes. Always 8.
- **Exactly two colours:** the edge cubes. Each edge is where two colours meet. There are 4 edges for each pair of colours (red-blue, blue-green, green-red). For one pair: 4 × (n − 2).
- **Only one colour:** the face-centre cubes. Each colour has 2 faces. For one colour: 2 × (n − 2)^2.
- **No colour:** (n − 2)^3.

Cubes with at least one red face: each red face has n × n small cubes, and the two red faces are opposite, so they share none. That gives 2 × n^2.

## Part B: Dice

### The standard die

A die is a cube with the numbers 1 to 6 on its faces.

On a **standard die**, the numbers on opposite faces add up to **7**: 1 is opposite 6, 2 is opposite 5, and 3 is opposite 4.

The six numbers add up to 21.

Not every die in a question is a standard die. Use the "sum is 7" rule only when the question says the die is standard. Otherwise work from the pictures.

### What a picture of a die shows

A picture shows three faces: the top, the front and the right side. These three faces meet at a corner, so they are **next to each other**. Faces seen together in one picture are never opposite.

### Rule 1: Two numbers are common

If two positions of the same die show **two numbers in common**, then the two numbers that are not common are **opposite each other**.

Position 1 shows 1, 2, 4. Position 2 shows 1, 4, 6. The numbers 1 and 4 are common. So 2 and 6 are opposite.

### Rule 2: One number is common, and in the same place

If two positions show **one number in common, and it is on the same face** (both on top, or both in front), then the die has only been turned half-way round. So:

- the other two numbers in the first position are opposite the other two numbers in the second position, place for place
- the common number is opposite the number that is not seen at all

![Two positions of the same die](dice-example.svg)

Here 2 is in front both times. So 1 (top) is opposite 3 (top), and 4 (right) is opposite 5 (right). The number 6 is never seen, so 6 is opposite 2.

### Rule 3: Cross out the neighbours

Every number has four neighbours and one opposite. Collect all the numbers seen next to a number in any position. If four different neighbours are found, the one number left is its opposite.

### A die opened out flat

A die can be cut open and laid flat. The flat shape is called a **net**. The question asks which numbers will be opposite when it is folded.

![A die opened out flat](net-cross.svg)

**The rule:** in a straight line of squares, two squares with **exactly one square between them** are opposite.

In the picture, the middle row is 2, 3, 4, 5. So 2 is opposite 4, and 3 is opposite 5. The two squares that are left, 1 and 6, are opposite each other.

Steps for any net:

1. Find a straight line of three or four squares. Pair the squares that have one square between them.
2. Do the same for any other straight line.
3. The two squares still left are opposite each other.

Squares that share a side are always next to each other, never opposite.

## 2. Formulas and rules

### Rule 1: Painted cube

3 faces: 8. 2 faces: 12(n − 2). 1 face: 6(n − 2)^2. No face: (n − 2)^3.

### Rule 2: Cuts

Total cuts = 3(n − 1)

### Rule 3: Three colours on opposite pairs

All three: 8. One given pair of colours: 4(n − 2). One given colour only: 2(n − 2)^2.

### Rule 4: Standard die

Opposite faces add up to 7. All six add up to 21.

### Rule 5: Two common numbers

The two numbers that are not common are opposite.

### Rule 6: One common number in the same place

The other faces are opposite, place for place. The common number is opposite the unseen number.

### Rule 7: Neighbours

A number seen next to X is not opposite X.

### Rule 8: Net

In a straight line, squares with one square between them are opposite.

## 3. Solved examples

**Example 1.** A cube is painted on all its faces and cut into 27 equal small cubes. How many small cubes have paint on 3 faces, 2 faces, 1 face and no face?

n = 3. Three faces: 8. Two faces: 12 × 1 = 12. One face: 6 × 1 = 6. No face: 1. Check: 8 + 12 + 6 + 1 = 27.
Answer: 8, 12, 6 and 1

**Example 2.** A painted cube of side 12 cm is cut into cubes of side 3 cm. How many small cubes have no paint?

n = 12/3 = 4. No paint: (4 − 2)^3 = 8.
Answer: 8

**Example 3.** How many cuts are needed to cut a cube into 64 equal small cubes?

n = 4. Cuts = 3 × (4 − 1) = 9.
Answer: 9

**Example 4.** A cube is painted red on two opposite faces, blue on two other opposite faces and green on the remaining two. It is cut into 27 equal small cubes. How many small cubes have (a) all three colours, (b) only red and blue, (c) only green?

n = 3.
(a) The corner cubes: 8.
(b) The edges where red meets blue: 4 edges × (3 − 2) = 4.
(c) The centres of the two green faces: 2 × (3 − 2)^2 = 2.
Answer: (a) 8 (b) 4 (c) 2

**Example 5.** On a standard die, which number is opposite 3? If 5 is on top, which number is at the bottom?

Opposite faces add up to 7. Opposite 3 is 4. Under 5 is 2.
Answer: 4 and 2

**Example 6.** The picture in the theory (Rule 2) shows two positions of the same die. Which number is opposite 1? Which number is opposite 2?

The number 2 is in front in both positions. So the tops are opposite: 1 and 3. The right sides are opposite: 4 and 5. The unseen number 6 is opposite 2.
Answer: 3 is opposite 1. 6 is opposite 2.

**Example 7.** The picture in the theory shows a die opened out flat. Which number is opposite 3? Which number is opposite 1?

Middle row: 2, 3, 4, 5. One square lies between 3 and 5. The squares left over are 1 and 6.
Answer: 5 is opposite 3. 6 is opposite 1.

## 4. Practice questions

In questions 1 to 23, the big cube is painted on all its faces before it is cut, and the small cubes are all equal.

Questions 16 to 20 and 22 use this cube: a cube is painted red on two opposite faces, blue on two other opposite faces and green on the remaining two. It is then cut into 64 equal small cubes.

### Part A: Painted cubes

| No. | Level | Use | Question |
|---|---|---|---|
| CU1-01 | Easy | Practice | A cube is cut into 27 small cubes. How many small cubes have paint on 3 faces? |
| CU1-02 | Easy | Practice | A cube is cut into 27 small cubes. How many small cubes have no paint? |
| CU1-03 | Easy | Practice | A cube is cut into 64 small cubes. How many cuts are made in each direction? |
| CU1-04 | Easy | Practice | A cube of side 4 cm is cut into cubes of side 1 cm. How many small cubes are there? |
| CU1-05 | Easy | Practice | How many edges does a cube have? |
| CU1-06 | Medium | Practice | A cube is cut into 27 small cubes. How many small cubes have paint on exactly 2 faces? |
| CU1-07 | Medium | Practice | A cube is cut into 27 small cubes. How many small cubes have paint on exactly 1 face? |
| CU1-08 | Medium | Class | A cube is cut into 64 small cubes. How many small cubes have paint on exactly 2 faces? |
| CU1-09 | Medium | Practice | A cube is cut into 64 small cubes. How many small cubes have paint on exactly 1 face? |
| CU1-10 | Medium | Practice | A cube is cut into 64 small cubes. How many small cubes have no paint? |
| CU1-11 | Medium | Practice | A cube is cut into 125 small cubes. How many small cubes have no paint? |
| CU1-12 | Medium | Practice | A cube is cut into 125 small cubes. How many small cubes have paint on exactly 1 face? |
| CU1-13 | Medium | Class | A cube is cut into 64 small cubes. How many small cubes have paint on at least one face? |
| CU1-14 | Medium | Practice | How many cuts are needed to cut a cube into 125 equal small cubes? |
| CU1-15 | Medium | Practice | A cube of side 15 cm is cut into cubes of side 3 cm. How many small cubes have paint on exactly 2 faces? |
| CU1-16 | Hard | Class | In the three-colour cube given above, how many small cubes have all three colours? |
| CU1-17 | Hard | Class | In the three-colour cube given above, how many small cubes have only red and blue on them? |
| CU1-18 | Hard | Practice | In the three-colour cube given above, how many small cubes have only one face painted, and that face red? |
| CU1-19 | Hard | Practice | In the three-colour cube given above, how many small cubes have no paint? |
| CU1-20 | Hard | Class | In the three-colour cube given above, how many small cubes have at least one red face? |
| CU1-21 | Hard | Practice | A cube is cut into 216 small cubes. How many small cubes have paint on exactly 1 face? |
| CU1-22 | Hard | Practice | In the three-colour cube given above, how many small cubes have exactly two colours? |
| CU1-23 | Hard | Practice | A cube is cut into small cubes, and 27 of them have no paint. How many small cubes are there in all? |

### Part B: Dice

| No. | Level | Use | Question |
|---|---|---|---|
| CU1-24 | Easy | Practice | On a standard die, which number is opposite 1? |
| CU1-25 | Easy | Practice | On a standard die, what is the sum of the numbers on any two opposite faces? |
| CU1-26 | Easy | Practice | What is the sum of all the numbers on a die? |
| CU1-27 | Easy | Practice | A standard die shows 4 on top. Which number is at the bottom? |
| CU1-28 | Medium | Practice | A standard die shows 1 on top. What is the sum of the numbers on its four side faces? |
| CU1-29 | Medium | Practice | On a standard die, can 2 and 5 be on faces next to each other? |
| CU1-30 | Medium | Class | See the picture `dice-q30.svg` below the table. Which number is opposite 2? |
| CU1-31 | Medium | Practice | See the picture `dice-q31.svg` below the table. Which number is opposite 5? |
| CU1-32 | Medium | Class | See the picture `dice-q32.svg` below the table. Which number is opposite 1? |
| CU1-33 | Medium | Practice | See the picture `net-cross.svg` in the theory. Which number is opposite 2? |
| CU1-34 | Medium | Practice | See the picture `net-cross.svg` in the theory. Which number is opposite 5? |
| CU1-35 | Hard | Class | See the picture `dice-q35.svg` below the table. Which number is opposite 4? |
| CU1-36 | Hard | Practice | See the picture `dice-q36.svg` below the table. When 1 is on top, which number is at the bottom? |
| CU1-37 | Hard | Class | See the picture `net-steps.svg` below the table. Which number is opposite 2? |
| CU1-38 | Hard | Practice | See the picture `net-zigzag.svg` below the table. Which number is opposite 5? |
| CU1-39 | Hard | Practice | A standard die rests on a table and shows 3 on top. What is the sum of the five faces that are not touching the table? |
| CU1-40 | Hard | Practice | Two standard dice are stacked one on top of the other. The top face of the upper die shows 4. What is the sum of the three faces that cannot be seen from any side: the bottom of the upper die, the top of the lower die and the bottom of the lower die? |

Picture for question 30:

![Two positions of the same die](dice-q30.svg)

Picture for question 31:

![Two positions of the same die](dice-q31.svg)

Picture for question 32:

![Two positions of the same die](dice-q32.svg)

Picture for question 35:

![Three positions of the same die](dice-q35.svg)

Picture for question 36:

![Two positions of the same die](dice-q36.svg)

Picture for question 37:

![A die opened out flat](net-steps.svg)

Picture for question 38:

![A die opened out flat](net-zigzag.svg)

## 5. Answers

### Part A: Painted cubes

**CU1-01. Answer: 8**
The corner cubes.

**CU1-02. Answer: 1**
n = 3. (3 − 2)^3 = 1.

**CU1-03. Answer: 3**
n = 4. n − 1 = 3 cuts in each direction.

**CU1-04. Answer: 64**
4 × 4 × 4.

**CU1-05. Answer: 12**

**CU1-06. Answer: 12**
12 × (3 − 2).

**CU1-07. Answer: 6**
6 × (3 − 2)^2.

**CU1-08. Answer: 24**
n = 4. 12 × (4 − 2).

**CU1-09. Answer: 24**
6 × (4 − 2)^2 = 6 × 4.

**CU1-10. Answer: 8**
(4 − 2)^3.

**CU1-11. Answer: 27**
n = 5. (5 − 2)^3.

**CU1-12. Answer: 54**
6 × (5 − 2)^2 = 6 × 9.

**CU1-13. Answer: 56**
64 − 8 with no paint.

**CU1-14. Answer: 12**
n = 5. 3 × (5 − 1).

**CU1-15. Answer: 36**
n = 15/3 = 5. 12 × (5 − 2).

**CU1-16. Answer: 8**
The corner cubes. Three faces of different colours meet at every corner.

**CU1-17. Answer: 8**
n = 4. Red meets blue along 4 edges. Each edge has 4 − 2 = 2 such cubes. 4 × 2.

**CU1-18. Answer: 8**
The centres of the two red faces. Each has (4 − 2)^2 = 4. 2 × 4.

**CU1-19. Answer: 8**
(4 − 2)^3.

**CU1-20. Answer: 32**
Each red face has 4 × 4 = 16 small cubes. The two red faces are opposite, so no cube is counted twice. 16 + 16.

**CU1-21. Answer: 96**
n = 6. 6 × (6 − 2)^2 = 6 × 16.

**CU1-22. Answer: 24**
All the edge cubes that are not corners: 12 × (4 − 2). Each has two faces of different colours.

**CU1-23. Answer: 125**
(n − 2)^3 = 27, so n − 2 = 3 and n = 5. 5 × 5 × 5.

### Part B: Dice

**CU1-24. Answer: 6**
1 + 6 = 7.

**CU1-25. Answer: 7**

**CU1-26. Answer: 21**
1 + 2 + 3 + 4 + 5 + 6.

**CU1-27. Answer: 3**
4 + 3 = 7.

**CU1-28. Answer: 14**
The bottom is 6. 21 − 1 − 6 = 14.

**CU1-29. Answer: No**
2 + 5 = 7, so they are on opposite faces.

**CU1-30. Answer: 6**
Position 1 shows 1, 2, 4. Position 2 shows 1, 4, 6. The numbers 1 and 4 are common. So 2 and 6 are opposite.

**CU1-31. Answer: 2**
Position 1 shows 1, 3, 5. Position 2 shows 3, 1, 2. The numbers 1 and 3 are common. So 5 and 2 are opposite.

**CU1-32. Answer: 4**
Position 1 shows 1, 2, 3. Position 2 shows 1, 5, 6. The number 1 is on top both times. So the fronts 2 and 5 are opposite, and the right sides 3 and 6 are opposite. The unseen number 4 is opposite 1.

**CU1-33. Answer: 4**
In the row 2, 3, 4, 5, one square lies between 2 and 4.

**CU1-34. Answer: 3**
In the row 2, 3, 4, 5, one square lies between 3 and 5.

**CU1-35. Answer: 6**
Position 1 shows 4 with 1 and 3. Position 3 shows 4 with 2 and 5. So the neighbours of 4 are 1, 3, 2 and 5. The number left is 6.

**CU1-36. Answer: 2**
Position 1 shows 1, 3, 4. Position 2 shows 2, 4, 3. The numbers 3 and 4 are common. So 1 and 2 are opposite.

**CU1-37. Answer: 5**
Top row: 1, 2, 3, so 1 and 3 are opposite. Bottom row: 4, 5, 6, so 4 and 6 are opposite. The two left over, 2 and 5, are opposite.

**CU1-38. Answer: 6**
Middle row: 1, 5, 2, 6. One square lies between 5 and 6, so they are opposite. (Also 1 and 2 are opposite, and the two left over, 4 and 3, are opposite.)

**CU1-39. Answer: 17**
The face on the table is opposite 3, which is 4. 21 − 4 = 17.

**CU1-40. Answer: 10**
The bottom of the upper die is 7 − 4 = 3. The top and bottom of the lower die are opposite faces, so they add up to 7. 3 + 7 = 10.
