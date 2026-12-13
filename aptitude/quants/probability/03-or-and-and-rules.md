# Probability 3: The OR and AND Rules

Question code: PB3

## Class and practice

Questions marked **Class** are solved in class. Questions marked **Practice** are for the student to do alone.
Solved examples 1, 3, 4, 5, 6 and 8 are done in class. The others are for self-study.

## 1. Theory

So far every answer came from counting outcomes. In this chapter the probabilities of small events are joined to get the probability of a bigger event. There are two joining words: **OR** and **AND**.

### The OR rule (addition)

"A or B" means A happens, or B happens, or both happen.

P(A or B) = P(A) + P(B) − P(A and B)

Why subtract? The outcomes where both happen are inside A and also inside B. They have been counted twice. Subtract them once.

Roll a die. A = even number (2, 4, 6). B = multiple of 3 (3, 6).
P(A or B) = 3/6 + 2/6 − 1/6 = 4/6 = 2/3. The number 6 was counted twice.

### Events that cannot happen together

Two events are **mutually exclusive** if they cannot both happen at the same time. A card cannot be a king and a queen at once.

Then P(A and B) = 0, and the rule becomes simple addition:

P(A or B) = P(A) + P(B)

### The AND rule (multiplication)

Two events are **independent** if one does not affect the other. A coin toss does not affect a die roll. A's shot at a target does not affect B's shot.

For independent events:

P(A and B) = P(A) × P(B)

A coin and a die: P(head and 6) = 1/2 × 1/6 = 1/12.

### At least one

"At least one happens" is the opposite of "none happens".

P(at least one) = 1 − P(none) = 1 − P(A fails) × P(B fails)

A solves a problem with probability 1/2. B solves it with probability 1/3. The problem is solved if at least one of them solves it.
P(neither solves) = 1/2 × 2/3 = 1/3. P(solved) = 1 − 1/3 = 2/3.

### Exactly one

"Exactly one happens" has two cases: A happens and B fails, **or** A fails and B happens. Find each with the AND rule, then add.

P(exactly one) = P(A) × P(not B) + P(not A) × P(B)

The same formula answers "A and B contradict each other". They contradict when one speaks the truth and the other lies.

### Drawing one after another

A bag has 3 red and 2 blue balls. Two balls are drawn one after another.

**With replacement** (the first ball is put back): the bag is the same for the second draw. The draws are independent.
P(both red) = 3/5 × 3/5 = 9/25.

**Without replacement** (the first ball is not put back): the bag changes. After one red ball is taken, 2 red balls are left out of 4.
P(both red) = 3/5 × 2/4 = 3/10.

Multiply along the path, using the new bag at each step. A tree diagram shows every path:

![Tree diagram for two draws without replacement](tree-two-draws.svg)

The four results add up to 1. To get "one red and one blue", add the two middle paths: 3/10 + 3/10 = 3/5.

### Odds

Odds compare the chances for and against.

- **Odds in favour** = favourable : unfavourable
- **Odds against** = unfavourable : favourable

If the odds in favour are a : b, then P = a / (a + b).
If the odds against are a : b, then P = b / (a + b).

## 2. Formulas and rules

### Rule 1: OR rule

P(A or B) = P(A) + P(B) − P(A and B)

### Rule 2: OR rule for mutually exclusive events

P(A or B) = P(A) + P(B)

### Rule 3: AND rule for independent events

P(A and B) = P(A) × P(B)

### Rule 4: At least one

P(at least one) = 1 − P(not A) × P(not B)

### Rule 5: None

P(none) = P(not A) × P(not B)

### Rule 6: Exactly one

P(exactly one) = P(A) × P(not B) + P(not A) × P(B)

### Rule 7: One after another

- With replacement: the probabilities stay the same. Multiply.
- Without replacement: the total and the favourable count go down by one each time. Multiply.

### Rule 8: The same event repeated n times

P(at least once) = 1 − (probability of failing)^n

### Rule 9: Odds

Odds in favour a : b gives P = a / (a + b). Odds against a : b gives P = b / (a + b).

