# Number System 9: Unit Digit

Question code: NS9

## Class and practice

Questions marked **Class** are solved in class. Questions marked **Practice** are for the student to do alone.
Solved examples 1, 2, 3, 5, 6 and 7 are done in class. The others are for self-study.

## 1. Theory

The **unit digit** of a number is its last digit. The unit digit of 3,487 is 7.

Test questions ask for the unit digit of huge numbers, like 7⁹⁵. You cannot calculate 7⁹⁵.
But you do not need to. Two facts make it easy.

### Fact 1: Only the last digits matter

When you add or multiply numbers, the last digit of the answer depends only on the last digits of the numbers.

347 × 268: the last digit comes from 7 × 8 = 56. So the unit digit is 6. The other digits do not change it.

### Fact 2: Powers repeat in a cycle

Look at the powers of 2: 2, 4, 8, 16, 32, 64, 128, 256 ...
The last digits are 2, 4, 8, 6, 2, 4, 8, 6 ... They repeat after every 4 steps.

Every digit has such a cycle. The cycle is never longer than 4.
So to find the unit digit of a big power, you only need to know where the power falls in the cycle.

## 2. Formulas and rules

### Rule 1: Sum, difference and product

Work with the unit digits only. After each step, keep only the last digit.

### Rule 2: The cycle table

| Last digit of base | Cycle of unit digits | Cycle length |
|---|---|---|
| 0 | 0 | 1 |
| 1 | 1 | 1 |
| 5 | 5 | 1 |
| 6 | 6 | 1 |
| 4 | 4, 6 | 2 |
| 9 | 9, 1 | 2 |
| 2 | 2, 4, 8, 6 | 4 |
| 3 | 3, 9, 7, 1 | 4 |
| 7 | 7, 9, 3, 1 | 4 |
| 8 | 8, 4, 2, 6 | 4 |

### Rule 3: Steps for a power

1. Take the last digit of the base.
2. Divide the power by 4 and find the remainder.
3. Remainder 1 → 1st digit of the cycle. Remainder 2 → 2nd. Remainder 3 → 3rd. Remainder 0 → 4th (the last one).

To find the remainder of a number ÷ 4, use only its last two digits.

### Rule 4: Shortcuts

- Base ending in 0, 1, 5 or 6: the unit digit never changes.
- Base ending in 4: odd power → 4, even power → 6.
- Base ending in 9: odd power → 9, even power → 1.

### Rule 5: Products with 5

- If a product has a number ending in 5 and any even number, the unit digit is 0.
- If a product has a number ending in 5 and all the other numbers are odd, the unit digit is 5.

### Rule 6: Factorials

5! = 120 ends in 0. Every factorial after it also ends in 0.
So in a sum of factorials, only 1!, 2!, 3! and 4! matter.

## 3. Solved examples

**Example 1.** Find the unit digit of 347 × 268 × 59.

7 × 8 = 56 → 6. Then 6 × 9 = 54 → 4.
Answer: 4

**Example 2.** Find the unit digit of 7⁹⁵.

Cycle of 7: 7, 9, 3, 1. 95 ÷ 4 leaves remainder 3. The 3rd digit is 3.
Answer: 3

**Example 3.** Find the unit digit of 2¹⁰⁰.

Cycle of 2: 2, 4, 8, 6. 100 ÷ 4 leaves remainder 0. So take the 4th digit, 6.
Answer: 6

**Example 4.** Find the unit digits of 4⁵³ and 9⁸⁸.

4 with an odd power gives 4. 9 with an even power gives 1.
Answer: 4 and 1

**Example 5.** Find the unit digit of 13⁴⁵ × 17²².

13⁴⁵: last digit 3. 45 ÷ 4 leaves 1. 1st digit of 3, 9, 7, 1 is 3.
17²²: last digit 7. 22 ÷ 4 leaves 2. 2nd digit of 7, 9, 3, 1 is 9.
3 × 9 = 27 → 7.
Answer: 7

