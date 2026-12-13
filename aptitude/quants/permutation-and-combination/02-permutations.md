# Permutation and Combination 2: Permutations

Question code: PN2

## Class and practice

Questions marked **Class** are solved in class. Questions marked **Practice** are for the student to do alone.
Solved examples 2, 3, 4, 5, 6 and 7 are done in class. The others are for self-study.

## 1. Theory

### What a permutation is

A **permutation** is an **arrangement**. The things are put in an order, and the order matters.

Take three letters A, B and C. Arrange two of them in a row:

AB, BA, AC, CA, BC, CB

There are 6 arrangements. AB and BA are counted as **different**, because the order is different.

Whenever the question is about a row, a queue, positions, ranks, or first, second and third, it is a permutation.

### The notation nPr

The number of ways to arrange r things chosen from n different things is written **nPr**.

It is just the boxes method from the last chapter. To fill r places from n things with no repetition:

nPr = n × (n − 1) × (n − 2) × ... (r factors)

5P2 = 5 × 4 = 20. Start at 5 and multiply 2 numbers going down.
6P3 = 6 × 5 × 4 = 120. Start at 6 and multiply 3 numbers going down.

When all n things are arranged, nPn = n!.

### Arrangements with conditions

Most test questions add a condition. There are five common ones.

**1. Some people must be together.**
Tie them together and treat them as **one block**. Arrange the block with the others. Then arrange the people inside the block.

5 people in a row, with A and B together: the block AB and the 3 others make 4 units. They arrange in 4! ways. Inside the block, A and B arrange in 2! ways. Total = 4! × 2! = 48.

**2. Two people must not be together.**
Count all the arrangements and subtract the ones where they are together.

Not together = total − together = 120 − 48 = 72.

**3. No two of several people may be together.**
Subtracting does not work here. Use the **gap method**.
First arrange the others. They create gaps between them and at the two ends. Put the special people into different gaps.

4 boys and 3 girls with no two girls together: arrange the 4 boys in 4! ways. They make 5 gaps. Place the 3 girls in 3 of the 5 gaps, in order: 5P3 ways.

**4. Someone has a fixed place.**
Put that person in place first. Then arrange the rest.

**5. Boys and girls sit alternately.**
Decide the pattern (BGBG... or GBGB...). Arrange the boys in their places and the girls in theirs.

## 2. Formulas and rules

### Rule 1: The formula

nPr = n! / (n − r)! = n × (n − 1) × ... (r factors)

### Rule 2: Special values

- nPn = n!
- nP1 = n
- nP0 = 1

### Rule 3: k particular things always together

(n − k + 1)! × k!

### Rule 4: Two particular things never together

n! − (n − 1)! × 2!

### Rule 5: No two of k things together (gap method)

If there are m other things: m! × (m + 1)Pk

### Rule 6: A fixed place

Fix that thing. Arrange the remaining (n − 1) things in (n − 1)! ways. If it can be at either of two places, multiply by 2.

### Rule 7: Alternate seating

- n boys and n girls: 2 × n! × n!
- n boys and (n − 1) girls, starting and ending with a boy: n! × (n − 1)!

### Rule 8: One thing before another

If A must come somewhere before B (not necessarily next to it), exactly half of all the arrangements qualify: n! / 2.

## 3. Solved examples

**Example 1.** Find 5P2 and 6P3.

5P2 = 5 × 4 = 20. 6P3 = 6 × 5 × 4 = 120.
Answer: 20 and 120

**Example 2.** 7 runners take part in a race. In how many ways can the gold, silver and bronze medals be won?

Order matters. 7P3 = 7 × 6 × 5 = 210.
Answer: 210

**Example 3.** In how many ways can 5 people stand in a row if A and B must be together?

Block AB and 3 others: 4 units, 4! = 24. Inside the block: 2! = 2. 24 × 2 = 48.
Answer: 48

**Example 4.** In how many ways can 5 people stand in a row if A and B must not be together?

Total = 5! = 120. Together = 48. Not together = 120 − 48 = 72.
Answer: 72

