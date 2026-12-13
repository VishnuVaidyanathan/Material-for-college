# Logarithms 1: Logarithms

Question code: LG1

## Class and practice

Questions marked **Class** are solved in class. Questions marked **Practice** are for the student to do alone.
Solved examples 1, 2, 4, 6, 8 and 9 are done in class. The others are for self-study.

Read the Indices chapter before this one. A logarithm is an index.

## 1. Theory

### What a logarithm is

2^5 = 32. Here 5 is the power to which 2 must be raised to get 32.

That power is called the **logarithm** of 32 to the base 2.

log_2(32) = 5

A logarithm answers one question: **"what power?"**

log_2(32) asks: 2 to what power gives 32? The answer is 5.

### How logs are written here

- log_2(32) means "log of 32 to the base 2". The base comes after the underscore. The number is in the brackets.
- When no base is written, the base is 10. log(100) means log_10(100).

### Index form and log form

These two lines say the same thing:

| Index form | Log form |
|---|---|
| a^x = N | log_a(N) = x |
| 2^5 = 32 | log_2(32) = 5 |
| 10^3 = 1000 | log(1000) = 3 |
| 3^(−2) = 1/9 | log_3(1/9) = −2 |

Every log question can be changed to index form. When you are stuck, change it to index form.

### Conditions

- The number must be positive. log(0) and log(−5) do not exist.
- The base must be positive and not equal to 1.
- The log itself can be negative. log(0.01) = −2.

### Two values to remember

- log_a(1) = 0, because a^0 = 1.
- log_a(a) = 1, because a^1 = a.

### The three laws

They are the laws of indices, written in log form.

**Product law:** log(m × n) = log(m) + log(n)
Multiplying numbers adds their logs. (In indices, multiplying adds the powers.)

**Quotient law:** log(m / n) = log(m) − log(n)

**Power law:** log(m^n) = n × log(m)
The power comes down to the front.

The base must be the same in every term.

Warnings:
- log(m + n) is **not** log(m) + log(n).
- log(m) × log(n) is **not** log(m × n).

### Using given log values

Tests often give log 2 = 0.3010 and log 3 = 0.4771 and ask for other logs. Break the number into 2s, 3s and 10s.

- log 6 = log 2 + log 3 = 0.7781
- log 5 = log(10/2) = 1 − log 2 = 0.6990
- log 8 = 3 × log 2 = 0.9030

### Change of base

A log can be changed to any new base:

log_a(b) = log(b) / log(a)

Number on top, base at the bottom. Any base can be used on the right, as long as both are the same.

log_4(8) = log_2(8) / log_2(4) = 3/2.

Two results come from this:

- log_a(b) = 1 / log_b(a). Swapping the number and the base turns the log upside down.
- log_a(b) × log_b(c) = log_a(c). In a chain, the middle one cancels.

### Log equations

Method:
1. Use the laws to make a single log on each side.
2. Remove the logs, or change to index form.
3. Solve.
4. **Check** that every number inside a log is positive. Throw away any answer that makes it zero or negative.

### Number of digits

log 100 = 2 and 100 has 3 digits. log 1000 = 3 and 1000 has 4 digits.

Number of digits = (whole number part of the log) + 1

To find the digits in 2^50: log(2^50) = 50 × 0.3010 = 15.05. The whole part is 15. So 2^50 has 16 digits.

## 2. Formulas and rules

### Rule 1: Definition

a^x = N means log_a(N) = x

### Rule 2: Special values

log_a(1) = 0 and log_a(a) = 1

### Rule 3: Product law

log_a(mn) = log_a(m) + log_a(n)

### Rule 4: Quotient law

log_a(m/n) = log_a(m) − log_a(n)

### Rule 5: Power law

log_a(m^n) = n × log_a(m)

### Rule 6: Change of base

log_a(b) = log(b) / log(a)

### Rule 7: Swapping number and base

log_a(b) = 1 / log_b(a)

### Rule 8: Chain

log_a(b) × log_b(c) = log_a(c)

### Rule 9: Number of digits

Digits in N = (whole number part of log N) + 1, for N of 1 or more

### Rule 10: Values to remember

log 2 = 0.3010, log 3 = 0.4771, log 5 = 0.6990, log 7 = 0.8451

## 3. Solved examples

**Example 1.** Find (a) log_2(64), (b) log_5(1/25), (c) log(0.001), (d) log_7(1).

(a) 2^6 = 64, so 6. (b) 5^(−2) = 1/25, so −2. (c) 10^(−3) = 0.001, so −3. (d) 0.
Answer: 6, −2, −3 and 0

**Example 2.** Find log_8(32).

