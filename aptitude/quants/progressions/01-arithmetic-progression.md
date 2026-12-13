# Progressions 1: Arithmetic Progression

Question code: PG1

## Class and practice

Questions marked **Class** are solved in class. Questions marked **Practice** are for the student to do alone.
Solved examples 1, 2, 3, 5, 6 and 9 are done in class. The others are for self-study.

## 1. Theory

### What a progression is

A **sequence** is a list of numbers in a fixed order. Each number is called a **term**.

A **progression** is a sequence that follows a rule.

### Arithmetic progression (AP)

In an AP, the same number is **added** every time.

3, 7, 11, 15, 19, ... (4 is added each time)
20, 17, 14, 11, ... (−3 is added each time)

The number added is called the **common difference**, written d.

d = any term − the term before it

- a = first term
- d = common difference
- n = number of terms
- l = last term

d can be positive (the terms go up), negative (the terms go down) or zero.

### The nth term

Look at 3, 7, 11, 15, ...

- 2nd term = 3 + 1 × 4
- 3rd term = 3 + 2 × 4
- 4th term = 3 + 3 × 4

To reach the nth term, d is added (n − 1) times. Not n times.

nth term = a + (n − 1)d

20th term = 3 + 19 × 4 = 79.

### Number of terms

If the first and last terms are known:

n = (last − first)/d + 1

Do not forget the + 1. From 5 to 95 in steps of 3: (95 − 5)/3 + 1 = 31 terms.

This is used for questions like "how many numbers between 100 and 500 are divisible by 7?" Those numbers form an AP with d = 7. Find the first one and the last one, then use the formula.

### Sum of the terms

Take 1 + 2 + 3 + ... + 10. Pair the first with the last: 1 + 10 = 11. The second with the second-last: 2 + 9 = 11. Every pair gives 11. There are 5 pairs. Sum = 55.

So the sum is (number of terms) × (average of the first and last terms).

Sum = n/2 × (first + last)

When the last term is not known, put last = a + (n − 1)d:

Sum = n/2 × (2a + (n − 1)d)

### Finding a and d from two terms

If two terms are given, subtract to find d.

5th term = 17 and 11th term = 41. From the 5th to the 11th, d is added 6 times. So 6d = 41 − 17 = 24, and d = 4. Then a = 17 − 4 × 4 = 1.

### Three numbers in AP

When three numbers in AP are needed, take them as **a − d, a, a + d**. Their sum is 3a, so a comes out at once.

For four numbers, take a − 3d, a − d, a + d, a + 3d. Their sum is 4a. (Here the common difference is 2d.)

If a, b, c are in AP, then 2b = a + c.

### Arithmetic mean (AM)

The arithmetic mean of two numbers is their average. It is the middle term that makes an AP.

AM of a and b = (a + b)/2

To put several means between two numbers, treat it as an AP. To put 3 means between 4 and 20, the AP has 5 terms: 4, _, _, _, 20. So 4d = 16 and d = 4. The means are 8, 12, 16.

### The nth term from the sum

If a formula for the sum of n terms (S_n) is given:

nth term = S_n − S_(n − 1)

The first term is S_1.

## 2. Formulas and rules

### Rule 1: nth term

T_n = a + (n − 1)d

### Rule 2: Number of terms

n = (l − a)/d + 1

### Rule 3: Sum when the last term is known

S_n = n/2 × (a + l)

### Rule 4: Sum when the last term is not known

S_n = n/2 × (2a + (n − 1)d)

### Rule 5: Common difference from two terms

d = (T_p − T_q)/(p − q)

### Rule 6: Three numbers in AP

Take a − d, a, a + d. If a, b, c are in AP, 2b = a + c.

### Rule 7: Arithmetic mean

AM = (a + b)/2

### Rule 8: Term from the sum

T_n = S_n − S_(n − 1)

### Rule 9: A useful result

In an AP, if m times the mth term equals n times the nth term, then the (m + n)th term is 0.

## 3. Solved examples

**Example 1.** Find the 20th term of 3, 7, 11, ...

