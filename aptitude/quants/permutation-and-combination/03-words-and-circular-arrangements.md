# Permutation and Combination 3: Words and Circular Arrangements

Question code: PN3

## Class and practice

Questions marked **Class** are solved in class. Questions marked **Practice** are for the student to do alone.
Solved examples 2, 3, 4, 6, 7 and 9 are done in class. The others are for self-study.

## 1. Theory

### Arranging the letters of a word

A "word" here means any arrangement of the letters. It need not have a meaning.

If all the letters are different, a word of n letters can be arranged in n! ways.
TIGER has 5 different letters. It can be arranged in 5! = 120 ways.

### When some letters repeat

Take the word APPLE. It has 5 letters, but P comes twice.
If the two P's were different, there would be 5! = 120 arrangements. But swapping the two P's gives the same word. So every word has been counted 2! times.

Number of arrangements = 5! / 2! = 60.

In general, divide n! by the factorial of the count of each repeated letter.
COFFEE has 6 letters, with F twice and E twice: 6! / (2! × 2!) = 180.

### Conditions on vowels

The vowels are A, E, I, O, U. The other letters are consonants.

- **All vowels together:** tie the vowels into one block, as in the last chapter.
- **Vowels not all together:** total − together.
- **No two vowels together:** use the gap method. Arrange the consonants first and put the vowels in the gaps.
- **Vowels in fixed places (odd or even places):** arrange the vowels in those places and the consonants in the rest.

Note the difference. "The vowels are not all together" allows two vowels to sit side by side. "No two vowels are together" does not. The second condition is stricter, so its answer is smaller.

### Rank of a word in the dictionary

All the arrangements of a word are written in dictionary (alphabetical) order. The **rank** of a word is its position in that list.

To find the rank, count the words that come before it. Go letter by letter:

1. Write the letters in alphabetical order.
2. Count the words that start with a letter smaller than the first letter of the word.
3. Fix the first letter. Repeat for the second letter, and so on.
4. Rank = words before it + 1.

### Circular arrangements

When people sit round a table, there is no first seat and no last seat. Turning the whole circle does not give a new arrangement.

![Round table: turning the circle gives no new arrangement](circular-arrangement.svg)

4 people in a row can be arranged in 4! = 24 ways. Round a table, each arrangement can be turned 4 ways, and all 4 are the same. So there are 24 ÷ 4 = 6 arrangements.

n people round a table: n! ÷ n = **(n − 1)!**

An easy way to think: seat one person first. This person only marks a starting point. Then arrange the other (n − 1) people in (n − 1)! ways.

### Necklaces and key rings

A necklace or a key ring can be **turned over**. So the clockwise order and the anticlockwise order are the same arrangement. The count is halved.

n different beads on a necklace: **(n − 1)! / 2**

## 2. Formulas and rules

### Rule 1: Letters all different

n letters: n! arrangements

### Rule 2: Repeated letters

n letters, with one letter p times, another q times, another r times:

n! / (p! × q! × r!)

### Rule 3: All vowels together

Count the vowel block as one letter. Arrange the units, then arrange the vowels inside the block. Divide for repeated letters where needed.

### Rule 4: No two vowels together

Arrange the consonants. If there are m consonants, there are (m + 1) gaps. Place the vowels in different gaps.

### Rule 5: Rank of a word

Rank = (number of words before it) + 1

### Rule 6: Round a table

n people: (n − 1)!

### Rule 7: Necklace or key ring

n different beads or keys: (n − 1)! / 2

### Rule 8: Round a table, with conditions

- k particular people together: (n − k)! × k!
- Two particular people not together: (n − 1)! − (n − 2)! × 2!
- n men and n women alternately: (n − 1)! × n!

## 3. Solved examples

**Example 1.** In how many ways can the letters of the word TIGER be arranged?

5 different letters. 5! = 120.
Answer: 120

**Example 2.** In how many ways can the letters of the word COFFEE be arranged?

6 letters. F comes twice and E comes twice. 6! / (2! × 2!) = 720 / 4 = 180.
Answer: 180

**Example 3.** In how many ways can the letters of the word ORANGE be arranged so that all the vowels are together?

Vowels: O, A, E. Consonants: R, N, G.
The vowel block and 3 consonants make 4 units: 4! = 24. Inside the block: 3! = 6. 24 × 6 = 144.
Answer: 144

**Example 4.** In how many ways can the letters of the word ORANGE be arranged so that (a) the vowels are not all together, (b) no two vowels are together?

(a) Total = 6! = 720. Together = 144. 720 − 144 = 576.
(b) Arrange R, N, G: 3! = 6. They make 4 gaps. Place 3 vowels: 4P3 = 24. 6 × 24 = 144.
Answer: (a) 576 (b) 144

**Example 5.** How many arrangements of the letters of the word MONDAY begin with M and end with Y?

Fix M and Y. The other 4 letters arrange in 4! = 24 ways.
Answer: 24

**Example 6.** The letters of the word RANK are arranged in all possible ways and written in dictionary order. Find the rank of the word RANK.

