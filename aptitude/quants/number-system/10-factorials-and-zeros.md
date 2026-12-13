# Number System 10: Factorials and Zeros at the End

Question code: NS10

## Class and practice

Questions marked **Class** are solved in class. Questions marked **Practice** are for the student to do alone.
Solved examples 2, 3, 4, 5 and 6 are done in class. The others are for self-study.

## 1. Theory

### What a factorial is

The factorial of a number is the product of all whole numbers from 1 up to that number.
It is written with the sign "!".

5! = 5 × 4 × 3 × 2 × 1 = 120

By definition, 0! = 1.

### Values to know by heart

| n | n! | n | n! |
|---|---|---|---|
| 0 | 1 | 6 | 720 |
| 1 | 1 | 7 | 5,040 |
| 2 | 2 | 8 | 40,320 |
| 3 | 6 | 9 | 362,880 |
| 4 | 24 | 10 | 3,628,800 |
| 5 | 120 | | |

Factorials grow very fast. So questions never ask you to calculate a big one. They ask about its properties.

### Where do the zeros at the end come from?

A zero at the end comes from a factor of 10. And 10 = 2 × 5.
So each pair of one 2 and one 5 gives one zero.

In any factorial, there are many more 2s than 5s. So the number of 5s decides the number of zeros.
To count the zeros, count the 5s.

Why divide by 25 also? Because 25 = 5 × 5 holds two 5s. Dividing by 5 counts only one of them. Dividing by 25 counts the second one. In the same way, 125 holds three 5s.

## 2. Formulas and rules

### Rule 1: Basic facts

- n! = n × (n − 1)!
- 0! = 1 and 1! = 1
- n! is divisible by every number from 1 to n.

### Rule 2: Dividing factorials

Open the bigger factorial only until the smaller one appears. Then cancel.

10! ÷ 8! = (10 × 9 × 8!) ÷ 8! = 10 × 9 = 90

### Rule 3: Highest power of a prime p in n!

Divide n by p, then by p², then by p³ ... Take only the whole part each time. Add them.
Stop when the divisor becomes bigger than n.

### Rule 4: Zeros at the end of n!

Number of zeros = highest power of 5 in n! (use Rule 3 with p = 5).

### Rule 5: Highest power of a composite number in n!

Break the composite number into primes.

- For a number like 6 = 2 × 3 or 10 = 2 × 5 or 15 = 3 × 5: find the power of the **biggest** prime. That is the answer.
- For a number like 8 = 2³ or 9 = 3²: find the power of the prime and divide by 3 or by 2. Take the whole part.
- For a number like 12 = 2² × 3: find how many 2² are there (power of 2 ÷ 2) and how many 3s. Take the smaller.

### Rule 6: Some zero counts are not possible

The number of zeros jumps by 2 at multiples of 25 (and by 3 at multiples of 125).
24! has 4 zeros and 25! has 6. So no factorial ends in exactly 5 zeros.

## 3. Solved examples

**Example 1.** Find 6!.

6 × 5 × 4 × 3 × 2 × 1 = 720.
Answer: 720

**Example 2.** Find 10! ÷ 8!.

(10 × 9 × 8!) ÷ 8! = 90.
Answer: 90

**Example 3.** How many zeros are at the end of 100!?

100 ÷ 5 = 20. 100 ÷ 25 = 4. 100 ÷ 125 is less than 1, so stop. 20 + 4 = 24.
Answer: 24

**Example 4.** Find the highest power of 3 that divides 50!.

50 ÷ 3 = 16. 50 ÷ 9 = 5. 50 ÷ 27 = 1. (Whole parts only.) 16 + 5 + 1 = 22.
Answer: 22

**Example 5.** Find the highest power of 6 that divides 40!.

6 = 2 × 3. The bigger prime is 3. Power of 3 in 40!: 13 + 4 + 1 = 18.
Answer: 18

**Example 6.** Find the highest power of 12 that divides 30!.