a = 3, d = 4. T_20 = 3 + 19 × 4 = 79.
Answer: 79

**Example 2.** Which term of 5, 8, 11, ... is 95?

n = (95 − 5)/3 + 1 = 31.
Answer: 31st term

**Example 3.** How many numbers between 100 and 500 are divisible by 7?

First: 105. Last: 497. n = (497 − 105)/7 + 1 = 56 + 1 = 57.
Answer: 57

**Example 4.** Find the sum of the first 20 terms of 2, 5, 8, ...

a = 2, d = 3. S = 20/2 × (2 × 2 + 19 × 3) = 10 × 61 = 610.
Answer: 610

**Example 5.** Find 7 + 11 + 15 + ... + 83.

n = (83 − 7)/4 + 1 = 20. Sum = 20/2 × (7 + 83) = 10 × 90 = 900.
Answer: 900

**Example 6.** The 5th term of an AP is 17 and the 11th term is 41. Find the 20th term.

6d = 41 − 17 = 24. d = 4. a = 17 − 16 = 1. T_20 = 1 + 19 × 4 = 77.
Answer: 77

**Example 7.** Three numbers are in AP. Their sum is 24 and their product is 440. Find them.

Take a − d, a, a + d. 3a = 24, so a = 8.
(8 − d) × 8 × (8 + d) = 440. 64 − d^2 = 55. d^2 = 9. d = 3.
Answer: 5, 8 and 11

**Example 8.** A man saves ₹100 in the first month and ₹50 more in every next month. How much does he save in 12 months?

a = 100, d = 50, n = 12. S = 12/2 × (200 + 11 × 50) = 6 × 750 = 4,500.
Answer: ₹4,500

**Example 9.** The sum of the first n terms of an AP is 3n^2 + 2n. Find the 10th term.

T_10 = S_10 − S_9 = (300 + 20) − (243 + 18) = 320 − 261 = 59.
Answer: 59

**Example 10.** Put 3 arithmetic means between 4 and 20.

The AP has 5 terms. 4d = 20 − 4 = 16. d = 4.
Answer: 8, 12 and 16

## 4. Practice questions

