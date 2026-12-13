# Permutation and Combination 4: Combinations

Question code: PN4

## Class and practice

Questions marked **Class** are solved in class. Questions marked **Practice** are for the student to do alone.
Solved examples 2, 3, 4, 5, 7 and 8 are done in class. The others are for self-study.

## 1. Theory

### What a combination is

A **combination** is a **selection**. Things are chosen, and the order does not matter.

Take three letters A, B and C. Choose two of them:

AB, AC, BC

There are 3 selections. AB and BA are the **same** selection, because the same two letters are chosen.

Compare with the permutations chapter. There, AB and BA were different, and the count was 6.

### Permutation or combination?

Ask one question: **does the order matter?**

| Order matters (permutation) | Order does not matter (combination) |
|---|---|
| Arranging people in a row | Choosing a team or a committee |
| First, second and third prize | Choosing 3 prize winners of equal prizes |
| Captain and vice-captain | Choosing 2 players |
| Forming numbers and words | Handshakes, lines, triangles |

### The notation nCr

The number of ways to choose r things from n different things is written **nCr**.

Choose r things in order: nPr ways. But each selection of r things has been counted r! times, once for every order. So divide by r!.

nCr = nPr / r!

5C2 = (5 × 4) / (2 × 1) = 10.
7C3 = (7 × 6 × 5) / (3 × 2 × 1) = 35.

Write r numbers going down from n on top. Write r! below.

### A useful shortcut

Choosing 8 people out of 10 to take is the same as choosing 2 people out of 10 to leave behind.

nCr = nC(n − r)

10C8 = 10C2 = (10 × 9) / 2 = 45. Use this whenever r is more than half of n.

### Committees from two groups

To choose 2 men **and** 3 women, choose the men, choose the women, and **multiply**.

If there are several possible cases (2 women **or** 3 women **or** 4 women), find each case and **add**.

### "At least" and "at most"

"At least one woman" means 1 or 2 or 3 or more women. Adding all the cases is long. The quick way:

At least one = total − none

For "at least 2" or "at most 1", add the cases that are allowed, or subtract the cases that are not allowed, whichever is shorter.

### A particular person included or left out

- A particular person is **always included**: that place is already taken. Choose the remaining (r − 1) from the other (n − 1).
- A particular person is **never included**: remove that person. Choose all r from the other (n − 1).

### Handshakes, lines and triangles

A handshake needs 2 people. So n people give nC2 handshakes, if every pair shakes hands once.

![5 people, every pair shakes hands once](handshakes.svg)

The same idea works in geometry:

- A line needs 2 points: nC2 lines.
- A triangle needs 3 points: nC3 triangles.

This is true only when no three points are in one straight line. If k of the points are on one straight line (collinear), those k points give only 1 line and no triangle. So correct the count:

- Lines = nC2 − kC2 + 1
- Triangles = nC3 − kC3

### Choose first, then arrange

Some questions need both steps. To form a word with 2 vowels and 3 consonants, first choose the letters (combination), then arrange the 5 chosen letters (5!).

## 2. Formulas and rules

### Rule 1: The formula

nCr = n! / (r! × (n − r)!) = nPr / r!

### Rule 2: Special values

- nC0 = 1 and nCn = 1
- nC1 = n
- nCr = nC(n − r)
- If nCa = nCb and a is not equal to b, then a + b = n

### Rule 3: Two groups

Choosing a from one group AND b from another: multiply. Different cases: add.

### Rule 4: At least one

At least one = total − none

### Rule 5: A particular thing

- Always included: (n − 1)C(r − 1)
- Never included: (n − 1)Cr

### Rule 6: Handshakes and matches

n people, every pair once: nC2 = n(n − 1) / 2

### Rule 7: Points, lines and triangles

n points, no three in a line: nC2 lines and nC3 triangles.
With k points in one line: nC2 − kC2 + 1 lines and nC3 − kC3 triangles.

### Rule 8: Diagonals of a polygon

