# Reasoning 19, Non-verbal 3: Paper Folding, Cutting, and Counting Figures

Question code: NV3

## Class and practice

Questions marked **Class** are solved in class. Questions marked **Practice** are for the student to do alone.
All five solved examples are done in class.

## 1. Theory

This file has two separate skills:

- **Paper folding and cutting:** a sheet is folded, then a hole is punched or a piece is cut out. Find how the sheet looks when it is opened.
- **Counting figures:** count all the triangles, squares or rectangles in a figure.

## Part A: Paper folding and cutting

### How to read the pictures

- The blue sheet is the paper.
- The **blue dashed line** is the fold line.
- The **red arrow** shows which part is folded over, and where it goes.
- The grey dotted square shows where the full sheet was.
- In the last problem figure, marked **Cut**, the white shapes are the holes and cuts.

### The one idea: a fold is a mirror

When the sheet is opened, **the fold line works like a mirror**. Every hole gets a partner on the other side of the fold line:

- at the **same distance** from the fold line,
- straight across from it.

This is the mirror image rule from the last file. A hole near the fold line has its partner near the fold line. A hole far from the fold line has its partner far away.

### How many holes?

Each fold doubles the number of layers.

| Folds | Layers | One punched hole becomes |
|---|---|---|
| 1 | 2 | 2 holes |
| 2 | 4 | 4 holes |
| 3 | 8 | 8 holes |

**Holes after opening = holes punched x number of layers.**

This count alone removes many wrong answers. If the sheet is folded twice and one hole is punched, the answer must have 4 holes.

(If a hole is punched exactly on a fold line, its partner falls on top of it and the count is less. That is the case of a cut on the folded edge, explained below.)

### Open the folds in reverse order

When there are two folds, open the **last fold first**.

1. Start with the cut figure.
2. Open fold 2: give every hole a partner across fold line 2.
3. Open fold 1: give **every** hole, old and new, a partner across fold line 1.

### Kinds of fold

| Fold | Fold line | Partner of a hole |
|---|---|---|
| Left half over right, or right over left | Upright line in the middle | Same height, other side |
| Top half down, or bottom half up | Line across the middle | Same distance from the side edge, other end |
| Corner to corner | Slanting line through two corners | Across the slanting line, same distance from it |

### Folded edge and open edge

Look at the edges of the folded sheet. They are of two kinds.

- A **folded edge** is where the paper bends. It is a fold line. When the sheet is opened, it lies **inside** the sheet.
- An **open edge** is an outer edge of the sheet. When the sheet is opened, it is still at the **outside**.

A cut made on an edge behaves differently in the two cases.

| Cut | After opening |
|---|---|
| Triangle on a folded edge | A diamond inside the sheet |
| Half circle on a folded edge | A full circle inside the sheet |
| Triangle on an open edge | Notches on the outer edges |
| Corner cut off at the folded corner | A diamond in the centre of the sheet |
| Corner cut off at an outer corner | The outer corners are cut off |

The two halves of the shape join across the fold line. That is why a triangle becomes a diamond.

After two folds into a small square, the **folded corner** is the corner where the two folded edges meet. It is the **centre** of the full sheet.

### The wrong answers that are usually given

| Wrong figure | How to catch it |
|---|---|
| Too few holes | Count: holes punched x layers |
| The sheet opened only once | Half of the holes are missing |
| Holes slid across instead of flipped | A hole near the fold line must have its partner near the fold line |
| Partner in the wrong direction | Check which way the fold line runs |
| Half a shape on the fold line | A cut on a folded edge always joins into a full shape |

## Part B: Counting figures

### The method: count by size

Never count in a random order. You will miss some and count others twice.

1. Count the **smallest** pieces first.
2. Then count the figures made of **2 pieces**, then 3 pieces, and so on.
3. Count the whole figure last.
4. Add.

Count only what is asked. In a figure of triangles, some pieces may have four sides. They are not triangles, but two of them together may make one.

