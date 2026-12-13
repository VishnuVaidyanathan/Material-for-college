# Progressions 2: Geometric and Harmonic Progressions

Question code: PG2

## Class and practice

Questions marked **Class** are solved in class. Questions marked **Practice** are for the student to do alone.
Solved examples 1, 3, 4, 5, 8 and 9 are done in class. The others are for self-study.

## 1. Theory

### Geometric progression (GP)

In a GP, every term is **multiplied** by the same number.

3, 6, 12, 24, 48, ... (multiplied by 2 each time)
81, 27, 9, 3, ... (multiplied by 1/3 each time)

The multiplier is called the **common ratio**, written r.

r = any term ÷ the term before it

- a = first term
- r = common ratio
- n = number of terms

In an AP we add d. In a GP we multiply by r. That is the only difference.

### The nth term

Look at 3, 6, 12, 24, ...

- 2nd term = 3 × 2
- 3rd term = 3 × 2^2
- 4th term = 3 × 2^3

To reach the nth term, r is multiplied (n − 1) times.

nth term = a × r^(n − 1)

8th term = 3 × 2^7 = 384.

### Sum of n terms

Sum = a × (r^n − 1)/(r − 1)

When r is less than 1, write it the other way so that nothing is negative:

Sum = a × (1 − r^n)/(1 − r)

Both give the same answer. Use whichever is easier.

2 + 6 + 18 + 54 + 162 + 486: a = 2, r = 3, n = 6. Sum = 2 × (729 − 1)/(3 − 1) = 728.

### Sum to infinity

Take 16 + 8 + 4 + 2 + 1 + 1/2 + ... The terms get smaller and smaller. The sum gets closer and closer to 32 but never crosses it. We say the sum to infinity is 32.

This works only when r is between −1 and 1. Then:

Sum to infinity = a/(1 − r)

16/(1 − 1/2) = 32.

If r is 1 or more, the terms do not get smaller and there is no sum to infinity.

### Finding a and r from two terms

Divide one term by the other.

3rd term = 12 and 6th term = 96. From the 3rd to the 6th, r is multiplied 3 times. So r^3 = 96/12 = 8, and r = 2. Then a = 12/2^2 = 3.

### Three numbers in GP

Take them as **a/r, a, ar**. Their product is a^3, so a comes out at once.

If a, b, c are in GP, then b^2 = ac.

### Geometric mean (GM)

The geometric mean of two positive numbers is the middle term that makes a GP.

GM of a and b = √(ab)

GM of 4 and 25 = √100 = 10. (4, 10, 25 is a GP with r = 2.5.)

### Where GPs are used

- **Doubling:** bacteria that double every hour, or a count that triples every day.
- **Bouncing ball:** a ball that rises to a fixed fraction of its last height. Every height after the first is travelled twice (up and down).
- **Recurring decimals:** 0.777... = 7/10 + 7/100 + 7/1000 + ... is a GP with r = 1/10.
- **Shapes inside shapes:** squares drawn inside squares, where each area is a fixed fraction of the last.

### Harmonic progression (HP)

A sequence is an HP if the **reciprocals** of its terms are in AP.

1/2, 1/5, 1/8, 1/11, ... is an HP, because 2, 5, 8, 11, ... is an AP.

There is no direct formula for an HP. Always:

1. Turn every term upside down to get an AP.
2. Work with the AP.
3. Turn the answer upside down again.

### Harmonic mean (HM)

HM of a and b = 2ab/(a + b)

HM of 6 and 12 = (2 × 6 × 12)/18 = 8.

The harmonic mean is the one used for average speed when the distances are equal.

### The three means together

For two different positive numbers:

- AM is the largest, GM is in the middle, HM is the smallest.
- GM^2 = AM × HM

For 6 and 12: AM = 9, HM = 8, GM^2 = 72 = 9 × 8.

## 2. Formulas and rules

### Rule 1: nth term of a GP

T_n = a × r^(n − 1)

### Rule 2: Sum of n terms of a GP

S_n = a(r^n − 1)/(r − 1) when r is more than 1
S_n = a(1 − r^n)/(1 − r) when r is less than 1

### Rule 3: Sum to infinity