A polygon with n sides has n(n − 3) / 2 diagonals.

### Rule 9: Parallelograms

m parallel lines crossing n other parallel lines form mC2 × nC2 parallelograms.

## 3. Solved examples

**Example 1.** Find 5C2, 7C3 and 10C8.

5C2 = (5 × 4) / 2 = 10. 7C3 = (7 × 6 × 5) / 6 = 35. 10C8 = 10C2 = (10 × 9) / 2 = 45.
Answer: 10, 35 and 45

**Example 2.** In how many ways can 3 students be chosen from 8 students?

Order does not matter. 8C3 = (8 × 7 × 6) / 6 = 56.
Answer: 56

**Example 3.** A committee of 2 men and 3 women is to be formed from 5 men and 6 women. In how many ways can it be formed?

Men: 5C2 = 10. Women: 6C3 = 20. 10 × 20 = 200.
Answer: 200

**Example 4.** A committee of 4 is to be formed from 5 men and 4 women. In how many ways can it be formed with at least one woman?

Total = 9C4 = 126. No woman (all men) = 5C4 = 5. 126 − 5 = 121.
Answer: 121

**Example 5.** A committee of 5 is to be formed from 6 men and 4 women. In how many ways can it be formed with at least 2 women?

2 women, 3 men: 4C2 × 6C3 = 6 × 20 = 120.
3 women, 2 men: 4C3 × 6C2 = 4 × 15 = 60.
4 women, 1 man: 4C4 × 6C1 = 1 × 6 = 6.
Total = 120 + 60 + 6 = 186.
Answer: 186

**Example 6.** A team of 5 is chosen from 9 players. In how many ways can it be chosen if a particular player is (a) always included, (b) never included?

(a) Choose 4 more from the other 8: 8C4 = 70.
(b) Choose all 5 from the other 8: 8C5 = 8C3 = 56.
Answer: (a) 70 (b) 56

**Example 7.** 12 people are at a meeting. Each person shakes hands once with every other person. How many handshakes are there?

12C2 = (12 × 11) / 2 = 66.
Answer: 66

**Example 8.** There are 10 points on a page. 4 of them are in one straight line. No other three points are in a line. How many (a) triangles, (b) straight lines can be drawn through these points?

(a) 10C3 − 4C3 = 120 − 4 = 116.
(b) 10C2 − 4C2 + 1 = 45 − 6 + 1 = 40.
Answer: (a) 116 (b) 40

**Example 9.** If nC2 = 36, find n.

n(n − 1) / 2 = 36. n(n − 1) = 72 = 9 × 8. So n = 9.
Answer: 9

**Example 10.** How many words can be formed with 2 vowels and 3 consonants, chosen from 4 different vowels and 5 different consonants?

Choose the vowels: 4C2 = 6. Choose the consonants: 5C3 = 10. Arrange the 5 letters: 5! = 120.
6 × 10 × 120 = 7,200.
Answer: 7,200

## 4. Practice questions