### Triangles: lines from the top corner

When lines are drawn from the top corner to the base, the base is cut into parts.

If the base is cut into **n parts**, the number of triangles is **n(n + 1) / 2**.

| Parts on the base | Triangles |
|---|---|
| 1 | 1 |
| 2 | 3 |
| 3 | 6 |
| 4 | 10 |
| 5 | 15 |

Why: with 3 parts there are 3 triangles of one part, 2 of two parts and 1 of three parts. 3 + 2 + 1 = 6.

**Lines across.** If the triangle also has lines drawn across it, parallel to the base, each line is one more base. Every base carries the same number of triangles.

Triangles = n(n + 1) / 2 x (number of lines across + 1)

### Triangles: a triangle cut into small equal triangles

When each side is cut into the same number of parts and the figure is filled with small equal triangles:

| Parts on each side | Triangles |
|---|---|
| 1 | 1 |
| 2 | 5 |
| 3 | 13 |
| 4 | 27 |

### Triangles: a square with its slanting lines

| Figure | Triangles |
|---|---|
| Square with both slanting lines (corner to corner) | 8 |
| Square with both slanting lines and both middle lines | 16 |

### Squares in a grid

In a square grid of n rows and n columns:

Squares = 1 x 1 + 2 x 2 + 3 x 3 + ... + n x n

| Grid | Squares |
|---|---|
| 1 by 1 | 1 |
| 2 by 2 | 1 + 4 = 5 |
| 3 by 3 | 1 + 4 + 9 = 14 |
| 4 by 4 | 1 + 4 + 9 + 16 = 30 |

If the grid is not square, count size by size. In a grid of 2 rows and 3 columns:
Side 1: 2 x 3 = 6. Side 2: 1 x 2 = 2. Total = 8.
For each bigger size, both numbers go down by 1. Stop when one of them reaches 0.

### Rectangles in a grid

In a grid of m rows and n columns:

Rectangles = m(m + 1) / 2 x n(n + 1) / 2

This count **includes the squares**, because a square is also a rectangle.

In a grid of 2 rows and 3 columns: (2 x 3 / 2) x (3 x 4 / 2) = 3 x 6 = 18.

## 2. Formulas and rules

### Rule 1: A fold is a mirror

Every hole has a partner at the same distance on the other side of the fold line.

### Rule 2: Number of holes

Holes after opening = holes punched x layers. One fold gives 2 layers, two folds give 4, three folds give 8.

### Rule 3: Order of opening

Open the last fold first.

### Rule 4: Cut on a folded edge

The two halves join. A triangle becomes a diamond. A half circle becomes a circle.

### Rule 5: Folded corner

After two folds into a small square, the folded corner is the centre of the sheet.

### Rule 6: Count by size

Smallest first, then two pieces, then three, and the whole figure last.

### Rule 7: Triangles with lines from the top

n parts on the base: n(n + 1) / 2 triangles. With lines across: multiply by (lines across + 1).

### Rule 8: Squares in an n by n grid

1 x 1 + 2 x 2 + ... + n x n

### Rule 9: Rectangles in an m by n grid

m(m + 1) / 2 x n(n + 1) / 2, squares included.

## 3. Solved examples

**Example 1 (One fold, one hole).** Find the opened sheet.

![Example 1](pf-ex1.svg)

One fold makes 2 layers, so there are 2 holes. The fold line is the upright line in the middle. The hole is in the right half, near the top. Its partner is in the left half, at the same height.
Why the others are wrong: (a) has only one hole. (b) has the partner below, which needs a fold across. (d) has the partner in the opposite corner, which is a half turn.
Answer: (c)

**Example 2 (Cut on a folded edge).** Find the opened sheet.

![Example 2](pf-ex2.svg)

The top half is folded down. The fold line runs across the middle.
The triangle is cut on the folded edge, so it joins with its partner and makes a diamond in the centre.
The hole at the bottom-left gets a partner at the top-left.
Why the others are wrong: (a) has only half of the diamond. (c) has the partner hole at the side. (d) has two separate triangles.
Answer: (b)