Let it be x. 8^x = 32. (2^3)^x = 2^5. 3x = 5. x = 5/3.
Answer: 5/3

**Example 3.** Find (a) log 2 + log 5, (b) log_3(54) − log_3(2).

(a) log(2 × 5) = log 10 = 1.
(b) log_3(54/2) = log_3(27) = 3.
Answer: 1 and 3

**Example 4.** Find x if (a) log_2(x) = 5, (b) log_x(81) = 4.

(a) x = 2^5 = 32.
(b) x^4 = 81 = 3^4. x = 3.
Answer: 32 and 3

**Example 5.** If log 2 = 0.3010 and log 3 = 0.4771, find log 72.

72 = 8 × 9 = 2^3 × 3^2. log 72 = 3 × 0.3010 + 2 × 0.4771 = 0.9030 + 0.9542 = 1.8572.
Answer: 1.8572

**Example 6.** Find log_2(3) × log_3(8).

Chain: the 3 cancels. log_2(8) = 3.
Answer: 3

**Example 7.** Find 1/log_2(6) + 1/log_3(6).

Swap: 1/log_2(6) = log_6(2) and 1/log_3(6) = log_6(3).
log_6(2) + log_6(3) = log_6(6) = 1.
Answer: 1

**Example 8.** Solve log(x) + log(x − 3) = 1.

log(x(x − 3)) = 1. So x(x − 3) = 10. x^2 − 3x − 10 = 0. (x − 5)(x + 2) = 0. x = 5 or −2.
x = −2 is not allowed, because log(−2) does not exist.
Answer: 5

**Example 9.** How many digits are there in 2^50? (log 2 = 0.3010)

log(2^50) = 50 × 0.3010 = 15.05. Whole part = 15. Digits = 16.
Answer: 16

## 4. Practice questions

Use log 2 = 0.3010 and log 3 = 0.4771 where needed.

| No. | Level | Use | Question |
|---|---|---|---|
| LG1-01 | Easy | Practice | Write 3^4 = 81 in log form. |
| LG1-02 | Easy | Practice | Write log_2(16) = 4 in index form. |
| LG1-03 | Easy | Practice | Find log_2(8). |
| LG1-04 | Easy | Practice | Find log(1000). |
| LG1-05 | Easy | Practice | Find log_5(125). |
| LG1-06 | Easy | Practice | Find log_9(1). |
| LG1-07 | Easy | Practice | Find log_6(6). |
| LG1-08 | Easy | Practice | Find log_3(1/9). |
| LG1-09 | Easy | Practice | Find log(0.01). |
| LG1-10 | Medium | Class | Find log_4(32). |
| LG1-11 | Medium | Practice | Find log_27(9). |
| LG1-12 | Medium | Practice | Find the log of 8 to the base √2. |
| LG1-13 | Medium | Practice | Find x if log_2(x) = 6. |
| LG1-14 | Medium | Practice | Find x if log_x(125) = 3. |
| LG1-15 | Medium | Practice | Find x if log(x) = −2. |
| LG1-16 | Medium | Class | Find x if log_x(4) = 1/2. |
| LG1-17 | Medium | Practice | Find log 4 + log 25. |
| LG1-18 | Medium | Practice | Find log_2(48) − log_2(3). |
| LG1-19 | Medium | Class | Find 3 log 2 + log 125. |
| LG1-20 | Medium | Practice | Find log 12. |
| LG1-21 | Medium | Class | Find log 15. |
| LG1-22 | Medium | Practice | Find log 0.5. |
| LG1-23 | Medium | Practice | Find log 32 ÷ log 4. |
| LG1-24 | Medium | Practice | Find log_3(5) × log_5(9). |
| LG1-25 | Medium | Practice | Find x if log_8(x) = 2/3. |
| LG1-26 | Medium | Practice | Find log_2(log_2(16)). |
| LG1-27 | Medium | Practice | Find log 25. |
| LG1-28 | Hard | Practice | Solve log(x) + log(x + 3) = 1. |
| LG1-29 | Hard | Class | Solve log_2(x) + log_2(x − 2) = 3. |
| LG1-30 | Hard | Practice | Solve log_3(x + 1) − log_3(x − 1) = 1. |
| LG1-31 | Hard | Practice | Solve 2 log(x) = log(4x − 4). |
| LG1-32 | Hard | Class | How many digits are there in 2^64? |
| LG1-33 | Hard | Practice | How many digits are there in 3^50? |
| LG1-34 | Hard | Practice | How many digits are there in 6^20? |
| LG1-35 | Hard | Class | Find 1/log_2(30) + 1/log_3(30) + 1/log_5(30). |
| LG1-36 | Hard | Class | Find log_2(3) × log_3(4) × log_4(5) × log_5(6) × log_6(7) × log_7(8). |
| LG1-37 | Hard | Practice | Find log_2(10), correct to 3 decimal places. |
| LG1-38 | Hard | Practice | Find log(a/b) + log(b/c) + log(c/a). |
| LG1-39 | Hard | Practice | Find x if log_2(log_3(x)) = 1. |