12 = 2² × 3.
Power of 2 in 30!: 15 + 7 + 3 + 1 = 26. So there are 26 ÷ 2 = 13 lots of 2².
Power of 3 in 30!: 10 + 3 + 1 = 14.
The smaller is 13.
Answer: 13

**Example 7.** If (n + 1)! = 12 × (n − 1)!, find n.

(n + 1)! = (n + 1) × n × (n − 1)!. So (n + 1) × n = 12. 4 × 3 = 12, so n = 3.
Answer: 3

**Example 8.** Is there a factorial that ends in exactly 5 zeros?

24! has 4 + 0 = 4 zeros. 25! has 5 + 1 = 6 zeros. The count jumps from 4 to 6.
Answer: No

## 4. Practice questions

| No. | Level | Use | Question |
|---|---|---|---|
| NS10-01 | Easy | Practice | Find 5!. |
| NS10-02 | Easy | Practice | Find 0! + 1!. |
| NS10-03 | Easy | Practice | Find 7! ÷ 6!. |
| NS10-04 | Easy | Practice | Find 4! + 3!. |
| NS10-05 | Easy | Practice | How many zeros are at the end of 10!? |
| NS10-06 | Easy | Class | How many zeros are at the end of 20!? |
| NS10-07 | Easy | Practice | Find 8! ÷ 6!. |
| NS10-08 | Easy | Practice | Find 3! × 4!. |
| NS10-09 | Medium | Practice | How many zeros are at the end of 50!? |
| NS10-10 | Medium | Class | How many zeros are at the end of 75!? |
| NS10-11 | Medium | Practice | How many zeros are at the end of 200!? |
| NS10-12 | Medium | Class | Find the highest power of 2 that divides 20!. |
| NS10-13 | Medium | Practice | Find the highest power of 7 that divides 100!. |
| NS10-14 | Medium | Class | Find 12! ÷ (10! × 2!). |
| NS10-15 | Medium | Practice | Find the highest power of 3 that divides 30!. |
| NS10-16 | Medium | Practice | Find (6! − 5!) ÷ 4!. |
| NS10-17 | Medium | Class | If n! ÷ (n − 2)! = 42, find n. |
| NS10-18 | Medium | Practice | How many zeros are at the end of 1,000!? |
| NS10-19 | Medium | Practice | How many zeros are at the end of 25!? |
| NS10-20 | Hard | Practice | Find the highest power of 10 that divides 150!. |
| NS10-21 | Hard | Practice | Find the highest power of 6 that divides 60!. |
| NS10-22 | Hard | Practice | Find the highest power of 15 that divides 100!. |
| NS10-23 | Hard | Class | Find the highest power of 8 that divides 40!. |
| NS10-24 | Hard | Class | Find the smallest number whose factorial ends in exactly 10 zeros. |
| NS10-25 | Hard | Class | How many zeros are at the end of 5 × 10 × 15 × 20 × ... × 50? |
| NS10-26 | Hard | Practice | If (n + 2)! = 20 × n!, find n. |
| NS10-27 | Hard | Practice | Find the highest power of 9 that divides 99!. |
| NS10-28 | Hard | Practice | How many zeros are at the end of 100! + 200!? |
| NS10-29 | Hard | Practice | Find the smallest number whose factorial is divisible by 1,000. |

## 5. Answers

**NS10-01. Answer: 120**
5 × 4 × 3 × 2 × 1 = 120.

**NS10-02. Answer: 2**
0! = 1 and 1! = 1. 1 + 1 = 2.

**NS10-03. Answer: 7**
7! = 7 × 6!. The 6! cancels.

**NS10-04. Answer: 30**
24 + 6 = 30.

**NS10-05. Answer: 2**
10 ÷ 5 = 2. 10 ÷ 25 is less than 1. So 2 zeros.

**NS10-06. Answer: 4**
20 ÷ 5 = 4. 20 ÷ 25 is less than 1. So 4 zeros.

**NS10-07. Answer: 56**
8! = 8 × 7 × 6!. The 6! cancels. 8 × 7 = 56.