S = a/(1 − r), only when r is between −1 and 1

### Rule 4: Common ratio from two terms

r^(p − q) = T_p / T_q

### Rule 5: Three numbers in GP

Take a/r, a, ar. If a, b, c are in GP, b^2 = ac.

### Rule 6: Geometric mean

GM = √(ab)

### Rule 7: Harmonic progression

The reciprocals are in AP. nth term of the HP = 1/(nth term of the AP).

### Rule 8: Harmonic mean

HM = 2ab/(a + b)

### Rule 9: The three means

AM ≥ GM ≥ HM and GM^2 = AM × HM

### Rule 10: Bouncing ball

Total distance = first height + 2 × (sum to infinity of the later heights)

## 3. Solved examples

**Example 1.** Find the 8th term of 3, 6, 12, ...

a = 3, r = 2. T_8 = 3 × 2^7 = 3 × 128 = 384.
Answer: 384

**Example 2.** Which term of 2, 6, 18, ... is 1,458?

2 × 3^(n − 1) = 1,458. 3^(n − 1) = 729 = 3^6. n = 7.
Answer: 7th term

**Example 3.** Find the sum of the first 6 terms of 2, 6, 18, ...

2 × (3^6 − 1)/(3 − 1) = 2 × 728/2 = 728.
Answer: 728

**Example 4.** Find the sum to infinity of 16 + 8 + 4 + ...

a = 16, r = 1/2. 16/(1 − 1/2) = 32.
Answer: 32

**Example 5.** The 3rd term of a GP is 12 and the 6th term is 96. Find the first term and the common ratio.

r^3 = 96/12 = 8. r = 2. a × 2^2 = 12. a = 3.
Answer: a = 3 and r = 2

**Example 6.** Three numbers are in GP. Their product is 216 and their sum is 26. Find them.

Take a/r, a, ar. a^3 = 216, so a = 6.
6/r + 6 + 6r = 26. 6r^2 − 20r + 6 = 0. 3r^2 − 10r + 3 = 0. (3r − 1)(r − 3) = 0. r = 3 or 1/3.
Both give the same three numbers.
Answer: 2, 6 and 18

**Example 7.** Find the geometric mean of 4 and 25.

√(4 × 25) = √100 = 10.
Answer: 10

**Example 8.** A ball is dropped from a height of 20 m. Each time it rebounds to half the height it fell from. Find the total distance it travels before coming to rest.

Later heights: 10 + 5 + 2.5 + ... = 10/(1 − 1/2) = 20 m. Each is travelled up and down.
Total = 20 + 2 × 20 = 60 m.
Answer: 60 m

**Example 9.** Find the 5th term of the HP 1/2, 1/5, 1/8, ...

The AP is 2, 5, 8, ... Its 5th term = 2 + 4 × 3 = 14.
Answer: 1/14

**Example 10.** Find the harmonic mean of 6 and 12.

(2 × 6 × 12)/(6 + 12) = 144/18 = 8.
Answer: 8

## 4. Practice questions

