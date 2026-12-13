# Number System

Topic code: NS

## 1. Idea

Every aptitude sum uses numbers. So first know the kinds of numbers and how they behave.

- **Natural numbers**: 1, 2, 3, 4 ... (counting numbers)
- **Whole numbers**: 0, 1, 2, 3 ... (natural numbers and zero)
- **Integers**: ... -2, -1, 0, 1, 2 ...
- **Even numbers**: can be divided by 2 (2, 4, 6 ...)
- **Odd numbers**: cannot be divided by 2 (1, 3, 5 ...)
- **Prime numbers**: have only two factors, 1 and the number itself (2, 3, 5, 7, 11 ...)
- **Composite numbers**: have more than two factors (4, 6, 8, 9 ...)
- 1 is not prime and not composite. 2 is the only even prime.

A **factor** of a number divides it fully. Factors of 12 are 1, 2, 3, 4, 6, 12.

## 2. Rules

### Division rule

Number = Divisor × Quotient + Remainder

### Divisibility rules

| Divide by | The number is divisible if |
|---|---|
| 2 | last digit is even |
| 3 | sum of digits is divisible by 3 |
| 4 | last two digits are divisible by 4 |
| 5 | last digit is 0 or 5 |
| 6 | divisible by both 2 and 3 |
| 8 | last three digits are divisible by 8 |
| 9 | sum of digits is divisible by 9 |
| 10 | last digit is 0 |
| 11 | (sum of digits in odd places) − (sum of digits in even places) is 0 or divisible by 11 |

### Unit digit (last digit) of a power

The last digit repeats in a cycle.

| Last digit of base | Cycle | Length |
|---|---|---|
| 0, 1, 5, 6 | same digit always | 1 |
| 4 | 4, 6 | 2 |
| 9 | 9, 1 | 2 |
| 2 | 2, 4, 8, 6 | 4 |
| 3 | 3, 9, 7, 1 | 4 |
| 7 | 7, 9, 3, 1 | 4 |
| 8 | 8, 4, 2, 6 | 4 |

For a cycle of 4: divide the power by 4 and take the remainder.
Remainder 1 gives the 1st digit in the cycle, 2 the 2nd, 3 the 3rd, and 0 the 4th.

### Number of factors

Write the number as a product of primes: N = pᵃ × qᵇ × rᶜ

Number of factors = (a + 1)(b + 1)(c + 1)

### Sums

- Sum of first n natural numbers = n(n + 1) / 2
- Sum of first n odd numbers = n²
- Sum of first n even numbers = n(n + 1)

### Zeros at the end of n!

Divide n by 5, then by 25, then by 125 ... Take only the whole part each time and add.

## 3. Solved examples

**Example 1.** Is 4,572 divisible by 9?

Sum of digits = 4 + 5 + 7 + 2 = 18. 18 is divisible by 9. So yes.

**Example 2.** Find the unit digit of 7⁹⁵.

Cycle of 7 is 7, 9, 3, 1. Divide 95 by 4: remainder 3. The 3rd digit in the cycle is 3.
Answer: 3

**Example 3.** How many factors does 360 have?

360 = 2³ × 3² × 5¹. Number of factors = (3 + 1)(2 + 1)(1 + 1) = 4 × 3 × 2 = 24.
Answer: 24

**Example 4.** A number divided by 17 gives quotient 23 and remainder 9. Find the number.

Number = 17 × 23 + 9 = 391 + 9 = 400.
Answer: 400

**Example 5.** How many zeros are at the end of 60! ?

60 ÷ 5 = 12. 60 ÷ 25 = 2 (whole part). Total = 12 + 2 = 14.
Answer: 14

**Example 6.** Find the remainder when 2⁵⁰ is divided by 7.

2³ = 8, and 8 leaves remainder 1 when divided by 7. So every group of 2³ gives 1.
50 = 3 × 16 + 2. So 2⁵⁰ leaves the same remainder as 2² = 4.
Answer: 4

## 4. Practice questions