Letters in order: A, K, N, R.
Words starting with A, K or N: 3 × 3! = 18.
Words starting with R: RAKN comes next (19th). Then RANK (20th).
Answer: 20

**Example 7.** In how many ways can 6 people sit round a table?

(6 − 1)! = 5! = 120.
Answer: 120

**Example 8.** In how many ways can 7 different beads be made into a necklace?

(7 − 1)! / 2 = 720 / 2 = 360.
Answer: 360

**Example 9.** In how many ways can 6 people sit round a table if A and B must sit together?

Block AB and 4 others make 5 units round a table: (5 − 1)! = 24. Inside the block: 2. 24 × 2 = 48.
Answer: 48

**Example 10.** In how many ways can 3 men and 3 women sit round a table alternately?

Seat the men round the table: (3 − 1)! = 2. The 3 women take the 3 places between them: 3! = 6. 2 × 6 = 12.
Answer: 12

## 4. Practice questions

| No. | Level | Use | Question |
|---|---|---|---|
| PN3-01 | Easy | Practice | In how many ways can the letters of the word CHAIR be arranged? |
| PN3-02 | Easy | Practice | In how many ways can the letters of the word PLANET be arranged? |
| PN3-03 | Easy | Practice | In how many ways can the letters of the word APPLE be arranged? |
| PN3-04 | Easy | Class | In how many ways can the letters of the word LETTER be arranged? |
| PN3-05 | Easy | Practice | In how many ways can 5 people sit round a table? |
| PN3-06 | Easy | Practice | In how many ways can 4 people sit round a table? |
| PN3-07 | Easy | Practice | In how many ways can 5 different beads be made into a necklace? |
| PN3-08 | Medium | Practice | In how many ways can the letters of the word MADURAI be arranged? |
| PN3-09 | Medium | Practice | In how many ways can the letters of the word COMMITTEE be arranged? |
| PN3-10 | Medium | Practice | How many arrangements of the letters of the word SUNDAY begin with S? |
| PN3-11 | Medium | Practice | How many arrangements of the letters of the word SUNDAY begin with S and end with Y? |
| PN3-12 | Medium | Class | In how many ways can the letters of the word FRIDAY be arranged so that the vowels are together? |
| PN3-13 | Medium | Practice | In how many ways can the letters of the word FRIDAY be arranged so that the vowels are not together? |
| PN3-14 | Medium | Practice | How many arrangements of the letters of the word SALEM begin with a vowel? |
| PN3-15 | Medium | Practice | In how many ways can the letters of the word PICTURE be arranged so that all the vowels are together? |
| PN3-16 | Medium | Class | In how many ways can the letters of the word PICTURE be arranged so that the vowels are in the even places? |
| PN3-17 | Medium | Practice | How many 6-digit numbers can be formed using all the digits 1, 1, 2, 2, 2 and 3? |
| PN3-18 | Medium | Practice | In how many ways can 7 people sit round a table? |
| PN3-19 | Medium | Practice | In how many ways can 6 keys be put on a key ring? |
| PN3-20 | Medium | Class | In how many ways can 6 people sit round a table if A and B must not sit together? |
| PN3-21 | Medium | Practice | In how many ways can 4 men and 4 women sit round a table alternately? |
| PN3-22 | Medium | Class | The letters of the word ROSE are arranged in all possible ways and written in dictionary order. Find the rank of the word ROSE. |
| PN3-23 | Hard | Practice | In how many ways can the letters of the word COIMBATORE be arranged? |
| PN3-24 | Hard | Practice | In how many ways can the letters of the word PEPPER be arranged so that the three P's are together? |
| PN3-25 | Hard | Class | In how many ways can the letters of the word LEADER be arranged so that all the vowels are together? |
| PN3-26 | Hard | Class | In how many ways can the letters of the word PICTURE be arranged so that no two vowels are together? |
| PN3-27 | Hard | Practice | In how many ways can 6 men and 4 women sit round a table so that no two women sit together? |
| PN3-28 | Hard | Practice | In how many ways can 8 people sit round a table if 3 particular people must sit together? |
| PN3-29 | Hard | Practice | How many arrangements of the letters of the word DELHI do not begin with D? |
| PN3-30 | Hard | Practice | In how many ways can the letters of the word SUCCESS be arranged? |
| PN3-31 | Hard | Practice | In how many ways can the letters of the word SUCCESS be arranged so that the two C's are together? |
| PN3-32 | Hard | Practice | In how many ways can 7 people sit round a table if A must sit between B and C? |
| PN3-33 | Hard | Class | The letters of the word TIGER are arranged in all possible ways and written in dictionary order. Find the rank of the word TIGER. |
| PN3-34 | Hard | Practice | The letters of the word MANGO are arranged in all possible ways and written in dictionary order. Find the rank of the word MANGO. |

## 5. Answers

**PN3-01. Answer: 120**
5 different letters. 5! = 120.

**PN3-02. Answer: 720**
6 different letters. 6! = 720.

