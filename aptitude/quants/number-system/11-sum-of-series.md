# Number System 11: Sum of Series

Question code: NS11

## Class and practice

Questions marked **Class** are solved in class. Questions marked **Practice** are for the student to do alone.
Solved examples 1, 4, 5, 6, 8 and 9 are done in class. The others are for self-study.

## 1. Theory

A **series** is a list of numbers added together, where the numbers follow a pattern.

1 + 2 + 3 + ... + 100 is a series. Adding 100 numbers one by one takes too long.
A formula gives the sum in one step.

### The idea behind the first formula

Take 1 + 2 + 3 + ... + 100. Pair the first number with the last, the second with the second last, and so on.

1 + 100 = 101, 2 + 99 = 101, 3 + 98 = 101 ...

Every pair adds to 101, and there are 50 pairs. So the sum is 50 × 101 = 5,050.
That is where n(n + 1) / 2 comes from: 100 × 101 / 2.

The same pairing idea works for any list where the gap between the numbers is equal.

### The five basic series

- Natural numbers: 1 + 2 + 3 + ...
- Odd numbers: 1 + 3 + 5 + ...
- Even numbers: 2 + 4 + 6 + ...
- Squares: 1² + 2² + 3² + ...
- Cubes: 1³ + 2³ + 3³ + ...

Here n always means **how many terms**, not the last number.
In 1 + 3 + 5 + ... + 49, the last number is 49 but n is 25.

## 2. Formulas and rules

### Rule 1: The five formulas

| Series | Sum of the first n terms |
|---|---|
| Natural numbers | n(n + 1) / 2 |
| Odd numbers | n² |
| Even numbers | n(n + 1) |
| Squares | n(n + 1)(2n + 1) / 6 |
| Cubes | [n(n + 1) / 2]² |

Note: the sum of cubes is the square of the sum of natural numbers.

### Rule 2: How many terms

For numbers with an equal gap:

Number of terms = (last − first) ÷ gap + 1

Shortcuts:

- Odd numbers from 1 up to an odd number L: n = (L + 1) / 2
- Even numbers from 2 up to an even number L: n = L / 2

### Rule 3: Any list with an equal gap

Sum = number of terms × (first + last) / 2

The average of such a list is (first + last) / 2.

### Rule 4: A series that does not start from 1

Sum from a to b = (sum from 1 to b) − (sum from 1 to a − 1)

### Rule 5: Multiples

Take the common number out.

5 + 10 + 15 + ... + 100 = 5 × (1 + 2 + 3 + ... + 20)

For squares of multiples, take out the square: 2² + 4² + ... = 4 × (1² + 2² + ...).

## 3. Solved examples

**Example 1.** Find 1 + 2 + 3 + ... + 50.

n = 50. Sum = 50 × 51 / 2 = 1,275.
Answer: 1,275

**Example 2.** Find the sum of the first 20 odd numbers.

n² = 20² = 400.
Answer: 400

**Example 3.** Find the sum of the first 15 even numbers.

n(n + 1) = 15 × 16 = 240.
Answer: 240

**Example 4.** Find 1² + 2² + 3² + ... + 10².

n = 10. Sum = 10 × 11 × 21 / 6 = 385.
Answer: 385

**Example 5.** Find 1³ + 2³ + 3³ + ... + 6³.

n = 6. Sum of natural numbers = 6 × 7 / 2 = 21. Sum of cubes = 21² = 441.
Answer: 441

**Example 6.** Find 21 + 22 + 23 + ... + 60.

Sum from 1 to 60 = 60 × 61 / 2 = 1,830. Sum from 1 to 20 = 20 × 21 / 2 = 210.
1,830 − 210 = 1,620.
Answer: 1,620

**Example 7.** Find 2 + 4 + 6 + ... + 80.

n = 80 / 2 = 40. Sum = 40 × 41 = 1,640.
Answer: 1,640

**Example 8.** Find 1 + 3 + 5 + ... + 49.

n = (49 + 1) / 2 = 25. Sum = 25² = 625.
Answer: 625

**Example 9.** Find 5 + 10 + 15 + ... + 100.

Take 5 out: 5 × (1 + 2 + ... + 20) = 5 × 210 = 1,050.
Answer: 1,050

## 4. Practice questions