**Example 6.** Find the unit digit of 3⁶⁵ + 7⁴².

3⁶⁵: 65 ÷ 4 leaves 1 → 3. 7⁴²: 42 ÷ 4 leaves 2 → 9. 3 + 9 = 12 → 2.
Answer: 2

**Example 7.** Find the unit digit of 1! + 2! + 3! + ... + 20!.

From 5! onwards every term ends in 0. So only 1 + 2 + 6 + 24 = 33 matters.
Answer: 3

**Example 8.** Find the unit digit of 6⁵⁰ − 5³⁰.

6 to any power ends in 6. 5 to any power ends in 5. 6 − 5 = 1.
Answer: 1

## 4. Practice questions

| No. | Level | Use | Question |
|---|---|---|---|
| NS9-01 | Easy | Practice | Find the unit digit of 123 × 457. |
| NS9-02 | Easy | Practice | Find the unit digit of 248 + 357 + 169. |
| NS9-03 | Easy | Practice | Find the unit digit of 5⁴³. |
| NS9-04 | Easy | Practice | Find the unit digit of 6⁹⁹. |
| NS9-05 | Easy | Practice | Find the unit digit of 3⁴. |
| NS9-06 | Easy | Practice | Find the unit digit of 2⁵. |
| NS9-07 | Easy | Practice | Find the unit digit of 11²⁵. |
| NS9-08 | Easy | Practice | Find the unit digit of 10¹² + 1. |
| NS9-09 | Medium | Class | Find the unit digit of 3⁵⁰. |
| NS9-10 | Medium | Practice | Find the unit digit of 7⁶⁴. |
| NS9-11 | Medium | Class | Find the unit digit of 8³⁵. |
| NS9-12 | Medium | Practice | Find the unit digit of 4²⁷. |
| NS9-13 | Medium | Practice | Find the unit digit of 9⁵⁰. |
| NS9-14 | Medium | Practice | Find the unit digit of 2⁷⁷. |
| NS9-15 | Medium | Class | Find the unit digit of 127⁸³. |
| NS9-16 | Medium | Practice | Find the unit digit of 298⁴⁶. |
| NS9-17 | Medium | Class | Find the unit digit of 24 × 36 × 48 × 51. |
| NS9-18 | Medium | Practice | Find the unit digit of 17 × 25 × 33. |
| NS9-19 | Medium | Class | Find the unit digit of 2⁴⁰ + 3⁴⁰. |
| NS9-20 | Medium | Practice | Find the unit digit of 7⁵³ − 3⁵³. |
| NS9-21 | Hard | Class | Find the unit digit of 12⁵⁵ × 13⁶⁶ × 14⁷⁷. |
| NS9-22 | Hard | Practice | Find the unit digit of 1! + 2! + 3! + ... + 100!. |
| NS9-23 | Hard | Practice | Find the unit digit of 3¹⁰¹ + 7¹⁰¹. |
| NS9-24 | Hard | Practice | Find the unit digit of 2⁵¹ × 5⁵¹. |
| NS9-25 | Hard | Practice | Find the unit digit of 1¹ + 2² + 3³ + 4⁴ + 5⁵. |
| NS9-26 | Hard | Class | Find the unit digit of 7 raised to the power 4⁵. |
| NS9-27 | Hard | Practice | Find the unit digit of 1 × 3 × 5 × 7 × ... × 99. |
| NS9-28 | Hard | Practice | Find the unit digit of 2¹⁰⁰ − 1. |
| NS9-29 | Hard | Practice | Find the unit digit of 6²⁵ × 4³¹ + 9⁴⁴. |

## 5. Answers

**NS9-01. Answer: 1**
3 × 7 = 21 → 1.

**NS9-02. Answer: 4**
8 + 7 + 9 = 24 → 4.

**NS9-03. Answer: 5**
5 to any power ends in 5.