## 3. Solved examples

**Example 1.** A die is rolled. Find the probability of getting an even number or a multiple of 3.

P(even) = 3/6. P(multiple of 3) = 2/6. P(both) = 1/6 (the number 6).
3/6 + 2/6 − 1/6 = 4/6 = 2/3.
Answer: 2/3

**Example 2.** P(A) = 0.5, P(B) = 0.3 and P(A and B) = 0.1. Find P(A or B).

0.5 + 0.3 − 0.1 = 0.7.
Answer: 0.7

**Example 3.** A solves a problem with probability 1/2 and B with probability 1/3. They try independently. Find the probability that (a) both solve it, (b) the problem is solved.

(a) 1/2 × 1/3 = 1/6.
(b) P(neither) = 1/2 × 2/3 = 1/3. P(solved) = 1 − 1/3 = 2/3.
Answer: (a) 1/6 (b) 2/3

**Example 4.** A hits a target with probability 3/4 and B with probability 2/3. Each shoots once. Find the probability that exactly one of them hits.

A hits and B misses: 3/4 × 1/3 = 3/12. A misses and B hits: 1/4 × 2/3 = 2/12.
3/12 + 2/12 = 5/12.
Answer: 5/12

**Example 5.** A bag has 3 red and 2 blue balls. Two balls are drawn one after another. Find the probability that both are red if the first ball is (a) put back, (b) not put back.

(a) 3/5 × 3/5 = 9/25.
(b) 3/5 × 2/4 = 6/20 = 3/10.
Answer: (a) 9/25 (b) 3/10

**Example 6.** A speaks the truth 3 times out of 4. B speaks the truth 4 times out of 5. Find the probability that they contradict each other on the same fact.

A true and B false: 3/4 × 1/5 = 3/20. A false and B true: 1/4 × 4/5 = 4/20.
3/20 + 4/20 = 7/20.
Answer: 7/20

**Example 7.** The odds in favour of an event are 3 : 5. Find its probability.

3 / (3 + 5) = 3/8.
Answer: 3/8

**Example 8.** A die is rolled 2 times. Find the probability of getting a six at least once.

P(no six in one roll) = 5/6. P(no six in 2 rolls) = 5/6 × 5/6 = 25/36. 1 − 25/36 = 11/36.
Answer: 11/36

## 4. Practice questions

In these questions, different people act independently.