**Example 5.** In how many ways can 6 people stand in a row if A must be at one of the two ends?

A has 2 places. The other 5 arrange in 5! = 120 ways. 2 × 120 = 240.
Answer: 240

**Example 6.** In how many ways can 3 boys and 3 girls sit in a row alternately?

Two patterns: BGBGBG and GBGBGB. Boys: 3! ways. Girls: 3! ways. 2 × 6 × 6 = 72.
Answer: 72

**Example 7.** In how many ways can 4 boys and 3 girls sit in a row so that no two girls are together?

Arrange the boys: 4! = 24. They make 5 gaps. Place 3 girls in the gaps: 5P3 = 60. 24 × 60 = 1,440.
Answer: 1,440

**Example 8.** If nP2 = 56, find n.

n × (n − 1) = 56. 8 × 7 = 56. So n = 8.
Answer: 8

## 4. Practice questions

| No. | Level | Use | Question |
|---|---|---|---|
| PN2-01 | Easy | Practice | Find 4P2. |
| PN2-02 | Easy | Practice | Find 5P3. |
| PN2-03 | Easy | Practice | Find 6P1. |
| PN2-04 | Easy | Practice | Find 3P3. |
| PN2-05 | Easy | Practice | Find 7P2. |
| PN2-06 | Easy | Practice | In how many ways can 4 different books be arranged on a shelf? |
| PN2-07 | Easy | Practice | Find 10P2. |
| PN2-08 | Medium | Practice | Find 8P3. |
| PN2-09 | Medium | Practice | 5 runners take part in a race. In how many ways can the first and second places be taken? |
| PN2-10 | Medium | Class | In how many ways can 6 people be seated on 3 chairs? |
| PN2-11 | Medium | Practice | If nP2 = 30, find n. |
| PN2-12 | Medium | Practice | In how many ways can 4 people stand in a row if A and B must be together? |
| PN2-13 | Medium | Class | In how many ways can 6 people stand in a row if A and B must be together? |
| PN2-14 | Medium | Class | In how many ways can 6 people stand in a row if A and B must not be together? |
| PN2-15 | Medium | Practice | In how many ways can 7 different books be arranged on a shelf if 2 particular books must be together? |
| PN2-16 | Medium | Practice | In how many ways can 5 people stand in a row if A must be first? |
| PN2-17 | Medium | Practice | In how many ways can 2 boys and 2 girls sit in a row alternately? |
| PN2-18 | Medium | Class | In how many ways can 4 boys and 4 girls sit in a row alternately? |
| PN2-19 | Medium | Practice | 5 people stand in a row for a photo. A must be in the middle. In how many ways can they stand? |
| PN2-20 | Medium | Practice | A club has 10 members. In how many ways can a chairman, a vice-chairman and a treasurer be chosen? |
| PN2-21 | Medium | Practice | In how many ways can 3 books out of 5 different books be arranged on a shelf? |
| PN2-22 | Hard | Class | In how many ways can 3 boys and 2 girls sit in a row so that the two girls are not together? |
| PN2-23 | Hard | Class | In how many ways can 5 boys and 3 girls sit in a row so that no two girls are together? |
| PN2-24 | Hard | Practice | In how many ways can 6 people stand in a row if A, B and C must all be together? |
| PN2-25 | Hard | Practice | 3 different maths books and 2 different physics books are to be arranged on a shelf so that books of the same subject are together. In how many ways can this be done? |
| PN2-26 | Hard | Practice | In how many ways can 7 people stand in a row if two particular people must be at the two ends? |
| PN2-27 | Hard | Practice | 4 men and 3 women stand in a row. The women must be in the even places. In how many ways can they stand? |
| PN2-28 | Hard | Practice | If nP3 = 210, find n. |
| PN2-29 | Hard | Class | In how many ways can 5 people stand in a row if A must be somewhere to the left of B? |
| PN2-30 | Hard | Practice | In how many ways can 3 boys and 3 girls sit in a row if all the girls must be together? |
| PN2-31 | Hard | Practice | In how many ways can 6 people stand in a row if A must not be at either end? |
| PN2-32 | Hard | Practice | 4 different maths books, 3 different English books and 2 different Tamil books are to be arranged on a shelf so that books of the same subject are together. In how many ways can this be done? |

