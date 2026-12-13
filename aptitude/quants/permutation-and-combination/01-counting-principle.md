# Permutation and Combination 1: The Counting Principle

Question code: PN1

## Class and practice

Questions marked **Class** are solved in class. Questions marked **Practice** are for the student to do alone.
Solved examples 1, 2, 4, 5, 6 and 7 are done in class. The others are for self-study.

## 1. Theory

### Counting without listing

"How many 3-digit numbers can be made from the digits 1, 2, 3, 4 and 5?"

You could write them all down and count. But there are 125 of them. In other questions there are thousands.
This topic is about **counting the number of ways without listing them**.

Everything in Permutation and Combination grows out of two small rules. Learn these two well and the rest becomes easy.

### Rule of AND: multiply

A boy has 3 shirts and 4 trousers. How many different outfits can he wear?

He must choose a shirt **and** a trouser. For each of the 3 shirts, there are 4 trousers to go with it.
So there are 3 × 4 = 12 outfits.

When one thing has to be done **and then** another, multiply the number of ways.

### Rule of OR: add

A man can go from A to B by any of 3 buses **or** any of 2 trains. In how many ways can he go?

He takes a bus **or** a train, not both. So there are 3 + 2 = 5 ways.

When **either** one thing **or** another is done (not both), add the number of ways.

### How to tell AND from OR

Ask: "Do I have to do all of these, or just one of them?"

- All of them, one after the other → AND → multiply
- Just one of them → OR → add

### The boxes method

For questions about forming numbers, passwords or arrangements, draw one box for each place to be filled.
Write in each box the number of choices for that place. Then multiply.

3-digit numbers from 1, 2, 3, 4, 5 with no digit repeated:

| Hundreds | Tens | Units |
|---|---|---|
| 5 choices | 4 choices | 3 choices |

5 × 4 × 3 = 60.

If digits may be repeated, every box has 5 choices: 5 × 5 × 5 = 125.

### Fill the difficult box first

Some places have a condition. Fill those places first.

- **A number cannot start with 0.** So when 0 is one of the digits, fill the first place first.
- **An even number must end in an even digit.** Fill the units place first.
- **A number divisible by 5 must end in 0 or 5.** Fill the units place first.

Sometimes two conditions clash, like "even" and "0 is one of the digits". Then split the question into cases (units digit is 0, units digit is not 0), count each case, and add.

### Factorial

The number of ways to arrange 5 people in a row is 5 × 4 × 3 × 2 × 1.
This product is written 5! and read "5 factorial".

n! is the number of ways to arrange n different things in a row.

## 2. Formulas and rules

### Rule 1: Multiplication (AND)

If one job can be done in m ways and a second job in n ways, both together can be done in m × n ways.

### Rule 2: Addition (OR)

If one job can be done in m ways and a second job in n ways, and only one of them is done, there are m + n ways.

### Rule 3: Filling r places from n different things

- Repetition allowed: n × n × n ... = nʳ
- Repetition not allowed: n × (n − 1) × (n − 2) ... (r factors)

### Rule 4: Arranging n different things in a row

n! = n × (n − 1) × (n − 2) × ... × 1

### Rule 5: Restricted places first

Fill the place that has a condition before the others.

### Rule 6: Cases

When one condition changes the count for another place, split into cases and add the results.

### Rule 7: Common counts

- A coin tossed n times: 2ⁿ outcomes
- A die thrown n times: 6ⁿ outcomes
- n letters posted into m boxes: mⁿ ways (each letter chooses a box)

## 3. Solved examples

**Example 1.** A boy has 3 shirts and 4 trousers. How many different outfits can he wear?

A shirt and a trouser: 3 × 4 = 12.
Answer: 12

**Example 2.** A man can travel from A to B by any of 3 buses or any of 2 trains. In how many ways can he make the journey?

A bus or a train: 3 + 2 = 5.
Answer: 5

**Example 3.** There are 4 roads from A to B and 3 roads from B to C. In how many ways can a man go from A to C and come back, without using any road twice?

Going: 4 × 3 = 12. Coming back: 2 roads are left from C to B and 3 roads are left from B to A, so 2 × 3 = 6.
12 × 6 = 72.
Answer: 72

**Example 4.** How many 3-digit numbers can be made from the digits 1, 2, 3, 4 and 5 (a) without repeating a digit, (b) if digits may be repeated?

(a) 5 × 4 × 3 = 60. (b) 5 × 5 × 5 = 125.
Answer: 60 and 125