| No. | Level | Question |
|---|---|---|
| NS-01 | Easy | Which one of these is a prime number: 51, 57, 61, 87? |
| NS-02 | Easy | Find the sum of the first 40 natural numbers. |
| NS-03 | Easy | In the number 47*2, which is the smallest digit in place of * that makes it divisible by 3? |
| NS-04 | Easy | A number divided by 12 gives quotient 15 and remainder 7. Find the number. |
| NS-05 | Easy | Find the unit digit of 3²⁴. |
| NS-06 | Medium | How many factors does 540 have? |
| NS-07 | Medium | Is 918,291 divisible by 11? |
| NS-08 | Medium | Find the unit digit of 12⁴⁷ × 13⁵². |
| NS-09 | Medium | How many zeros are at the end of 125! ? |
| NS-10 | Medium | Find the sum of the first 25 odd numbers. |
| NS-11 | Hard | Find the remainder when 3¹⁰⁰ is divided by 8. |
| NS-12 | Hard | A number leaves remainder 23 when divided by 36. What remainder does it leave when divided by 12? |
| NS-13 | Hard | Find the largest 4-digit number that is divisible by 88. |
| NS-14 | Hard | How many numbers between 100 and 500 are divisible by 7? |
| NS-15 | Hard | The product of two consecutive even numbers is 1,848. Find the bigger number. |

## 5. Answers

**NS-01. Answer: 61**
51 = 3 × 17. 57 = 3 × 19. 87 = 3 × 29. Only 61 has no factor other than 1 and itself.

**NS-02. Answer: 820**
n(n + 1) / 2 = 40 × 41 / 2 = 820.

**NS-03. Answer: 2**
Sum of the known digits = 4 + 7 + 2 = 13. The next number divisible by 3 is 15. So * = 2.

**NS-04. Answer: 187**
Number = 12 × 15 + 7 = 180 + 7 = 187.

**NS-05. Answer: 1**
Cycle of 3 is 3, 9, 7, 1. 24 ÷ 4 leaves remainder 0, so take the 4th digit: 1.

**NS-06. Answer: 24**
540 = 2² × 3³ × 5¹. Factors = (2 + 1)(3 + 1)(1 + 1) = 3 × 4 × 2 = 24.

**NS-07. Answer: Yes**
Digits: 9, 1, 8, 2, 9, 1. Odd places: 9 + 8 + 9 = 26. Even places: 1 + 2 + 1 = 4.
26 − 4 = 22, which is divisible by 11.

**NS-08. Answer: 8**
Unit digit of 12⁴⁷ is the unit digit of 2⁴⁷. 47 ÷ 4 leaves 3, so the 3rd digit of 2, 4, 8, 6 is 8.
Unit digit of 13⁵² is the unit digit of 3⁵². 52 ÷ 4 leaves 0, so the 4th digit of 3, 9, 7, 1 is 1.
8 × 1 = 8.

**NS-09. Answer: 31**
125 ÷ 5 = 25. 125 ÷ 25 = 5. 125 ÷ 125 = 1. Total = 25 + 5 + 1 = 31.

**NS-10. Answer: 625**
Sum of first n odd numbers = n² = 25² = 625.

**NS-11. Answer: 1**
3² = 9, and 9 leaves remainder 1 when divided by 8.
3¹⁰⁰ = (3²)⁵⁰, so the remainder is 1⁵⁰ = 1.

**NS-12. Answer: 11**
Number = 36k + 23. 36k is divisible by 12, so only 23 matters. 23 ÷ 12 leaves 11.

**NS-13. Answer: 9,944**
Largest 4-digit number is 9,999. 9,999 ÷ 88 gives quotient 113 and remainder 55.
9,999 − 55 = 9,944.

**NS-14. Answer: 57**
First one is 105 (7 × 15). Last one is 497 (7 × 71).
Count = 71 − 15 + 1 = 57.

**NS-15. Answer: 44**
The two numbers are close to the square root of 1,848, which is about 43.
The even numbers on both sides of 43 are 42 and 44. 42 × 44 = 1,848. The bigger is 44.