| No. | Level | Use | Question |
|---|---|---|---|
| PG1-01 | Easy | Practice | Find the next term of 4, 9, 14, 19, ... |
| PG1-02 | Easy | Practice | Find the common difference of 20, 17, 14, ... |
| PG1-03 | Easy | Practice | Find the 10th term of 2, 5, 8, ... |
| PG1-04 | Easy | Practice | Find the 15th term of 7, 11, 15, ... |
| PG1-05 | Easy | Practice | Find the sum of the first 10 terms of 5, 10, 15, ... |
| PG1-06 | Easy | Practice | Find the arithmetic mean of 7 and 19. |
| PG1-07 | Easy | Practice | 5, x and 13 are in AP. Find x. |
| PG1-08 | Easy | Practice | Find the 12th term of 50, 46, 42, ... |
| PG1-09 | Medium | Practice | Which term of 3, 8, 13, ... is 98? |
| PG1-10 | Medium | Practice | How many terms are there in 7, 13, 19, ..., 205? |
| PG1-11 | Medium | Class | How many two-digit numbers are divisible by 6? |
| PG1-12 | Medium | Practice | How many numbers from 1 to 200 are divisible by 9? |
| PG1-13 | Medium | Practice | Find the sum of the first 25 terms of 3, 7, 11, ... |
| PG1-14 | Medium | Practice | Find 4 + 9 + 14 + ... + 99. |
| PG1-15 | Medium | Class | Find the sum of all two-digit odd numbers. |
| PG1-16 | Medium | Practice | Find the sum of the first 30 multiples of 4. |
| PG1-17 | Medium | Practice | The 3rd term of an AP is 12 and the 7th term is 28. Find the 15th term. |
| PG1-18 | Medium | Practice | The first term of an AP is 5, the last term is 45 and the sum is 400. Find the number of terms. |
| PG1-19 | Medium | Practice | How many terms of 2, 5, 8, ... are less than 100? |
| PG1-20 | Medium | Class | Which term of 40, 37, 34, ... is the first negative term? |
| PG1-21 | Medium | Practice | Put 4 arithmetic means between 3 and 23. |
| PG1-22 | Medium | Practice | Three numbers are in AP. Their sum is 27 and their product is 648. Find them. |
| PG1-23 | Medium | Practice | A hall has 15 rows of seats. The first row has 20 seats and each next row has 2 more. How many seats are there in all? |
| PG1-24 | Medium | Practice | A clock strikes once at 1 o'clock, twice at 2 o'clock and so on. How many times does it strike in 12 hours? |
| PG1-25 | Medium | Practice | The nth term of an AP is 4n + 3. Find the sum of its first 10 terms. |
| PG1-26 | Hard | Class | Find the sum of all numbers between 100 and 300 that are divisible by 7. |
| PG1-27 | Hard | Practice | Find the sum of all numbers from 1 to 100 that are not divisible by 5. |
| PG1-28 | Hard | Class | How many terms of 9, 12, 15, ... add up to 306? |
| PG1-29 | Hard | Practice | The sum of the first n terms of an AP is 2n^2 + 3n. Find the 10th term. |
| PG1-30 | Hard | Practice | The sum of the first n terms of an AP is n^2 + 4n. Find the common difference. |
| PG1-31 | Hard | Class | In an AP, 4 times the 4th term is equal to 9 times the 9th term. Find the 13th term. |
| PG1-32 | Hard | Practice | The sum of the first 5 terms of an AP is 55 and the sum of the first 10 terms is 235. Find the 20th term. |
| PG1-33 | Hard | Practice | The angles of a triangle are in AP. The smallest angle is 40 degrees. Find the largest angle. |
| PG1-34 | Hard | Class | A loan of ₹3,250 is repaid in monthly instalments. The first instalment is ₹20 and each next instalment is ₹15 more. In how many months is the loan repaid? |
| PG1-35 | Hard | Practice | Four numbers are in AP. Their sum is 32 and the sum of their squares is 276. Find them. |
| PG1-36 | Hard | Class | In an AP, the sum of the 3rd term and the 9th term is 8. Find the sum of the first 11 terms. |
| PG1-37 | Hard | Practice | The 7th term of an AP is 12 and the 12th term is 7. Find the 19th term. |
| PG1-38 | Hard | Practice | 200 logs are stacked in rows. The bottom row has 20 logs, the next row 19, the next 18 and so on. How many rows are there? |

## 5. Answers

**PG1-01. Answer: 24**
d = 5. 19 + 5 = 24.

**PG1-02. Answer: −3**
17 − 20 = −3.

**PG1-03. Answer: 29**
2 + 9 × 3 = 29.

**PG1-04. Answer: 63**
7 + 14 × 4 = 63.

**PG1-05. Answer: 275**
10th term = 50. Sum = 10/2 × (5 + 50) = 275.

**PG1-06. Answer: 13**
(7 + 19)/2 = 13.

**PG1-07. Answer: 9**
2x = 5 + 13 = 18.

**PG1-08. Answer: 6**
50 + 11 × (−4) = 6.

**PG1-09. Answer: 20th term**
(98 − 3)/5 + 1 = 20.

**PG1-10. Answer: 34**
(205 − 7)/6 + 1 = 33 + 1 = 34.

**PG1-11. Answer: 15**
First: 12. Last: 96. (96 − 12)/6 + 1 = 15.

**PG1-12. Answer: 22**
First: 9. Last: 198. (198 − 9)/9 + 1 = 22.

**PG1-13. Answer: 1,275**
25/2 × (2 × 3 + 24 × 4) = 25/2 × 102 = 1,275.

**PG1-14. Answer: 1,030**
n = (99 − 4)/5 + 1 = 20. Sum = 10 × (4 + 99) = 1,030.

**PG1-15. Answer: 2,475**
11, 13, ..., 99. n = (99 − 11)/2 + 1 = 45. Sum = 45/2 × 110 = 2,475.

