# Probability 1: Basics, Coins and Dice

Question code: PB1

## Class and practice

Questions marked **Class** are solved in class. Questions marked **Practice** are for the student to do alone.
Solved examples 1, 3, 4, 5 and 8 are done in class. The others are for self-study.

## 1. Theory

### What probability is

**Probability** is a number that tells how likely something is to happen.

Toss a coin. It can land on head or tail. Both are equally likely. So the chance of a head is 1 out of 2, written 1/2.

### The words used

- **Experiment:** an action whose result is not known in advance. Tossing a coin, rolling a die.
- **Outcome:** one possible result. "Head" is an outcome.
- **Sample space:** the list of all possible outcomes. For a die it is 1, 2, 3, 4, 5, 6.
- **Event:** the thing we are asking about. "Getting an even number" is an event.
- **Favourable outcomes:** the outcomes in which the event happens. For "even number" they are 2, 4, 6.

### The basic formula

Probability of an event = favourable outcomes / total outcomes

This works only when all the outcomes are equally likely.

Roll a die. Probability of an even number = 3/6 = 1/2.

So every probability question is two counting questions:
1. How many outcomes are there in all?
2. How many of them are favourable?

Always give the answer as a fraction in its lowest form.

### Probability is between 0 and 1

- An event that can never happen has probability 0. (Getting 7 on a die.)
- An event that is sure to happen has probability 1. (Getting a number less than 7 on a die.)
- Every other probability is between 0 and 1.

If your answer is more than 1, something is wrong.

### The event "not happening"

An event either happens or does not happen. So:

P(not E) = 1 − P(E)

If the probability of rain is 0.3, the probability of no rain is 0.7.

This gives a very useful shortcut:

P(at least one) = 1 − P(none)

### Coins

Each coin has 2 outcomes. So n coins have 2 × 2 × ... = 2^n outcomes. Tossing one coin n times is the same as tossing n coins once.

| Coins | Total outcomes | The outcomes |
|---|---|---|
| 1 | 2 | H, T |
| 2 | 4 | HH, HT, TH, TT |
| 3 | 8 | HHH, HHT, HTH, THH, HTT, THT, TTH, TTT |

Note that HT and TH are two different outcomes.

For 3 coins: 0 heads in 1 way, 1 head in 3 ways, 2 heads in 3 ways, 3 heads in 1 way.
For 4 coins (16 outcomes): 0, 1, 2, 3, 4 heads in 1, 4, 6, 4, 1 ways. These are 4C0, 4C1, 4C2, 4C3, 4C4.

### Dice

One die has 6 outcomes. Two dice have 6 × 6 = 36 outcomes. Three dice have 216 outcomes.

With two dice, (2, 5) and (5, 2) are two different outcomes.

Most questions on two dice ask about the sum. Learn this table:

| Sum | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 |
|---|---|---|---|---|---|---|---|---|---|---|---|
| Number of ways | 1 | 2 | 3 | 4 | 5 | 6 | 5 | 4 | 3 | 2 | 1 |

The ways go up by one until the sum is 7, then come down by one. The sum 7 is the most likely.

Example: a sum of 5 comes from (1, 4), (2, 3), (3, 2), (4, 1). That is 4 ways.

### Numbers chosen at random

"A number is chosen at random from 1 to 20" means each of the 20 numbers is equally likely. Count the numbers of the kind asked (primes, multiples, squares) and divide by 20.

### 53 Sundays in a year

An ordinary year has 365 days = 52 weeks + 1 day. A leap year has 366 days = 52 weeks + 2 days.

The 52 weeks give 52 Sundays for sure. A 53rd Sunday depends on the extra days.

- Ordinary year: the 1 extra day can be any of the 7 days. P(53 Sundays) = 1/7.
- Leap year: the 2 extra days are a pair of days in a row. There are 7 such pairs (Sun-Mon, Mon-Tue, ..., Sat-Sun). Two of them have a Sunday. P(53 Sundays) = 2/7.

## 2. Formulas and rules

### Rule 1: The basic formula

P(E) = favourable outcomes / total outcomes

### Rule 2: Limits

0 ≤ P(E) ≤ 1. Impossible event: 0. Sure event: 1.

### Rule 3: Not happening

P(not E) = 1 − P(E)

### Rule 4: At least one

P(at least one) = 1 − P(none)

### Rule 5: Coins

n coins: 2^n outcomes. Exactly r heads: nCr ways.

### Rule 6: Dice

One die: 6. Two dice: 36. Three dice: 216.
Two dice, number of ways for a sum s: (s − 1) if s is 7 or less, (13 − s) if s is 7 or more.

### Rule 7: 53 of a particular day

Ordinary year: 1/7. Leap year: 2/7.

## 3. Solved examples

**Example 1.** A die is rolled. Find the probability of getting (a) an even number, (b) a number greater than 4.

(a) Favourable: 2, 4, 6. 3/6 = 1/2.
(b) Favourable: 5, 6. 2/6 = 1/3.
Answer: (a) 1/2 (b) 1/3