| No. | Level | Use | Question |
|---|---|---|---|
| PB3-01 | Easy | Practice | A and B are mutually exclusive events. P(A) = 0.4 and P(B) = 0.3. Find P(A or B). |
| PB3-02 | Easy | Practice | A and B are independent events. P(A) = 1/2 and P(B) = 1/3. Find P(A and B). |
| PB3-03 | Easy | Practice | A die is rolled. Find the probability of getting 2 or 5. |
| PB3-04 | Easy | Practice | A coin is tossed twice. Find the probability of getting a head both times. |
| PB3-05 | Easy | Practice | A card is drawn from a pack. Find the probability that it is an ace or a king. |
| PB3-06 | Easy | Practice | The odds in favour of an event are 2 : 3. Find its probability. |
| PB3-07 | Easy | Practice | The probability of an event is 1/4. Find the odds against it. |
| PB3-08 | Easy | Practice | A coin is tossed and a die is rolled. Find the probability of getting a head and a 6. |
| PB3-09 | Medium | Practice | P(A) = 0.6, P(B) = 0.5 and P(A and B) = 0.3. Find P(A or B). |
| PB3-10 | Medium | Practice | P(A) = 1/3, P(B) = 1/4 and P(A or B) = 1/2. Find P(A and B). |
| PB3-11 | Medium | Practice | A die is rolled. Find the probability of getting an odd number or a prime number. |
| PB3-12 | Medium | Class | A card is drawn from a pack. Find the probability that it is a spade or a face card. |
| PB3-13 | Medium | Practice | A number is chosen at random from 1 to 20. Find the probability that it is a multiple of 2 or 3. |
| PB3-14 | Medium | Practice | A solves a problem with probability 1/3 and B with probability 1/4. Find the probability that both solve it. |
| PB3-15 | Medium | Practice | A solves a problem with probability 1/3 and B with probability 1/4. Find the probability that neither solves it. |
| PB3-16 | Medium | Practice | A solves a problem with probability 1/3 and B with probability 1/4. Find the probability that the problem is solved. |
| PB3-17 | Medium | Practice | A bag has 4 red and 6 blue balls. Two balls are drawn one after another, and the first is put back. Find the probability that both are red. |
| PB3-18 | Medium | Class | A bag has 4 red and 6 blue balls. Two balls are drawn one after another, and the first is not put back. Find the probability that both are red. |
| PB3-19 | Medium | Class | A bag has 5 white and 3 black balls. Two balls are drawn one after another without replacement. Find the probability that the first is white and the second is black. |
| PB3-20 | Medium | Practice | A hits a target with probability 4/5 and B with probability 3/4. Each shoots once. Find the probability that both hit. |
| PB3-21 | Medium | Class | A hits a target with probability 4/5 and B with probability 3/4. Each shoots once. Find the probability that the target is hit at least once. |
| PB3-22 | Medium | Practice | A die is rolled twice. Find the probability of getting an even number the first time and a number greater than 4 the second time. |
| PB3-23 | Medium | Practice | The odds against an event are 5 : 2. Find its probability. |
| PB3-24 | Medium | Class | A husband and wife attend an interview. The probability that the husband is selected is 1/7 and that the wife is selected is 1/5. Find the probability that only one of them is selected. |
| PB3-25 | Hard | Class | A, B and C solve a problem with probabilities 1/2, 1/3 and 1/4. Find the probability that the problem is solved. |
| PB3-26 | Hard | Practice | A, B and C solve a problem with probabilities 1/2, 1/3 and 1/4. Find the probability that exactly one of them solves it. |
| PB3-27 | Hard | Practice | A speaks the truth in 70% of cases and B in 80% of cases. Find the probability that they contradict each other on the same fact. |
| PB3-28 | Hard | Practice | Bag A has 3 red and 5 blue balls. Bag B has 4 red and 4 blue balls. One ball is drawn from each bag. Find the probability that both are red. |
| PB3-29 | Hard | Class | Bag A has 3 red and 5 blue balls. Bag B has 4 red and 4 blue balls. One ball is drawn from each bag. Find the probability that both are of the same colour. |
| PB3-30 | Hard | Class | Bag A has 2 red and 3 blue balls. Bag B has 4 red and 1 blue ball. A bag is chosen at random and one ball is drawn from it. Find the probability that the ball is red. |
| PB3-31 | Hard | Practice | A bag has 5 red and 4 blue balls. Three balls are drawn one after another without replacement. Find the probability that all three are red. |
| PB3-32 | Hard | Practice | A die is rolled 3 times. Find the probability of getting a six at least once. |
| PB3-33 | Hard | Practice | A shooter hits a target with probability 2/5 on every shot. He fires 3 shots. Find the probability that he hits the target at least once. |
| PB3-34 | Hard | Practice | Two cards are drawn from a pack one after another without replacement. Find the probability that the first is an ace and the second is a king. |
| PB3-35 | Hard | Practice | A machine makes parts, and each part is defective with probability 0.1. Three parts are taken. Find the probability that exactly one is defective. |

## 5. Answers

**PB3-01. Answer: 0.7**
0.4 + 0.3 = 0.7.

**PB3-02. Answer: 1/6**
1/2 × 1/3 = 1/6.

**PB3-03. Answer: 1/3**
1/6 + 1/6 = 2/6 = 1/3.

**PB3-04. Answer: 1/4**
1/2 × 1/2 = 1/4.

**PB3-05. Answer: 2/13**
4/52 + 4/52 = 8/52 = 2/13.

**PB3-06. Answer: 2/5**
2 / (2 + 3) = 2/5.

**PB3-07. Answer: 3 : 1**
P(not happening) = 3/4. Odds against = 3/4 : 1/4 = 3 : 1.