**Example 3 (Triangles).** How many triangles are there in the figure?

![Example 3](ct-ex1.svg)

The base is cut into 2 parts: 2 x 3 / 2 = 3 triangles standing on the base.
One line goes across. It is a second base, with 3 more triangles standing on it.
Total = 3 x 2 = 6.
Answer: 6

**Example 4 (Squares).** How many squares are there in the figure?

![Example 4](cg-ex1.svg)

The grid has 2 rows and 3 columns.
Side 1: 2 x 3 = 6. Side 2: 1 x 2 = 2.
Answer: 8

**Example 5 (Rectangles).** How many rectangles are there in the figure?

![Example 5](cg-ex2.svg)

The grid has 2 rows and 2 columns.
(2 x 3 / 2) x (2 x 3 / 2) = 3 x 3 = 9.
Check by counting: 4 small squares, 2 lying rectangles, 2 standing rectangles and 1 big square. 4 + 2 + 2 + 1 = 9.
Answer: 9

## 4. Practice questions

The picture for each question is given below its table, under the same question number.

### Part A: Paper folding and cutting

In each question, a square sheet of paper is folded as shown and then cut. Choose the answer figure that shows the sheet after it is opened.

| No. | Level | Use | Question |
|---|---|---|---|
| NV3-01 | Easy | Practice | Find the opened sheet. |
| NV3-02 | Easy | Practice | Find the opened sheet. |
| NV3-03 | Easy | Practice | Find the opened sheet. |
| NV3-04 | Medium | Class | Find the opened sheet. |
| NV3-05 | Medium | Practice | Find the opened sheet. |
| NV3-06 | Medium | Practice | Find the opened sheet. |
| NV3-07 | Medium | Class | Find the opened sheet. |
| NV3-08 | Medium | Practice | Find the opened sheet. |
| NV3-09 | Hard | Class | Find the opened sheet. |
| NV3-10 | Hard | Practice | Find the opened sheet. |
| NV3-11 | Hard | Practice | Find the opened sheet. |
| NV3-12 | Hard | Class | Find the opened sheet. |

**NV3-01**

![NV3-01](pf-01.svg)

**NV3-02**

![NV3-02](pf-02.svg)

**NV3-03**

![NV3-03](pf-03.svg)

**NV3-04**

![NV3-04](pf-04.svg)

**NV3-05**

![NV3-05](pf-05.svg)

**NV3-06**

![NV3-06](pf-06.svg)

**NV3-07**

![NV3-07](pf-07.svg)

**NV3-08**

![NV3-08](pf-08.svg)

**NV3-09**

![NV3-09](pf-09.svg)

**NV3-10**

![NV3-10](pf-10.svg)

**NV3-11**

![NV3-11](pf-11.svg)

**NV3-12**

![NV3-12](pf-12.svg)

### Part B: Counting triangles

Count all the triangles in each figure, of every size.

| No. | Level | Use | Question |
|---|---|---|---|
| NV3-13 | Easy | Practice | How many triangles are there in the figure? |
| NV3-14 | Easy | Practice | How many triangles are there in the figure? |
| NV3-15 | Easy | Practice | How many triangles are there in the figure? |
| NV3-16 | Easy | Practice | How many triangles are there in the figure? |
| NV3-17 | Medium | Practice | How many triangles are there in the figure? |
| NV3-18 | Medium | Class | How many triangles are there in the figure? |
| NV3-19 | Medium | Class | How many triangles are there in the figure? |
| NV3-20 | Medium | Practice | How many triangles are there in the figure? |
| NV3-21 | Medium | Practice | How many triangles are there in the figure? |
| NV3-22 | Hard | Class | How many triangles are there in the figure? |
| NV3-23 | Hard | Practice | How many triangles are there in the figure? |
| NV3-24 | Hard | Practice | How many triangles are there in the figure? |
| NV3-25 | Hard | Class | How many triangles are there in the figure? |
| NV3-26 | Hard | Practice | How many triangles are there in the figure? |