**NS9-04. Answer: 6**
6 to any power ends in 6.

**NS9-05. Answer: 1**
3⁴ = 81.

**NS9-06. Answer: 2**
2⁵ = 32.

**NS9-07. Answer: 1**
A base ending in 1 always gives 1.

**NS9-08. Answer: 1**
10¹² ends in 0. 0 + 1 = 1.

**NS9-09. Answer: 9**
Cycle of 3: 3, 9, 7, 1. 50 ÷ 4 leaves 2. The 2nd digit is 9.

**NS9-10. Answer: 1**
Cycle of 7: 7, 9, 3, 1. 64 ÷ 4 leaves 0. The 4th digit is 1.

**NS9-11. Answer: 2**
Cycle of 8: 8, 4, 2, 6. 35 ÷ 4 leaves 3. The 3rd digit is 2.

**NS9-12. Answer: 4**
4 with an odd power gives 4.

**NS9-13. Answer: 1**
9 with an even power gives 1.

**NS9-14. Answer: 2**
Cycle of 2: 2, 4, 8, 6. 77 ÷ 4 leaves 1. The 1st digit is 2.

**NS9-15. Answer: 3**
Last digit 7. Cycle: 7, 9, 3, 1. 83 ÷ 4 leaves 3. The 3rd digit is 3.

**NS9-16. Answer: 4**
Last digit 8. Cycle: 8, 4, 2, 6. 46 ÷ 4 leaves 2. The 2nd digit is 4.

**NS9-17. Answer: 2**
4 × 6 = 24 → 4. 4 × 8 = 32 → 2. 2 × 1 = 2.

**NS9-18. Answer: 5**
One number ends in 5 and the others are odd. So the unit digit is 5.

**NS9-19. Answer: 7**
2⁴⁰: 40 ÷ 4 leaves 0 → 6. 3⁴⁰: 40 ÷ 4 leaves 0 → 1. 6 + 1 = 7.

**NS9-20. Answer: 4**
53 ÷ 4 leaves 1. So 7⁵³ → 7 and 3⁵³ → 3. 7 − 3 = 4.

**NS9-21. Answer: 8**
12⁵⁵: last digit 2. 55 ÷ 4 leaves 3 → 8.
13⁶⁶: last digit 3. 66 ÷ 4 leaves 2 → 9.
14⁷⁷: last digit 4 with an odd power → 4.
8 × 9 = 72 → 2. 2 × 4 = 8.

**NS9-22. Answer: 3**
From 5! onwards every term ends in 0. 1 + 2 + 6 + 24 = 33 → 3.

**NS9-23. Answer: 0**
101 ÷ 4 leaves 1. So 3¹⁰¹ → 3 and 7¹⁰¹ → 7. 3 + 7 = 10 → 0.

**NS9-24. Answer: 0**
2⁵¹ × 5⁵¹ = (2 × 5)⁵¹ = 10⁵¹. It ends in 0.

**NS9-25. Answer: 3**
Unit digits: 1¹ → 1, 2² → 4, 3³ = 27 → 7, 4⁴ = 256 → 6, 5⁵ → 5.
1 + 4 + 7 + 6 + 5 = 23 → 3.

**NS9-26. Answer: 1**
The power is 4⁵ = 1,024. It is divisible by 4, so the remainder is 0.
Cycle of 7: 7, 9, 3, 1. The 4th digit is 1.

**NS9-27. Answer: 5**
All the numbers are odd, and some end in 5. An odd product that includes a 5 ends in 5.

**NS9-28. Answer: 5**
2¹⁰⁰ ends in 6 (100 ÷ 4 leaves 0). 6 − 1 = 5.

**NS9-29. Answer: 5**
6²⁵ → 6. 4³¹ → 4 (odd power). 6 × 4 = 24 → 4. 9⁴⁴ → 1 (even power). 4 + 1 = 5.