## 5. Answers

**LG1-01. Answer: log_3(81) = 4**
The base stays the base. The power becomes the log.

**LG1-02. Answer: 2^4 = 16**

**LG1-03. Answer: 3**
2^3 = 8.

**LG1-04. Answer: 3**
10^3 = 1000.

**LG1-05. Answer: 3**
5^3 = 125.

**LG1-06. Answer: 0**
The log of 1 to any base is 0.

**LG1-07. Answer: 1**
log_a(a) = 1.

**LG1-08. Answer: −2**
3^(−2) = 1/9.

**LG1-09. Answer: −2**
10^(−2) = 0.01.

**LG1-10. Answer: 5/2**
4^x = 32. 2^(2x) = 2^5. x = 5/2.

**LG1-11. Answer: 2/3**
27^x = 9. 3^(3x) = 3^2. x = 2/3.

**LG1-12. Answer: 6**
(√2)^x = 8. 2^(x/2) = 2^3. x = 6.

**LG1-13. Answer: 64**
x = 2^6 = 64.

**LG1-14. Answer: 5**
x^3 = 125. x = 5.

**LG1-15. Answer: 0.01**
x = 10^(−2) = 0.01.

**LG1-16. Answer: 16**
x^(1/2) = 4. Square both sides: x = 16.

**LG1-17. Answer: 2**
log(4 × 25) = log 100 = 2.

**LG1-18. Answer: 4**
log_2(48/3) = log_2(16) = 4.

**LG1-19. Answer: 3**
3 log 2 = log 8. log 8 + log 125 = log 1000 = 3.

**LG1-20. Answer: 1.0791**
12 = 2^2 × 3. 2 × 0.3010 + 0.4771 = 1.0791.

**LG1-21. Answer: 1.1761**
log 5 = 1 − 0.3010 = 0.6990. log 15 = log 3 + log 5 = 0.4771 + 0.6990 = 1.1761.

**LG1-22. Answer: −0.3010**
log(1/2) = log 1 − log 2 = 0 − 0.3010.

**LG1-23. Answer: 5/2**
log 32 = 5 log 2 and log 4 = 2 log 2. 5/2.

**LG1-24. Answer: 2**
Chain: log_3(9) = 2.

**LG1-25. Answer: 4**
x = 8^(2/3) = 2^2 = 4.

**LG1-26. Answer: 2**
log_2(16) = 4. log_2(4) = 2.

**LG1-27. Answer: 1.3980**
log 25 = 2 log 5 = 2 × 0.6990 = 1.3980.

**LG1-28. Answer: 2**
x(x + 3) = 10. x^2 + 3x − 10 = 0. (x + 5)(x − 2) = 0. x = 2. (x = −5 is not allowed.)

**LG1-29. Answer: 4**
x(x − 2) = 2^3 = 8. x^2 − 2x − 8 = 0. (x − 4)(x + 2) = 0. x = 4. (x = −2 is not allowed.)

**LG1-30. Answer: 2**
(x + 1)/(x − 1) = 3. x + 1 = 3x − 3. x = 2.

**LG1-31. Answer: 2**
log(x^2) = log(4x − 4). x^2 − 4x + 4 = 0. (x − 2)^2 = 0. x = 2.

**LG1-32. Answer: 20**
64 × 0.3010 = 19.264. Whole part 19. Digits = 20.

**LG1-33. Answer: 24**
50 × 0.4771 = 23.855. Whole part 23. Digits = 24.

**LG1-34. Answer: 16**
log 6 = 0.7781. 20 × 0.7781 = 15.562. Whole part 15. Digits = 16.

**LG1-35. Answer: 1**
Swap each: log_30(2) + log_30(3) + log_30(5) = log_30(30) = 1.

**LG1-36. Answer: 3**
Chain: everything in the middle cancels. log_2(8) = 3.

**LG1-37. Answer: 3.322**
log_2(10) = 1 / log_10(2) = 1/0.3010 = 3.322.

**LG1-38. Answer: 0**
log((a/b) × (b/c) × (c/a)) = log 1 = 0.

**LG1-39. Answer: 9**
log_3(x) = 2^1 = 2. x = 3^2 = 9.