**PN3-03. Answer: 60**
5 letters, P twice. 5! / 2! = 60.

**PN3-04. Answer: 180**
6 letters, E twice and T twice. 6! / (2! × 2!) = 180.

**PN3-05. Answer: 24**
(5 − 1)! = 24.

**PN3-06. Answer: 6**
(4 − 1)! = 6.

**PN3-07. Answer: 12**
(5 − 1)! / 2 = 24 / 2 = 12.

**PN3-08. Answer: 2,520**
7 letters, A twice. 7! / 2! = 5,040 / 2 = 2,520.

**PN3-09. Answer: 45,360**
9 letters, M twice, T twice and E twice. 9! / (2! × 2! × 2!) = 3,62,880 / 8 = 45,360.

**PN3-10. Answer: 120**
Fix S. The other 5 letters arrange in 5! = 120 ways.

**PN3-11. Answer: 24**
Fix S and Y. The other 4 letters arrange in 4! = 24 ways.

**PN3-12. Answer: 240**
Vowels: I, A. The block and 4 consonants make 5 units: 5! = 120. Inside the block: 2. 120 × 2 = 240.

**PN3-13. Answer: 480**
Total = 6! = 720. Together = 240. 720 − 240 = 480.

**PN3-14. Answer: 48**
The first letter is A or E: 2 ways. The other 4 letters: 4! = 24. 2 × 24 = 48.

**PN3-15. Answer: 720**
Vowels: I, U, E. The block and 4 consonants make 5 units: 5! = 120. Inside the block: 3! = 6. 120 × 6 = 720.

**PN3-16. Answer: 144**
7 places have 3 even places (2nd, 4th, 6th). The 3 vowels fill them in 3! = 6 ways. The 4 consonants fill the other places in 4! = 24 ways. 6 × 24 = 144.

**PN3-17. Answer: 60**
6 digits, 1 twice and 2 three times. 6! / (2! × 3!) = 720 / 12 = 60.

**PN3-18. Answer: 720**
(7 − 1)! = 720.

**PN3-19. Answer: 60**
A key ring can be turned over. (6 − 1)! / 2 = 120 / 2 = 60.

**PN3-20. Answer: 72**
Total = 5! = 120. Together = 4! × 2 = 48. 120 − 48 = 72.

**PN3-21. Answer: 144**
Seat the men: (4 − 1)! = 6. The women take the 4 places between them: 4! = 24. 6 × 24 = 144.

**PN3-22. Answer: 16**
Letters in order: E, O, R, S.
Words starting with E or O: 2 × 3! = 12.
Words starting with RE: 2! = 2. That makes 14.
Words starting with RO: ROES is 15th and ROSE is 16th.

**PN3-23. Answer: 18,14,400**
10 letters, O twice. 10! / 2! = 36,28,800 / 2 = 18,14,400.

**PN3-24. Answer: 12**
Units: (PPP), E, E, R. 4 units with E twice: 4! / 2! = 12. The P's are identical, so there is nothing to arrange inside the block.

**PN3-25. Answer: 72**
Vowels: E, A, E. Consonants: L, D, R. The block and 3 consonants make 4 units: 4! = 24. Inside the block, E comes twice: 3! / 2! = 3. 24 × 3 = 72.

**PN3-26. Answer: 1,440**
Arrange the 4 consonants: 4! = 24. They make 5 gaps. Place the 3 vowels: 5P3 = 60. 24 × 60 = 1,440.

**PN3-27. Answer: 43,200**
Seat the 6 men: (6 − 1)! = 120. There are 6 gaps between them. Place the 4 women: 6P4 = 360. 120 × 360 = 43,200.

**PN3-28. Answer: 720**
The block and 5 others make 6 units round a table: (6 − 1)! = 120. Inside the block: 3! = 6. 120 × 6 = 720.

**PN3-29. Answer: 96**
Total = 5! = 120. Words beginning with D = 4! = 24. 120 − 24 = 96.

**PN3-30. Answer: 420**
7 letters, S three times and C twice. 7! / (3! × 2!) = 5,040 / 12 = 420.

**PN3-31. Answer: 120**
Units: (CC), S, S, S, U, E. 6 units with S three times: 6! / 3! = 120.

**PN3-32. Answer: 48**
The block is BAC or CAB: 2 ways. The block and 4 others make 5 units round a table: (5 − 1)! = 24. 2 × 24 = 48.

**PN3-33. Answer: 111**
Letters in order: E, G, I, R, T.
Words starting with E, G, I or R: 4 × 4! = 96.
Words starting with TE or TG: 2 × 3! = 12. That makes 108.
Words starting with TIE: 2! = 2. That makes 110.
Words starting with TIG: the first is TIGER, which is 111th.

**PN3-34. Answer: 51**
Letters in order: A, G, M, N, O.
Words starting with A or G: 2 × 4! = 48.
Words starting with MAG: 2! = 2. That makes 50.
Words starting with MAN: the first is MANGO, which is 51st.