**PB3-08. Answer: 1/12**
1/2 × 1/6 = 1/12.

**PB3-09. Answer: 0.8**
0.6 + 0.5 − 0.3 = 0.8.

**PB3-10. Answer: 1/12**
P(A and B) = P(A) + P(B) − P(A or B) = 1/3 + 1/4 − 1/2 = 4/12 + 3/12 − 6/12 = 1/12.

**PB3-11. Answer: 2/3**
Odd: 1, 3, 5. Prime: 2, 3, 5. Both: 3, 5. 3/6 + 3/6 − 2/6 = 4/6 = 2/3.

**PB3-12. Answer: 11/26**
13 spades + 12 face cards − 3 spade face cards = 22. 22/52 = 11/26.

**PB3-13. Answer: 13/20**
Multiples of 2: 10. Multiples of 3: 6. Multiples of 6: 3. 10 + 6 − 3 = 13. 13/20.

**PB3-14. Answer: 1/12**
1/3 × 1/4 = 1/12.

**PB3-15. Answer: 1/2**
2/3 × 3/4 = 6/12 = 1/2.

**PB3-16. Answer: 1/2**
1 − P(neither) = 1 − 1/2 = 1/2.

**PB3-17. Answer: 4/25**
4/10 × 4/10 = 16/100 = 4/25.

**PB3-18. Answer: 2/15**
4/10 × 3/9 = 12/90 = 2/15.

**PB3-19. Answer: 15/56**
5/8 × 3/7 = 15/56.

**PB3-20. Answer: 3/5**
4/5 × 3/4 = 12/20 = 3/5.

**PB3-21. Answer: 19/20**
Both miss: 1/5 × 1/4 = 1/20. 1 − 1/20 = 19/20.

**PB3-22. Answer: 1/6**
P(even) = 1/2. P(greater than 4) = 2/6 = 1/3. 1/2 × 1/3 = 1/6.

**PB3-23. Answer: 2/7**
2 / (5 + 2) = 2/7.

**PB3-24. Answer: 2/7**
Husband only: 1/7 × 4/5 = 4/35. Wife only: 6/7 × 1/5 = 6/35. 4/35 + 6/35 = 10/35 = 2/7.

**PB3-25. Answer: 3/4**
None solves: 1/2 × 2/3 × 3/4 = 1/4. 1 − 1/4 = 3/4.

**PB3-26. Answer: 11/24**
Only A: 1/2 × 2/3 × 3/4 = 6/24.
Only B: 1/2 × 1/3 × 3/4 = 3/24.
Only C: 1/2 × 2/3 × 1/4 = 2/24.
Total = 11/24.

**PB3-27. Answer: 19/50**
A true and B false: 0.7 × 0.2 = 0.14. A false and B true: 0.3 × 0.8 = 0.24. 0.14 + 0.24 = 0.38 = 19/50.

**PB3-28. Answer: 3/16**
3/8 × 4/8 = 12/64 = 3/16.

**PB3-29. Answer: 1/2**
Both red: 3/8 × 4/8 = 12/64. Both blue: 5/8 × 4/8 = 20/64. 32/64 = 1/2.

**PB3-30. Answer: 3/5**
Bag A and red: 1/2 × 2/5 = 1/5. Bag B and red: 1/2 × 4/5 = 2/5. 1/5 + 2/5 = 3/5.

**PB3-31. Answer: 5/42**
5/9 × 4/8 × 3/7 = 60/504 = 5/42.

**PB3-32. Answer: 91/216**
No six in 3 rolls: 5/6 × 5/6 × 5/6 = 125/216. 1 − 125/216 = 91/216.

**PB3-33. Answer: 98/125**
Misses all 3: 3/5 × 3/5 × 3/5 = 27/125. 1 − 27/125 = 98/125.

**PB3-34. Answer: 4/663**
4/52 × 4/51 = 16/2,652 = 4/663.

**PB3-35. Answer: 0.243**
One part defective and two good: 0.1 × 0.9 × 0.9 = 0.081. The defective part can be the first, second or third: 3 × 0.081 = 0.243.