| No. | Level | Use | Question |
|---|---|---|---|
| PG2-01 | Easy | Practice | Find the next term of 5, 10, 20, 40, ... |
| PG2-02 | Easy | Practice | Find the common ratio of 81, 27, 9, ... |
| PG2-03 | Easy | Practice | Find the 6th term of 1, 2, 4, ... |
| PG2-04 | Easy | Practice | Find the 5th term of 2, 6, 18, ... |
| PG2-05 | Easy | Practice | Find the geometric mean of 4 and 9. |
| PG2-06 | Easy | Practice | 3, x and 27 are in GP, and x is positive. Find x. |
| PG2-07 | Easy | Practice | Find the harmonic mean of 2 and 6. |
| PG2-08 | Easy | Practice | Find the next term of the HP 1/3, 1/5, 1/7, ... |
| PG2-09 | Medium | Practice | Find the 10th term of 1, 2, 4, ... |
| PG2-10 | Medium | Practice | Which term of 3, 6, 12, ... is 768? |
| PG2-11 | Medium | Practice | Find the 7th term of 64, 32, 16, ... |
| PG2-12 | Medium | Class | Find the sum of the first 8 terms of 1, 2, 4, ... |
| PG2-13 | Medium | Practice | Find the sum of the first 5 terms of 3, 9, 27, ... |
| PG2-14 | Medium | Class | Find the sum of the first 6 terms of 32, 16, 8, ... |
| PG2-15 | Medium | Practice | Find the sum to infinity of 9 + 3 + 1 + ... |
| PG2-16 | Medium | Class | Find the sum to infinity of 1 − 1/2 + 1/4 − 1/8 + ... |
| PG2-17 | Medium | Practice | The 2nd term of a GP is 6 and the 5th term is 162. Find the 7th term. |
| PG2-18 | Medium | Practice | Put 2 geometric means between 3 and 81. |
| PG2-19 | Medium | Practice | A GP has first term 5, common ratio 2 and last term 320. How many terms does it have? |
| PG2-20 | Medium | Practice | Find the 4th term of the HP 1/4, 1/7, 1/10, ... |
| PG2-21 | Medium | Practice | Find the harmonic mean of 4 and 12. |
| PG2-22 | Medium | Class | The arithmetic mean of two numbers is 10 and their geometric mean is 8. Find their harmonic mean. |
| PG2-23 | Medium | Practice | The number of bacteria in a dish doubles every hour. There are 50 at the start. How many are there after 8 hours? |
| PG2-24 | Medium | Class | Write 0.777... as a fraction, using the sum of a GP. |
| PG2-25 | Medium | Practice | The 3rd term of a GP is 2. Find the product of its first 5 terms. |
| PG2-26 | Hard | Practice | Three numbers are in GP. Their product is 512 and their sum is 28. Find them. |
| PG2-27 | Hard | Class | How many terms of 3, 6, 12, ... add up to 381? |
| PG2-28 | Hard | Practice | The sum to infinity of a GP is 12 and its first term is 8. Find the common ratio. |
| PG2-29 | Hard | Class | A ball is dropped from a height of 54 m. Each time it rebounds to 2/3 of the height it fell from. Find the total distance it travels before coming to rest. |
| PG2-30 | Hard | Practice | The arithmetic mean of two numbers is 13 and their geometric mean is 12. Find the numbers. |
| PG2-31 | Hard | Practice | Write 0.363636... as a fraction. |
| PG2-32 | Hard | Practice | The 4th term of a GP is 8 and the 10th term is 512. Find the 7th term. (All terms are positive.) |
| PG2-33 | Hard | Class | In a GP, the sum of the first 3 terms is 26 and the sum of the first 6 terms is 728. Find the first term and the common ratio. |
| PG2-34 | Hard | Practice | The 3rd term of an HP is 1/7 and the 7th term is 1/15. Find the 10th term. |
| PG2-35 | Hard | Practice | A square has side 16 cm. A second square is made by joining the midpoints of its sides. A third square is made the same way from the second, and so on for ever. Find the sum of the areas of all the squares. |
| PG2-36 | Hard | Practice | Three numbers are in GP. Their sum is 21 and the sum of their squares is 189. Find them. |
| PG2-37 | Hard | Practice | One grain of rice is put on the first square of a board, 2 on the second, 4 on the third and so on, doubling each time. How many grains are there on the first 10 squares in all? |

## 5. Answers

**PG2-01. Answer: 80**
r = 2. 40 × 2 = 80.

**PG2-02. Answer: 1/3**
27/81 = 1/3.

**PG2-03. Answer: 32**
1 × 2^5 = 32.

**PG2-04. Answer: 162**
2 × 3^4 = 162.

**PG2-05. Answer: 6**
√36 = 6.

**PG2-06. Answer: 9**
x^2 = 3 × 27 = 81.

**PG2-07. Answer: 3**
(2 × 2 × 6)/8 = 3.

**PG2-08. Answer: 1/9**
The AP is 3, 5, 7, 9.

**PG2-09. Answer: 512**
2^9 = 512.

**PG2-10. Answer: 9th term**
3 × 2^(n − 1) = 768. 2^(n − 1) = 256 = 2^8. n = 9.

**PG2-11. Answer: 1**
64 × (1/2)^6 = 64/64 = 1.