**Example 2.** Two coins are tossed. Find the probability of getting exactly one head.

Outcomes: HH, HT, TH, TT. Favourable: HT, TH. 2/4 = 1/2.
Answer: 1/2

**Example 3.** Three coins are tossed. Find the probability of getting at least 2 heads.

Total = 8. Two heads: 3 ways. Three heads: 1 way. 4/8 = 1/2.
Answer: 1/2

**Example 4.** Three coins are tossed. Find the probability of getting at least one head.

P(no head) = P(TTT) = 1/8. P(at least one head) = 1 − 1/8 = 7/8.
Answer: 7/8

**Example 5.** Two dice are rolled. Find the probability that the sum is 8.

Total = 36. Sum 8: (2, 6), (3, 5), (4, 4), (5, 3), (6, 2). 5 ways. 5/36.
Answer: 5/36

**Example 6.** Two dice are rolled. Find the probability that the sum is at least 10.

Sum 10: 3 ways. Sum 11: 2 ways. Sum 12: 1 way. 6/36 = 1/6.
Answer: 1/6

**Example 7.** A number is chosen at random from 1 to 20. Find the probability that it is a prime number.

Primes: 2, 3, 5, 7, 11, 13, 17, 19. 8 numbers. 8/20 = 2/5.
Answer: 2/5

**Example 8.** Find the probability that a leap year has 53 Sundays.

366 days = 52 weeks + 2 days. The 2 extra days can be any of 7 pairs. Sunday is in 2 of them (Sat-Sun, Sun-Mon). 2/7.
Answer: 2/7

## 4. Practice questions

| No. | Level | Use | Question |
|---|---|---|---|
| PB1-01 | Easy | Practice | A die is rolled. Find the probability of getting 5. |
| PB1-02 | Easy | Practice | A die is rolled. Find the probability of getting an odd number. |
| PB1-03 | Easy | Practice | A die is rolled. Find the probability of getting a number less than 3. |
| PB1-04 | Easy | Practice | A coin is tossed. Find the probability of getting a tail. |
| PB1-05 | Easy | Practice | A die is rolled. Find the probability of getting a prime number. |
| PB1-06 | Easy | Practice | A die is rolled. Find the probability of getting 7. |
| PB1-07 | Easy | Practice | Two coins are tossed. Find the probability of getting two heads. |
| PB1-08 | Easy | Practice | A number is chosen at random from 1 to 10. Find the probability that it is even. |
| PB1-09 | Medium | Practice | Two coins are tossed. Find the probability of getting at least one tail. |
| PB1-10 | Medium | Class | Three coins are tossed. Find the probability of getting exactly 2 heads. |
| PB1-11 | Medium | Practice | Three coins are tossed. Find the probability of getting no head. |
| PB1-12 | Medium | Practice | Three coins are tossed. Find the probability of getting at most 1 head. |
| PB1-13 | Medium | Class | Two dice are rolled. Find the probability that the sum is 7. |
| PB1-14 | Medium | Practice | Two dice are rolled. Find the probability that the sum is 10. |
| PB1-15 | Medium | Practice | Two dice are rolled. Find the probability that the sum is 4 or less. |
| PB1-16 | Medium | Class | Two dice are rolled. Find the probability that both show the same number. |
| PB1-17 | Medium | Practice | Two dice are rolled. Find the probability that the product of the two numbers is 12. |
| PB1-18 | Medium | Practice | A number is chosen at random from 1 to 30. Find the probability that it is a multiple of 5. |
| PB1-19 | Medium | Practice | A number is chosen at random from 1 to 25. Find the probability that it is a perfect square. |
| PB1-20 | Medium | Practice | A number is chosen at random from 1 to 50. Find the probability that it is a multiple of 7. |
| PB1-21 | Medium | Practice | A letter is chosen at random from the letters of the word PROBABILITY. Find the probability that it is a vowel. |
| PB1-22 | Medium | Practice | The probability that it rains tomorrow is 0.35. Find the probability that it does not rain. |
| PB1-23 | Medium | Class | Find the probability that an ordinary year (not a leap year) has 53 Mondays. |
| PB1-24 | Medium | Practice | Two dice are rolled. Find the probability that the sum is a prime number. |
| PB1-25 | Hard | Practice | Two dice are rolled. Find the probability that the sum is a multiple of 3. |
| PB1-26 | Hard | Class | Two dice are rolled. Find the probability that the number on the first die is greater than the number on the second. |
| PB1-27 | Hard | Class | Two dice are rolled. Find the probability that at least one die shows 6. |
| PB1-28 | Hard | Class | Four coins are tossed. Find the probability of getting exactly 2 heads. |
| PB1-29 | Hard | Practice | Four coins are tossed. Find the probability of getting at least one head. |
| PB1-30 | Hard | Class | A number is chosen at random from 1 to 100. Find the probability that it is a multiple of 3 or 5. |
| PB1-31 | Hard | Practice | A two-digit number is chosen at random. Find the probability that it is a multiple of 9. |
| PB1-32 | Hard | Practice | Two dice are rolled. Find the probability that the difference of the two numbers is 2. |
| PB1-33 | Hard | Practice | Three dice are rolled. Find the probability that all three show the same number. |
| PB1-34 | Hard | Practice | Three dice are rolled. Find the probability that the sum is 4. |
| PB1-35 | Hard | Practice | Find the probability that a leap year has 53 Sundays or 53 Mondays. |