**NS10-08. Answer: 144**
6 × 24 = 144.

**NS10-09. Answer: 12**
50 ÷ 5 = 10. 50 ÷ 25 = 2. 10 + 2 = 12.

**NS10-10. Answer: 18**
75 ÷ 5 = 15. 75 ÷ 25 = 3. 15 + 3 = 18.

**NS10-11. Answer: 49**
200 ÷ 5 = 40. 200 ÷ 25 = 8. 200 ÷ 125 = 1. 40 + 8 + 1 = 49.

**NS10-12. Answer: 18**
20 ÷ 2 = 10. 20 ÷ 4 = 5. 20 ÷ 8 = 2. 20 ÷ 16 = 1. 10 + 5 + 2 + 1 = 18.

**NS10-13. Answer: 16**
100 ÷ 7 = 14. 100 ÷ 49 = 2. 14 + 2 = 16.

**NS10-14. Answer: 66**
12! ÷ 10! = 12 × 11 = 132. Then 132 ÷ 2! = 132 ÷ 2 = 66.

**NS10-15. Answer: 14**
30 ÷ 3 = 10. 30 ÷ 9 = 3. 30 ÷ 27 = 1. 10 + 3 + 1 = 14.

**NS10-16. Answer: 25**
(720 − 120) ÷ 24 = 600 ÷ 24 = 25.

**NS10-17. Answer: 7**
n! ÷ (n − 2)! = n × (n − 1) = 42. 7 × 6 = 42, so n = 7.

**NS10-18. Answer: 249**
1,000 ÷ 5 = 200. ÷ 25 = 40. ÷ 125 = 8. ÷ 625 = 1. 200 + 40 + 8 + 1 = 249.

**NS10-19. Answer: 6**
25 ÷ 5 = 5. 25 ÷ 25 = 1. 5 + 1 = 6.

**NS10-20. Answer: 37**
10 = 2 × 5. The bigger prime is 5. 150 ÷ 5 = 30. ÷ 25 = 6. ÷ 125 = 1. 30 + 6 + 1 = 37.

**NS10-21. Answer: 28**
6 = 2 × 3. The bigger prime is 3. 60 ÷ 3 = 20. ÷ 9 = 6. ÷ 27 = 2. 20 + 6 + 2 = 28.

**NS10-22. Answer: 24**
15 = 3 × 5. The bigger prime is 5. 100 ÷ 5 = 20. ÷ 25 = 4. 20 + 4 = 24.

**NS10-23. Answer: 12**
8 = 2³. Power of 2 in 40!: 20 + 10 + 5 + 2 + 1 = 38. 38 ÷ 3 = 12 (whole part).

**NS10-24. Answer: 45**
Try 40!: 8 + 1 = 9 zeros. 44! also has 8 + 1 = 9 zeros. 45!: 9 + 1 = 10 zeros.
So 45 is the first one.

**NS10-25. Answer: 8**
Take 5 out of each of the 10 terms: 5¹⁰ × (1 × 2 × 3 × ... × 10) = 5¹⁰ × 10!.
Count of 5s: 10 + 2 (from 10!) = 12. Count of 2s: only from 10!, which is 5 + 2 + 1 = 8.
Zeros need pairs of 2 and 5. The smaller count is 8.

**NS10-26. Answer: 3**
(n + 2)! = (n + 2)(n + 1) × n!. So (n + 2)(n + 1) = 20. 5 × 4 = 20, so n = 3.

**NS10-27. Answer: 24**
9 = 3². Power of 3 in 99!: 33 + 11 + 3 + 1 = 48. 48 ÷ 2 = 24.

**NS10-28. Answer: 24**
100! has 24 zeros and 200! has 49. When two such numbers are added, the sum ends in the smaller count of zeros.

**NS10-29. Answer: 15**
1,000 = 10³, so the factorial needs 3 zeros. 14! has 2 zeros (14 ÷ 5 = 2). 15! has 3 zeros (15 ÷ 5 = 3).