## 5. Answers

**PN2-01. Answer: 12**
4 × 3 = 12.

**PN2-02. Answer: 60**
5 × 4 × 3 = 60.

**PN2-03. Answer: 6**
nP1 = n.

**PN2-04. Answer: 6**
3! = 6.

**PN2-05. Answer: 42**
7 × 6 = 42.

**PN2-06. Answer: 24**
4! = 24.

**PN2-07. Answer: 90**
10 × 9 = 90.

**PN2-08. Answer: 336**
8 × 7 × 6 = 336.

**PN2-09. Answer: 20**
5P2 = 5 × 4 = 20.

**PN2-10. Answer: 120**
6P3 = 6 × 5 × 4 = 120.

**PN2-11. Answer: 6**
n × (n − 1) = 30. 6 × 5 = 30.

**PN2-12. Answer: 12**
Block AB and 2 others: 3! = 6. Inside the block: 2. 6 × 2 = 12.

**PN2-13. Answer: 240**
Block AB and 4 others: 5! = 120. Inside the block: 2. 120 × 2 = 240.

**PN2-14. Answer: 480**
Total = 6! = 720. Together = 240. 720 − 240 = 480.

**PN2-15. Answer: 1,440**
The block and 5 others: 6! = 720. Inside the block: 2. 720 × 2 = 1,440.

**PN2-16. Answer: 24**
Fix A. The other 4 arrange in 4! = 24 ways.

**PN2-17. Answer: 8**
2 patterns × 2! × 2! = 8.

**PN2-18. Answer: 1,152**
2 patterns × 4! × 4! = 2 × 24 × 24 = 1,152.

**PN2-19. Answer: 24**
Fix A in the middle. The other 4 arrange in 4! = 24 ways.

**PN2-20. Answer: 720**
10P3 = 10 × 9 × 8 = 720.

**PN2-21. Answer: 60**
5P3 = 5 × 4 × 3 = 60.

**PN2-22. Answer: 72**
Arrange the 3 boys: 3! = 6. They make 4 gaps. Place 2 girls: 4P2 = 12. 6 × 12 = 72.
Check: total 120 − together 48 = 72.

**PN2-23. Answer: 14,400**
Arrange the 5 boys: 5! = 120. They make 6 gaps. Place 3 girls: 6P3 = 120. 120 × 120 = 14,400.

**PN2-24. Answer: 144**
Block ABC and 3 others: 4! = 24. Inside the block: 3! = 6. 24 × 6 = 144.

**PN2-25. Answer: 24**
Two subject blocks: 2! = 2. Maths books inside: 3! = 6. Physics books inside: 2! = 2. 2 × 6 × 2 = 24.

**PN2-26. Answer: 240**
The two people swap ends in 2 ways. The other 5 arrange in 5! = 120 ways. 2 × 120 = 240.

**PN2-27. Answer: 144**
There are 3 even places (2nd, 4th, 6th) for the 3 women: 3! = 6. The 4 men take the 4 odd places: 4! = 24. 6 × 24 = 144.

**PN2-28. Answer: 7**
n × (n − 1) × (n − 2) = 210. 7 × 6 × 5 = 210.

**PN2-29. Answer: 60**
In half of all the arrangements A is to the left of B. 120 ÷ 2 = 60.

**PN2-30. Answer: 144**
The girls' block and 3 boys: 4! = 24. Inside the block: 3! = 6. 24 × 6 = 144.

**PN2-31. Answer: 480**
A can take any of the 4 middle places. The other 5 arrange in 5! = 120 ways. 4 × 120 = 480.

**PN2-32. Answer: 1,728**
Three subject blocks: 3! = 6. Inside: 4! = 24, 3! = 6 and 2! = 2. 6 × 24 × 6 × 2 = 1,728.