| No. | Level | Use | Question |
|---|---|---|---|
| PN4-01 | Easy | Practice | Find 6C2. |
| PN4-02 | Easy | Practice | Find 8C3. |
| PN4-03 | Easy | Practice | Find 9C7. |
| PN4-04 | Easy | Practice | Find 12C1. |
| PN4-05 | Easy | Practice | In how many ways can 2 fruits be chosen from 7 different fruits? |
| PN4-06 | Easy | Practice | In how many ways can 4 books be chosen from 6 different books? |
| PN4-07 | Easy | Practice | 8 people each shake hands once with every other person. How many handshakes are there? |
| PN4-08 | Easy | Practice | Find 20C18. |
| PN4-09 | Medium | Class | A committee of 3 men and 2 women is to be formed from 7 men and 5 women. In how many ways can it be formed? |
| PN4-10 | Medium | Practice | In how many ways can 2 boys and 2 girls be chosen from 6 boys and 5 girls? |
| PN4-11 | Medium | Practice | If nC2 = 45, find n. |
| PN4-12 | Medium | Practice | If nC4 = nC6, find n. |
| PN4-13 | Medium | Practice | How many diagonals does a polygon with 8 sides have? |
| PN4-14 | Medium | Practice | There are 9 points on a page, and no three of them are in a straight line. How many straight lines can be drawn through them? |
| PN4-15 | Medium | Practice | There are 8 points on a circle. How many triangles can be drawn with these points as corners? |
| PN4-16 | Medium | Class | A team of 4 is chosen from 10 players. In how many ways can it be chosen if a particular player is always included? |
| PN4-17 | Medium | Practice | A team of 4 is chosen from 10 players. In how many ways can it be chosen if a particular player is never included? |
| PN4-18 | Medium | Practice | A student must answer any 5 of the 8 questions in a test. In how many ways can the questions be chosen? |
| PN4-19 | Medium | Practice | A box has 5 different red pens and 4 different blue pens. In how many ways can 2 red pens and 1 blue pen be chosen? |
| PN4-20 | Medium | Class | A committee of 3 is to be formed from 5 men and 4 women. In how many ways can it be formed with at least one woman? |
| PN4-21 | Medium | Practice | 9 teams play in a tournament. Each team plays every other team once. How many matches are played? |
| PN4-22 | Medium | Practice | At a party, every person shook hands once with every other person. There were 66 handshakes. How many people were at the party? |
| PN4-23 | Medium | Class | In how many ways can a captain and a vice-captain be chosen from 11 players? |
| PN4-24 | Hard | Class | A committee of 5 is to be formed from 7 men and 5 women. In how many ways can it be formed with at least 3 women? |
| PN4-25 | Hard | Practice | A committee of 4 is to be formed from 6 men and 5 women. In how many ways can it be formed with at most 1 woman? |
| PN4-26 | Hard | Class | There are 12 points on a page. 5 of them are in one straight line, and no other three are in a line. How many triangles can be drawn with these points as corners? |
| PN4-27 | Hard | Practice | There are 12 points on a page. 5 of them are in one straight line, and no other three are in a line. How many straight lines can be drawn through these points? |
| PN4-28 | Hard | Practice | A polygon has 35 diagonals. How many sides does it have? |
| PN4-29 | Hard | Class | A question paper has Part A with 5 questions and Part B with 5 questions. A student must answer 6 questions, with at least 2 from each part. In how many ways can the questions be chosen? |
| PN4-30 | Hard | Practice | How many words can be formed with 2 consonants and 2 vowels, chosen from 5 different consonants and 3 different vowels? |
| PN4-31 | Hard | Practice | A team of 5 is chosen from 8 players. Two particular players will play only if both are chosen. In how many ways can the team be chosen? |
| PN4-32 | Hard | Class | A committee of 4 is chosen from 9 people. Two particular people refuse to be on the committee together. In how many ways can the committee be chosen? |
| PN4-33 | Hard | Practice | 5 parallel lines are crossed by 4 other parallel lines. How many parallelograms are formed? |
| PN4-34 | Hard | Practice | A cricket team of 11 is chosen from 14 players, of whom 5 are bowlers. In how many ways can the team be chosen with at least 4 bowlers? |
| PN4-35 | Hard | Practice | At a party, every person gave a card to every other person. 90 cards were given in all. How many people were at the party? |

## 5. Answers

**PN4-01. Answer: 15**
(6 × 5) / 2 = 15.

**PN4-02. Answer: 56**
(8 × 7 × 6) / 6 = 56.

**PN4-03. Answer: 36**
9C7 = 9C2 = (9 × 8) / 2 = 36.

**PN4-04. Answer: 12**
nC1 = n.

**PN4-05. Answer: 21**
7C2 = (7 × 6) / 2 = 21.

**PN4-06. Answer: 15**
6C4 = 6C2 = 15.

**PN4-07. Answer: 28**
8C2 = (8 × 7) / 2 = 28.

**PN4-08. Answer: 190**
20C18 = 20C2 = (20 × 19) / 2 = 190.