**NV3-13**

![NV3-13](ct-01.svg)

**NV3-14**

![NV3-14](ct-02.svg)

**NV3-15**

![NV3-15](ct-06.svg)

**NV3-16**

![NV3-16](ct-07.svg)

**NV3-17**

![NV3-17](ct-03.svg)

**NV3-18**

![NV3-18](ct-04.svg)

**NV3-19**

![NV3-19](ct-05.svg)

**NV3-20**

![NV3-20](ct-09.svg)

**NV3-21**

![NV3-21](ct-10.svg)

**NV3-22**

![NV3-22](ct-08.svg)

**NV3-23**

![NV3-23](ct-11.svg)

**NV3-24**

![NV3-24](ct-12.svg)

**NV3-25**

![NV3-25](ct-13.svg)

**NV3-26**

![NV3-26](ct-14.svg)

### Part C: Counting squares and rectangles

Count all of them, of every size. A square is also counted as a rectangle.

| No. | Level | Use | Question |
|---|---|---|---|
| NV3-27 | Easy | Practice | How many squares are there in the figure? |
| NV3-28 | Easy | Practice | How many rectangles are there in the figure? |
| NV3-29 | Medium | Class | How many squares are there in the figure? |
| NV3-30 | Medium | Practice | How many rectangles are there in the figure? |
| NV3-31 | Medium | Practice | How many rectangles are there in the figure? |
| NV3-32 | Medium | Practice | How many squares are there in the figure? |
| NV3-33 | Hard | Practice | How many squares are there in the figure? |
| NV3-34 | Hard | Class | How many rectangles are there in the figure? |

**NV3-27**

![NV3-27](cg-01.svg)

**NV3-28**

![NV3-28](cg-02.svg)

**NV3-29**

![NV3-29](cg-03.svg)

**NV3-30**

![NV3-30](cg-04.svg)

**NV3-31**

![NV3-31](cg-08.svg)

**NV3-32**

![NV3-32](cg-05.svg)

**NV3-33**

![NV3-33](cg-06.svg)

**NV3-34**

![NV3-34](cg-07.svg)

## 5. Answers

### Part A: Paper folding and cutting

**NV3-01. Answer: (b)**
One fold makes 2 layers, so one hole becomes 2 holes. The fold line is the upright line in the middle. The hole is in the left half. Its partner is in the right half, at the same height and the same distance from the fold line.
Why the others are wrong: (a) has only one hole, as if the sheet was not opened. (c) has the holes one above the other, which needs a fold across the sheet. (d) has the holes too close to the fold line.

**NV3-02. Answer: (d)**
The top half is folded down, so the fold line runs across the middle. The hole is at the bottom-left. Its partner is at the top-left, the same distance from the left edge.
Why the others are wrong: (a) has only one hole. (b) has the partner at the side, which needs an upright fold. (c) has the partner in the opposite corner, which is a half turn and not a fold.

**NV3-03. Answer: (a)**
One fold, so 2 holes become 4. Each hole gets a partner at the same height on the other side of the upright fold line. The top hole is far from the fold line, so its partner is far too. The lower hole is near the fold line, so its partner is near too.
Why the others are wrong: (b) is not opened. In (c) the holes are slid across, not flipped: the lower partner is far from the fold line. In (d) the partners are at the wrong heights.

**NV3-04. Answer: (c)**
Two folds make 4 layers, so one hole becomes 4 holes. The hole is in the middle of the small square, so there is one hole in the middle of each quarter of the sheet.
Why the others are wrong: (a) and (b) have only 2 holes, as if only one fold was opened. (d) has the 4 holes near the centre, but the hole was not near the folded corner.

**NV3-05. Answer: (b)**
Two folds, so 4 holes. The folded corner of the small square is its top-right corner. That corner is the centre of the sheet. The hole is near that corner, so all 4 holes are near the centre.
Why the others are wrong: (a) has the holes near the outer corners. (c) has only 2 holes. (d) has one hole in the centre, which happens only when the corner itself is cut.