## 5. Answers

**PB1-01. Answer: 1/6**
1 favourable outcome out of 6.

**PB1-02. Answer: 1/2**
Favourable: 1, 3, 5. 3/6 = 1/2.

**PB1-03. Answer: 1/3**
Favourable: 1, 2. 2/6 = 1/3.

**PB1-04. Answer: 1/2**
1 favourable outcome out of 2.

**PB1-05. Answer: 1/2**
Primes: 2, 3, 5. 3/6 = 1/2.

**PB1-06. Answer: 0**
A die has no 7. The event is impossible.

**PB1-07. Answer: 1/4**
Only HH out of 4 outcomes.

**PB1-08. Answer: 1/2**
Even numbers: 2, 4, 6, 8, 10. 5/10 = 1/2.

**PB1-09. Answer: 3/4**
P(no tail) = P(HH) = 1/4. 1 − 1/4 = 3/4.

**PB1-10. Answer: 3/8**
HHT, HTH, THH. 3 out of 8.

**PB1-11. Answer: 1/8**
Only TTT out of 8.

**PB1-12. Answer: 1/2**
No head: 1 way. One head: 3 ways. 4/8 = 1/2.

**PB1-13. Answer: 1/6**
Sum 7 comes in 6 ways. 6/36 = 1/6.

**PB1-14. Answer: 1/12**
(4, 6), (5, 5), (6, 4). 3/36 = 1/12.

**PB1-15. Answer: 1/6**
Sum 2: 1 way. Sum 3: 2 ways. Sum 4: 3 ways. 6/36 = 1/6.

**PB1-16. Answer: 1/6**
(1, 1), (2, 2), ..., (6, 6). 6/36 = 1/6.

**PB1-17. Answer: 1/9**
(2, 6), (3, 4), (4, 3), (6, 2). 4/36 = 1/9.

**PB1-18. Answer: 1/5**
Multiples of 5: 5, 10, 15, 20, 25, 30. 6/30 = 1/5.

**PB1-19. Answer: 1/5**
Squares: 1, 4, 9, 16, 25. 5/25 = 1/5.

**PB1-20. Answer: 7/50**
Multiples of 7: 7, 14, 21, 28, 35, 42, 49. 7 numbers out of 50.

**PB1-21. Answer: 4/11**
The word has 11 letters. Vowels: O, A, I, I. 4 out of 11.

**PB1-22. Answer: 0.65**
1 − 0.35 = 0.65.

**PB1-23. Answer: 1/7**
365 days = 52 weeks + 1 day. The extra day is a Monday in 1 case out of 7.

**PB1-24. Answer: 5/12**
Prime sums: 2 (1 way), 3 (2 ways), 5 (4 ways), 7 (6 ways), 11 (2 ways). Total 15. 15/36 = 5/12.

**PB1-25. Answer: 1/3**
Sums 3, 6, 9, 12: 2 + 5 + 4 + 1 = 12 ways. 12/36 = 1/3.

**PB1-26. Answer: 5/12**
Out of 36 outcomes, 6 have equal numbers. In the other 30, the first is greater in half of them: 15. 15/36 = 5/12.

**PB1-27. Answer: 11/36**
No six on either die: 5 × 5 = 25 outcomes. At least one six: 36 − 25 = 11. 11/36.

**PB1-28. Answer: 3/8**
Total = 16. Exactly 2 heads: 4C2 = 6 ways. 6/16 = 3/8.

**PB1-29. Answer: 15/16**
P(no head) = 1/16. 1 − 1/16 = 15/16.

**PB1-30. Answer: 47/100**
Multiples of 3: 33. Multiples of 5: 20. Multiples of both (15): 6, counted twice. 33 + 20 − 6 = 47.

**PB1-31. Answer: 1/9**
Two-digit numbers: 10 to 99, which is 90 numbers. Multiples of 9: 18, 27, ..., 99, which is 10 numbers. 10/90 = 1/9.

**PB1-32. Answer: 2/9**
(1, 3), (2, 4), (3, 5), (4, 6) and their reverses. 8 ways. 8/36 = 2/9.

**PB1-33. Answer: 1/36**
(1, 1, 1) to (6, 6, 6): 6 ways out of 216. 6/216 = 1/36.

**PB1-34. Answer: 1/72**
Sum 4 needs the numbers 1, 1, 2 in some order: 3 ways. 3/216 = 1/72.

**PB1-35. Answer: 3/7**
The 2 extra days can be any of 7 pairs. Pairs with a Sunday or a Monday: Sat-Sun, Sun-Mon, Mon-Tue. 3/7.