| No. | Level | Use | Question |
|---|---|---|---|
| NS11-01 | Easy | Practice | Find the sum of the first 30 natural numbers. |
| NS11-02 | Easy | Practice | Find the sum of the first 12 odd numbers. |
| NS11-03 | Easy | Practice | Find the sum of the first 10 even numbers. |
| NS11-04 | Easy | Practice | Find 1² + 2² + 3² + 4² + 5². |
| NS11-05 | Easy | Practice | Find 1³ + 2³ + 3³ + 4³. |
| NS11-06 | Easy | Practice | Find the sum of the first 100 natural numbers. |
| NS11-07 | Easy | Class | How many numbers are there from 15 to 60, counting both? |
| NS11-08 | Easy | Practice | Find the sum of the first 50 odd numbers. |
| NS11-09 | Medium | Class | Find 1² + 2² + 3² + ... + 12². |
| NS11-10 | Medium | Practice | Find 1³ + 2³ + 3³ + ... + 10³. |
| NS11-11 | Medium | Class | Find 51 + 52 + 53 + ... + 100. |
| NS11-12 | Medium | Practice | Find 2 + 4 + 6 + ... + 100. |
| NS11-13 | Medium | Practice | Find 1 + 3 + 5 + ... + 99. |
| NS11-14 | Medium | Class | Find the sum of all 2-digit numbers. |
| NS11-15 | Medium | Practice | Find 3 + 6 + 9 + ... + 90. |
| NS11-16 | Medium | Class | The sum of the first n natural numbers is 210. Find n. |
| NS11-17 | Medium | Practice | The sum of the first n odd numbers is 441. Find n. |
| NS11-18 | Medium | Practice | Find 11² + 12² + 13² + ... + 20². |
| NS11-19 | Medium | Practice | Find the sum of all even numbers from 20 to 60, counting both. |
| NS11-20 | Medium | Practice | Find the average of the first 40 natural numbers. |
| NS11-21 | Hard | Class | Find the sum of all odd numbers between 100 and 200. |
| NS11-22 | Hard | Practice | Find the sum of all numbers from 1 to 100 that are divisible by 7. |
| NS11-23 | Hard | Class | Find 2² + 4² + 6² + ... + 20². |
| NS11-24 | Hard | Practice | Find 1³ + 2³ + 3³ + ... + 15³. |
| NS11-25 | Hard | Practice | Find the sum of all 3-digit numbers that are divisible by 5. |
| NS11-26 | Hard | Class | Find 1 − 2 + 3 − 4 + 5 − 6 + ... + 99 − 100. |
| NS11-27 | Hard | Practice | Find 1² − 2² + 3² − 4² + ... + 9² − 10². |
| NS11-28 | Hard | Practice | Find the sum of all numbers from 1 to 100 that are not divisible by 5. |
| NS11-29 | Hard | Practice | Find 6³ + 7³ + 8³ + 9³ + 10³. |
| NS11-30 | Hard | Practice | The sum of the first n even numbers is 420. Find n. |

## 5. Answers

**NS11-01. Answer: 465**
30 × 31 / 2 = 465.

**NS11-02. Answer: 144**
12² = 144.

**NS11-03. Answer: 110**
10 × 11 = 110.

**NS11-04. Answer: 55**
5 × 6 × 11 / 6 = 55.

**NS11-05. Answer: 100**
Sum of 1 to 4 is 10. 10² = 100.

**NS11-06. Answer: 5,050**
100 × 101 / 2 = 5,050.

**NS11-07. Answer: 46**
(60 − 15) ÷ 1 + 1 = 46.

**NS11-08. Answer: 2,500**
50² = 2,500.

**NS11-09. Answer: 650**
12 × 13 × 25 / 6 = 650.

**NS11-10. Answer: 3,025**
Sum of 1 to 10 is 55. 55² = 3,025.

**NS11-11. Answer: 3,775**
Sum from 1 to 100 = 5,050. Sum from 1 to 50 = 1,275. 5,050 − 1,275 = 3,775.

**NS11-12. Answer: 2,550**
n = 100 / 2 = 50. Sum = 50 × 51 = 2,550.

**NS11-13. Answer: 2,500**
n = (99 + 1) / 2 = 50. Sum = 50² = 2,500.

**NS11-14. Answer: 4,905**
The numbers are 10 to 99. Count = 99 − 10 + 1 = 90. Sum = 90 × (10 + 99) / 2 = 4,905.

**NS11-15. Answer: 1,395**
3 × (1 + 2 + ... + 30) = 3 × 465 = 1,395.

**NS11-16. Answer: 20**
n(n + 1) / 2 = 210, so n(n + 1) = 420. 20 × 21 = 420. So n = 20.

**NS11-17. Answer: 21**
n² = 441. So n = 21.

**NS11-18. Answer: 2,485**
Sum of squares from 1 to 20 = 20 × 21 × 41 / 6 = 2,870. From 1 to 10 = 385. 2,870 − 385 = 2,485.

**NS11-19. Answer: 840**
Count = (60 − 20) ÷ 2 + 1 = 21. Sum = 21 × (20 + 60) / 2 = 21 × 40 = 840.

**NS11-20. Answer: 20.5**
Average = (first + last) / 2 = (1 + 40) / 2 = 20.5.

**NS11-21. Answer: 7,500**
The numbers are 101, 103, ... 199. Count = (199 − 101) ÷ 2 + 1 = 50.
Sum = 50 × (101 + 199) / 2 = 50 × 150 = 7,500.

**NS11-22. Answer: 735**
The numbers are 7, 14, ... 98. Take 7 out: 7 × (1 + 2 + ... + 14) = 7 × 105 = 735.

**NS11-23. Answer: 1,540**
Take 2² = 4 out: 4 × (1² + 2² + ... + 10²) = 4 × 385 = 1,540.

**NS11-24. Answer: 14,400**
Sum of 1 to 15 = 15 × 16 / 2 = 120. 120² = 14,400.

**NS11-25. Answer: 98,550**
The numbers are 100, 105, ... 995. Count = (995 − 100) ÷ 5 + 1 = 180.
Sum = 180 × (100 + 995) / 2 = 90 × 1,095 = 98,550.

**NS11-26. Answer: −50**
Group in pairs: (1 − 2) + (3 − 4) + ... + (99 − 100). Each pair is −1. There are 50 pairs.

**NS11-27. Answer: −55**
Group in pairs. 1² − 2² = −3, 3² − 4² = −7, 5² − 6² = −11, 7² − 8² = −15, 9² − 10² = −19.
−(3 + 7 + 11 + 15 + 19) = −55.

**NS11-28. Answer: 4,000**
Sum of all = 5,050. Sum of multiples of 5 = 5 × (1 + ... + 20) = 1,050. 5,050 − 1,050 = 4,000.

**NS11-29. Answer: 2,800**
Sum of cubes from 1 to 10 = 55² = 3,025. From 1 to 5 = 15² = 225. 3,025 − 225 = 2,800.

**NS11-30. Answer: 20**
n(n + 1) = 420. 20 × 21 = 420. So n = 20.