**NV3-06. Answer: (a)**
One fold, so 2 holes. The fold line is the slanting line from the top-left corner to the bottom-right corner. The partner is on the other side of this line, at the same distance from it. The hole is near the middle of the left edge, so its partner is near the middle of the top edge.
Why the others are wrong: (b) has only one hole. (c) has the partner straight across, which needs an upright fold. (d) has the partner in the opposite position, which is a half turn.

**NV3-07. Answer: (d)**
The triangle is cut on the folded edge. The folded edge is the upright centre line of the sheet. The triangle and its partner meet on that line and make one diamond in the centre.
Why the others are wrong: (a) shows only half of the diamond. (b) has the cuts on the outer edges, but the cut was on the folded edge. (c) has two separate triangles, but the cut touched the fold, so the two halves must join.

**NV3-08. Answer: (c)**
The bottom half is folded up. The half circle is cut on the folded edge, so it opens into a full circle in the centre. The small hole at the top-left gets a partner at the bottom-left.
Why the others are wrong: (a) has no partner for the small hole. (b) has the partner at the side. (d) still has a half circle.

**NV3-09. Answer: (a)**
Two folds, so 4 layers. The corner that is cut off is the folded corner, which is the centre of the sheet. Four small triangles meet there and make a diamond. The hole near the outer corner gives one hole near each of the 4 corners.
Why the others are wrong: (b) has only 2 holes. (c) has the cuts at the outer corners and the holes near the centre, which is the reverse. (d) has only half of the diamond.

**NV3-10. Answer: (d)**
Two folds, so 4 holes. Both folds are slanting. Open fold 2 first: the hole gets a partner across the slanting line that goes from the bottom-left to the centre. That gives 2 holes in the lower-left part. Then open fold 1: both holes get partners across the other slanting line. That gives 2 more holes in the upper-right part.
Why the others are wrong: (a) and (c) have only 2 holes, as if only one fold was opened. (b) has 4 holes placed as if the folds were upright and across.

**NV3-11. Answer: (b)**
Two folds, both upright. The sheet becomes a strip of 4 layers, so each hole becomes 4 holes in a row at the same height. The holes are in mirror pairs. The top hole is far from the second fold line, so the top holes are spread out. The lower hole is near the second fold line, so the lower holes come in two close pairs.
Why the others are wrong: (a) and (c) have only 4 holes, as if only one fold was opened. In (d) the lower holes are evenly spaced, which means they were slid across and not flipped.

**NV3-12. Answer: (c)**
Fold 1 brings the left half over the right half. Fold 2 brings the bottom half up. The small square is the top-right quarter. Its left edge is the fold-1 edge, which is the upright centre line of the sheet. The triangle is cut on that edge, so it opens into a diamond on the upright centre line. Opening fold 2 gives a second diamond in the lower half. The hole becomes 4 holes.
Why the others are wrong: (a) has the cuts on the outer edges. (b) has only one diamond. (d) has holes only on the right side.


### Part B: Counting triangles

**NV3-13. Answer: 6**
The base is cut into 3 parts. Triangles with 1 part: 3. With 2 parts: 2. With 3 parts: 1. Total = 3 + 2 + 1 = 6. By the formula: 3 x 4 / 2 = 6.

**NV3-14. Answer: 8**
Small triangles: 4. Triangles made of two small ones (half of the square): 4. Total = 8.

**NV3-15. Answer: 5**
Small triangles: 4. The whole triangle: 1. Total = 5.

**NV3-16. Answer: 4**
The slanting line cuts the square into 2 big triangles. The upright line cuts a small triangle off each of them: 2 small triangles. Total = 2 + 2 = 4. The other two parts have four sides, so they are not triangles.

**NV3-17. Answer: 10**
The base is cut into 4 parts. 4 + 3 + 2 + 1 = 10. By the formula: 4 x 5 / 2 = 10.