**PG1-16. Answer: 1,860**
4, 8, ..., 120. Sum = 30/2 × (4 + 120) = 15 × 124 = 1,860.

**PG1-17. Answer: 60**
4d = 28 − 12 = 16. d = 4. a = 12 − 8 = 4. T_15 = 4 + 14 × 4 = 60.

**PG1-18. Answer: 16**
n/2 × (5 + 45) = 400. 25n = 400. n = 16.

**PG1-19. Answer: 33**
The last term below 100 is 98. n = (98 − 2)/3 + 1 = 33.

**PG1-20. Answer: 15th term**
T_n = 40 − 3(n − 1). The 14th term is 40 − 39 = 1. The 15th term is −2.

**PG1-21. Answer: 7, 11, 15 and 19**
The AP has 6 terms. 5d = 20. d = 4.

**PG1-22. Answer: 6, 9 and 12**
3a = 27, a = 9. 9 × (81 − d^2) = 648. 81 − d^2 = 72. d = 3.

**PG1-23. Answer: 510**
15/2 × (2 × 20 + 14 × 2) = 15/2 × 68 = 510.

**PG1-24. Answer: 78**
1 + 2 + ... + 12 = 12/2 × 13 = 78.

**PG1-25. Answer: 250**
T_1 = 7 and T_10 = 43. Sum = 10/2 × (7 + 43) = 250.

**PG1-26. Answer: 5,586**
First: 105. Last: 294. n = (294 − 105)/7 + 1 = 28. Sum = 28/2 × 399 = 5,586.

**PG1-27. Answer: 4,000**
Sum of 1 to 100 = 5,050. Multiples of 5: 5 + 10 + ... + 100 = 20/2 × 105 = 1,050. 5,050 − 1,050 = 4,000.

**PG1-28. Answer: 12**
n/2 × (18 + 3(n − 1)) = 306. n(3n + 15) = 612. n^2 + 5n − 204 = 0. (n − 12)(n + 17) = 0. n = 12.

**PG1-29. Answer: 41**
S_10 = 200 + 30 = 230. S_9 = 162 + 27 = 189. 230 − 189 = 41.

**PG1-30. Answer: 2**
S_1 = 5, so T_1 = 5. S_2 = 12, so T_2 = 7. d = 2.

**PG1-31. Answer: 0**
4(a + 3d) = 9(a + 8d). 4a + 12d = 9a + 72d. 5a = −60d. a = −12d. T_13 = a + 12d = 0.

**PG1-32. Answer: 96**
S_5: 5/2 × (2a + 4d) = 55, so a + 2d = 11.
S_10: 5 × (2a + 9d) = 235, so 2a + 9d = 47.
Solving: d = 5, a = 1. T_20 = 1 + 19 × 5 = 96.

**PG1-33. Answer: 80 degrees**
The angles are a − d, a, a + d. 3a = 180, so a = 60. d = 60 − 40 = 20. Largest = 80.

**PG1-34. Answer: 20 months**
n/2 × (40 + 15(n − 1)) = 3,250. n(15n + 25) = 6,500. 3n^2 + 5n − 1,300 = 0. (n − 20)(3n + 65) = 0. n = 20.

**PG1-35. Answer: 5, 7, 9 and 11**
Take a − 3d, a − d, a + d, a + 3d. 4a = 32, a = 8.
Sum of squares = 4a^2 + 20d^2 = 256 + 20d^2 = 276. d^2 = 1. d = 1.

**PG1-36. Answer: 44**
T_3 + T_9 = 2a + 10d = 8. S_11 = 11/2 × (2a + 10d) = 11/2 × 8 = 44.

**PG1-37. Answer: 0**
5d = 7 − 12 = −5. d = −1. a = 12 + 6 = 18. T_19 = 18 − 18 = 0.

**PG1-38. Answer: 16**
a = 20, d = −1. n/2 × (40 − (n − 1)) = 200. n(41 − n) = 400. n^2 − 41n + 400 = 0. (n − 16)(n − 25) = 0.
n = 25 is not possible, because the rows would run out of logs after 20 rows. So n = 16. The top row has 5 logs.