**Example 5.** How many 3-digit numbers can be made from the digits 0, 1, 2, 3 and 4 without repeating a digit?

The hundreds place cannot be 0, so it has 4 choices. The tens place has 4 choices left (0 is allowed now). The units place has 3.
4 × 4 × 3 = 48.
Answer: 48

**Example 6.** How many 3-digit even numbers can be made from the digits 1, 2, 3, 4 and 5 without repeating a digit?

Fill the units place first: it must be 2 or 4, so 2 choices. Then the hundreds place has 4 choices and the tens place has 3.
2 × 4 × 3 = 24.
Answer: 24

**Example 7.** In how many ways can 5 people stand in a row?

5! = 5 × 4 × 3 × 2 × 1 = 120.
Answer: 120

**Example 8.** A coin is tossed 3 times. How many different outcomes are possible?

Each toss has 2 results: 2 × 2 × 2 = 8.
Answer: 8

## 4. Practice questions

"No repetition" means a digit or letter cannot be used twice.

| No. | Level | Use | Question |
|---|---|---|---|
| PN1-01 | Easy | Practice | A man has 2 shirts and 3 ties. In how many ways can he wear a shirt and a tie? |
| PN1-02 | Easy | Practice | A shop has 4 kinds of pens and 5 kinds of pencils. In how many ways can a boy buy one item? |
| PN1-03 | Easy | Practice | Find 4!. |
| PN1-04 | Easy | Practice | A coin is tossed twice. How many outcomes are possible? |
| PN1-05 | Easy | Practice | A die is thrown twice. How many outcomes are possible? |
| PN1-06 | Easy | Class | There are 5 roads from A to B and 2 roads from B to C. In how many ways can a man go from A to C through B? |
| PN1-07 | Easy | Practice | An ice-cream shop has 3 flavours and 2 kinds of cone. How many different ice-creams can be made? |
| PN1-08 | Easy | Practice | Find 6! ÷ 4!. |
| PN1-09 | Medium | Practice | How many 3-digit numbers can be made from 1, 2, 3 and 4 with no repetition? |
| PN1-10 | Medium | Practice | How many 3-digit numbers can be made from 1, 2, 3 and 4 if repetition is allowed? |
| PN1-11 | Medium | Practice | How many 4-digit numbers can be made from 1, 2, 3, 4, 5 and 6 with no repetition? |
| PN1-12 | Medium | Class | How many 2-digit numbers can be made from 0, 1, 2 and 3 with no repetition? |
| PN1-13 | Medium | Practice | In how many ways can 4 friends sit in a row? |
| PN1-14 | Medium | Class | How many 3-digit odd numbers can be made from 1, 2, 3, 4 and 5 with no repetition? |
| PN1-15 | Medium | Practice | How many 4-letter passwords can be made from the letters A, B, C, D and E if repetition is allowed? |
| PN1-16 | Medium | Practice | A club has 6 members. In how many ways can a president and a secretary be chosen? |
| PN1-17 | Medium | Practice | A menu has 3 starters, 4 main dishes and 2 desserts. In how many ways can a meal of one starter, one main dish and one dessert be chosen? |
| PN1-18 | Medium | Practice | A number plate has 2 letters followed by 2 digits. Repetition is allowed. How many number plates are possible? |
| PN1-19 | Medium | Class | How many 3-digit numbers can be made from 0, 1, 2, 3, 4 and 5 with no repetition? |
| PN1-20 | Medium | Practice | A test has 5 true-or-false questions. In how many ways can it be answered? |
| PN1-21 | Medium | Practice | 3 different prizes are to be given to 5 students. No student can get more than one. In how many ways can this be done? |
| PN1-22 | Medium | Practice | There are 3 roads from A to B and 4 roads from B to C. In how many ways can a man go from A to C and come back? |
| PN1-23 | Hard | Class | How many 3-digit even numbers can be made from 0, 1, 2, 3 and 4 with no repetition? |
| PN1-24 | Hard | Practice | How many 3-digit numbers have all their digits odd? Repetition is allowed. |
| PN1-25 | Hard | Practice | How many 4-digit numbers greater than 3,000 can be made from 1, 2, 3 and 4 with no repetition? |
| PN1-26 | Hard | Class | In how many ways can 3 letters be posted into 4 letter boxes? |
| PN1-27 | Hard | Practice | 3 prizes are to be given to 5 students. A student may get any number of prizes. In how many ways can this be done? |
| PN1-28 | Hard | Practice | There are 4 roads between A and B. In how many ways can a man go from A to B and come back by a different road? |
| PN1-29 | Hard | Class | How many 3-digit numbers divisible by 5 can be made from 0, 1, 2, 3, 4 and 5 with no repetition? |
| PN1-30 | Hard | Practice | How many 3-digit numbers have no digit repeated? |
| PN1-31 | Hard | Practice | A test has 6 questions, each with 4 options. In how many ways can it be answered? |
| PN1-32 | Hard | Practice | A signal is made by flying 2 flags, one above the other. There are 5 flags of different colours. How many signals can be made? |