**PN4-09. Answer: 350**
7C3 × 5C2 = 35 × 10 = 350.

**PN4-10. Answer: 150**
6C2 × 5C2 = 15 × 10 = 150.

**PN4-11. Answer: 10**
n(n − 1) = 90 = 10 × 9.

**PN4-12. Answer: 10**
nCa = nCb means a + b = n. 4 + 6 = 10.

**PN4-13. Answer: 20**
8 × (8 − 3) / 2 = 8 × 5 / 2 = 20.

**PN4-14. Answer: 36**
9C2 = (9 × 8) / 2 = 36.

**PN4-15. Answer: 56**
No three points on a circle are in a line. 8C3 = 56.

**PN4-16. Answer: 84**
Choose 3 more from the other 9: 9C3 = (9 × 8 × 7) / 6 = 84.

**PN4-17. Answer: 126**
Choose all 4 from the other 9: 9C4 = (9 × 8 × 7 × 6) / 24 = 126.

**PN4-18. Answer: 56**
8C5 = 8C3 = 56.

**PN4-19. Answer: 40**
5C2 × 4C1 = 10 × 4 = 40.

**PN4-20. Answer: 74**
Total = 9C3 = 84. No woman = 5C3 = 10. 84 − 10 = 74.

**PN4-21. Answer: 36**
A match needs 2 teams. 9C2 = 36.

**PN4-22. Answer: 12**
n(n − 1) / 2 = 66. n(n − 1) = 132 = 12 × 11.

**PN4-23. Answer: 110**
The two posts are different, so order matters. This is a permutation: 11P2 = 11 × 10 = 110.

**PN4-24. Answer: 246**
3 women, 2 men: 5C3 × 7C2 = 10 × 21 = 210.
4 women, 1 man: 5C4 × 7C1 = 5 × 7 = 35.
5 women: 5C5 = 1.
Total = 210 + 35 + 1 = 246.

**PN4-25. Answer: 115**
No woman: 6C4 = 15.
1 woman, 3 men: 5C1 × 6C3 = 5 × 20 = 100.
Total = 15 + 100 = 115.

**PN4-26. Answer: 210**
12C3 − 5C3 = 220 − 10 = 210.

**PN4-27. Answer: 57**
12C2 − 5C2 + 1 = 66 − 10 + 1 = 57.

**PN4-28. Answer: 10**
n(n − 3) / 2 = 35. n(n − 3) = 70 = 10 × 7.

**PN4-29. Answer: 200**
2 from A and 4 from B: 5C2 × 5C4 = 10 × 5 = 50.
3 from A and 3 from B: 5C3 × 5C3 = 10 × 10 = 100.
4 from A and 2 from B: 5C4 × 5C2 = 5 × 10 = 50.
Total = 50 + 100 + 50 = 200.

**PN4-30. Answer: 720**
Choose: 5C2 × 3C2 = 10 × 3 = 30. Arrange the 4 letters: 4! = 24. 30 × 24 = 720.

**PN4-31. Answer: 26**
Both chosen: choose 3 more from the other 6: 6C3 = 20.
Both left out: choose all 5 from the other 6: 6C5 = 6.
Total = 20 + 6 = 26.

**PN4-32. Answer: 105**
Total = 9C4 = 126. Both on the committee: choose 2 more from the other 7: 7C2 = 21. 126 − 21 = 105.

**PN4-33. Answer: 60**
A parallelogram needs 2 lines from each set. 5C2 × 4C2 = 10 × 6 = 60.

**PN4-34. Answer: 264**
There are 5 bowlers and 9 others.
4 bowlers, 7 others: 5C4 × 9C7 = 5 × 36 = 180.
5 bowlers, 6 others: 5C5 × 9C6 = 1 × 84 = 84.
Total = 180 + 84 = 264.

**PN4-35. Answer: 10**
A gives B a card and B gives A a card. These are two different cards, so order matters. n(n − 1) = 90 = 10 × 9.