**NV3-18. Answer: 12**
The base is cut into 3 parts, which gives 3 x 4 / 2 = 6 triangles standing on the base. The line across makes a second base, with 6 more triangles standing on it. Total = 6 x 2 = 12.

**NV3-19. Answer: 16**
Count by size. Smallest triangles: 8. Triangles made of two small ones: 4. Triangles made of four small ones (half of the square): 4. Total = 8 + 4 + 4 = 16.

**NV3-20. Answer: 13**
Each side is cut into 3 parts. Smallest triangles: 9. Triangles with sides of 2 parts: 3. The whole triangle: 1. Total = 9 + 3 + 1 = 13.

**NV3-21. Answer: 10**
The five points of the star: 5 small triangles. Then 5 large triangles, each made of two points and the middle part between them. Total = 5 + 5 = 10.

**NV3-22. Answer: 16**
The three lines cut the triangle into 6 small triangles. Count by the number of small parts.
One part: 6. Two parts: 3. Three parts (half of the big triangle): 6, because each of the 3 lines cuts the big triangle into 2 halves. All six parts: 1.
Total = 6 + 3 + 6 + 1 = 16.

**NV3-23. Answer: 18**
Each square with its two slanting lines has 8 triangles (4 small and 4 half-squares). Two squares give 16.
Then 2 large triangles lie across both squares: one with the whole top side as its base, and one with the whole bottom side as its base.
Total = 16 + 2 = 18.

**NV3-24. Answer: 30**
The base is cut into 4 parts: 4 x 5 / 2 = 10 triangles on the base. There are 2 lines across, so there are 3 bases in all. Total = 10 x 3 = 30.

**NV3-25. Answer: 27**
Each side is cut into 4 parts. Count by size.
Side of 1 part: 16 (10 pointing up and 6 pointing down).
Side of 2 parts: 7 (6 pointing up and 1 pointing down).
Side of 3 parts: 3. Side of 4 parts: 1.
Total = 16 + 7 + 3 + 1 = 27.

**NV3-26. Answer: 35**
Count by size, from the smallest. There are 5 sizes, and the counts are 5, 5, 10, 10 and 5.
The five points of the star: 5. The five thin triangles between the star and the outer sides: 5. Two parts together: 10. The large triangles of the star, and the triangles of the same size that stand on an outer side: 10. The largest triangles, each with one outer side as base and the opposite corner as top: 5.
Total = 5 + 5 + 10 + 10 + 5 = 35.


### Part C: Counting squares and rectangles

**NV3-27. Answer: 5**
Small squares: 4. The big square: 1. Total = 5.

**NV3-28. Answer: 6**
One part: 3. Two parts: 2. Three parts: 1. Total = 6. By the formula: (1 x 2 / 2) x (3 x 4 / 2) = 1 x 6 = 6.

**NV3-29. Answer: 14**
Squares of side 1: 9. Side 2: 4. Side 3: 1. Total = 9 + 4 + 1 = 14.

**NV3-30. Answer: 18**
2 rows and 3 columns. (2 x 3 / 2) x (3 x 4 / 2) = 3 x 6 = 18.

**NV3-31. Answer: 30**
2 rows and 4 columns. (2 x 3 / 2) x (4 x 5 / 2) = 3 x 10 = 30.

**NV3-32. Answer: 30**
Squares of side 1: 16. Side 2: 9. Side 3: 4. Side 4: 1. Total = 16 + 9 + 4 + 1 = 30.

**NV3-33. Answer: 20**
3 rows and 4 columns. Side 1: 3 x 4 = 12. Side 2: 2 x 3 = 6. Side 3: 1 x 2 = 2. Total = 12 + 6 + 2 = 20.

**NV3-34. Answer: 36**
3 rows and 3 columns. (3 x 4 / 2) x (3 x 4 / 2) = 6 x 6 = 36. This count includes the 14 squares.