**PG2-12. Answer: 255**
(2^8 − 1)/(2 − 1) = 255.

**PG2-13. Answer: 363**
3 × (3^5 − 1)/2 = 3 × 242/2 = 363.

**PG2-14. Answer: 63**
32 × (1 − 1/64)/(1/2) = 64 × 63/64 = 63. Check: 32 + 16 + 8 + 4 + 2 + 1 = 63.

**PG2-15. Answer: 27/2**
9/(1 − 1/3) = 9 × 3/2 = 27/2.

**PG2-16. Answer: 2/3**
a = 1, r = −1/2. 1/(1 + 1/2) = 2/3.

**PG2-17. Answer: 1,458**
r^3 = 162/6 = 27. r = 3. a = 2. T_7 = 2 × 3^6 = 1,458.

**PG2-18. Answer: 9 and 27**
The GP has 4 terms. r^3 = 81/3 = 27. r = 3.

**PG2-19. Answer: 7**
5 × 2^(n − 1) = 320. 2^(n − 1) = 64 = 2^6. n = 7.

**PG2-20. Answer: 1/13**
The AP is 4, 7, 10, 13.

**PG2-21. Answer: 6**
(2 × 4 × 12)/16 = 6.

**PG2-22. Answer: 6.4**
GM^2 = AM × HM. 64 = 10 × HM. HM = 6.4.

**PG2-23. Answer: 12,800**
50 × 2^8 = 50 × 256 = 12,800.

**PG2-24. Answer: 7/9**
a = 7/10, r = 1/10. (7/10)/(9/10) = 7/9.

**PG2-25. Answer: 32**
The terms are a/r^2, a/r, a, ar, ar^2 with a = 2. The r's cancel. Product = a^5 = 32.

**PG2-26. Answer: 4, 8 and 16**
a^3 = 512, a = 8. 8/r + 8 + 8r = 28. 2r^2 − 5r + 2 = 0. (2r − 1)(r − 2) = 0. r = 2.

**PG2-27. Answer: 7**
3 × (2^n − 1) = 381. 2^n = 128. n = 7.

**PG2-28. Answer: 1/3**
8/(1 − r) = 12. 1 − r = 2/3. r = 1/3.

**PG2-29. Answer: 270 m**
Later heights: 36 + 24 + 16 + ... = 36/(1 − 2/3) = 108 m. Total = 54 + 2 × 108 = 270 m.

**PG2-30. Answer: 18 and 8**
Sum = 26 and product = 144. The numbers are 18 and 8.

**PG2-31. Answer: 4/11**
a = 36/100, r = 1/100. (36/100)/(99/100) = 36/99 = 4/11.

**PG2-32. Answer: 64**
The 4th, 7th and 10th terms are equally spaced, so they are in GP. (T_7)^2 = 8 × 512 = 4,096. T_7 = 64.

**PG2-33. Answer: a = 2 and r = 3**
S_6 / S_3 = (r^6 − 1)/(r^3 − 1) = r^3 + 1 = 728/26 = 28. r^3 = 27. r = 3.
a × (27 − 1)/2 = 26. a = 2.

**PG2-34. Answer: 1/21**
In the AP, T_3 = 7 and T_7 = 15. 4d = 8, d = 2, a = 3. T_10 = 3 + 18 = 21.

**PG2-35. Answer: 512 sq cm**
Each new square has half the area of the one before. Areas: 256 + 128 + 64 + ... = 256/(1 − 1/2) = 512.

**PG2-36. Answer: 3, 6 and 12**
Take a, ar, ar^2. a(1 + r + r^2) = 21 and a^2(1 + r^2 + r^4) = 189.
Since 1 + r^2 + r^4 = (1 + r + r^2)(1 − r + r^2), dividing gives a(1 − r + r^2) = 9.
Add the two: 2a(1 + r^2) = 30. Subtract: 2ar = 12. So a(1 + r^2) = 15 and ar = 6.
(1 + r^2)/r = 5/2. 2r^2 − 5r + 2 = 0. r = 2. a = 3.

**PG2-37. Answer: 1,023**
a = 1, r = 2, n = 10. 2^10 − 1 = 1,023.