## 5. Answers

**PN1-01. Answer: 6**
A shirt and a tie: 2 × 3 = 6.

**PN1-02. Answer: 9**
A pen or a pencil: 4 + 5 = 9.

**PN1-03. Answer: 24**
4 × 3 × 2 × 1 = 24.

**PN1-04. Answer: 4**
2 × 2 = 4.

**PN1-05. Answer: 36**
6 × 6 = 36.

**PN1-06. Answer: 10**
5 × 2 = 10.

**PN1-07. Answer: 6**
3 × 2 = 6.

**PN1-08. Answer: 30**
6 × 5 = 30.

**PN1-09. Answer: 24**
4 × 3 × 2 = 24.

**PN1-10. Answer: 64**
4 × 4 × 4 = 64.

**PN1-11. Answer: 360**
6 × 5 × 4 × 3 = 360.

**PN1-12. Answer: 9**
The tens place cannot be 0: 3 choices. The units place has 3 choices left. 3 × 3 = 9.

**PN1-13. Answer: 24**
4! = 24.

**PN1-14. Answer: 36**
Units place: 1, 3 or 5, so 3 choices. Hundreds: 4 choices. Tens: 3 choices. 3 × 4 × 3 = 36.

**PN1-15. Answer: 625**
5 × 5 × 5 × 5 = 625.

**PN1-16. Answer: 30**
President: 6 choices. Secretary: 5 choices. 6 × 5 = 30.

**PN1-17. Answer: 24**
3 × 4 × 2 = 24.

**PN1-18. Answer: 67,600**
26 × 26 × 10 × 10 = 67,600.

**PN1-19. Answer: 100**
Hundreds place: 5 choices (not 0). Tens: 5 choices. Units: 4 choices. 5 × 5 × 4 = 100.

**PN1-20. Answer: 32**
2 × 2 × 2 × 2 × 2 = 32.

**PN1-21. Answer: 60**
First prize: 5 students. Second: 4. Third: 3. 5 × 4 × 3 = 60.

**PN1-22. Answer: 144**
Going: 3 × 4 = 12. Coming back: 4 × 3 = 12. 12 × 12 = 144.

**PN1-23. Answer: 30**
Case 1: units digit is 0. Hundreds: 4 choices. Tens: 3 choices. 4 × 3 = 12.
Case 2: units digit is 2 or 4 (2 choices). Hundreds: 3 choices (not 0, not the units digit). Tens: 3 choices. 2 × 3 × 3 = 18.
Total = 12 + 18 = 30.

**PN1-24. Answer: 125**
Each place can be 1, 3, 5, 7 or 9. 5 × 5 × 5 = 125.

**PN1-25. Answer: 12**
The thousands place must be 3 or 4: 2 choices. The other three places: 3 × 2 × 1. 2 × 6 = 12.

**PN1-26. Answer: 64**
Each letter can go into any of the 4 boxes. 4 × 4 × 4 = 64.

**PN1-27. Answer: 125**
Each prize can go to any of the 5 students. 5 × 5 × 5 = 125.

**PN1-28. Answer: 12**
Going: 4 roads. Coming back: 3 roads. 4 × 3 = 12.

**PN1-29. Answer: 36**
Case 1: units digit is 0. Hundreds: 5 choices. Tens: 4 choices. 5 × 4 = 20.
Case 2: units digit is 5. Hundreds: 4 choices (not 0, not 5). Tens: 4 choices. 4 × 4 = 16.
Total = 20 + 16 = 36.

**PN1-30. Answer: 648**
Hundreds: 9 choices (1 to 9). Tens: 9 choices (0 is allowed now). Units: 8 choices. 9 × 9 × 8 = 648.

**PN1-31. Answer: 4,096**
4⁶ = 4,096.

**PN1-32. Answer: 20**
Top flag: 5 choices. Bottom flag: 4 choices. 5 × 4 = 20.
