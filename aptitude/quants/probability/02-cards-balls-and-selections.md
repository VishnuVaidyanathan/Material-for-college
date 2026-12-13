# Probability 2: Cards, Balls and Selections

Question code: PB2

## Class and practice

Questions marked **Class** are solved in class. Questions marked **Practice** are for the student to do alone.
Solved examples 1, 3, 4, 6, 7 and 8 are done in class. The others are for self-study.

## 1. Theory

### The same formula, with combinations

The formula does not change:

Probability = favourable outcomes / total outcomes

In this chapter several things are taken at once: 2 cards from a pack, 3 balls from a bag, a committee from a group. Here the counting is done with combinations (nCr).

- Total outcomes = ways to choose from **everything**.
- Favourable outcomes = ways to choose **only the kind asked for**.

### The pack of cards

A pack has **52 cards**. Learn this fully, because the questions assume you know it.

| | Suit | Colour | Cards |
|---|---|---|---|
| 1 | Spades | Black | 13 |
| 2 | Clubs | Black | 13 |
| 3 | Hearts | Red | 13 |
| 4 | Diamonds | Red | 13 |

- There are 4 suits, with 13 cards in each suit.
- 26 cards are red and 26 are black.
- The 13 cards of a suit are: Ace, 2, 3, 4, 5, 6, 7, 8, 9, 10, Jack, Queen, King.
- Each of these 13 comes once in every suit. So there are 4 aces, 4 kings, 4 queens, 4 tens and so on.
- **Face cards** are the Jack, Queen and King. There are 3 in each suit, so 12 in all.
- **Number cards** are 2 to 10. There are 9 in each suit, so 36 in all.
- The ace is not a face card and not a number card.

Useful counts: red kings = 2, black aces = 2, red face cards = 6, king of hearts = 1.

### One card drawn

Total = 52. Count the cards of the kind asked.

Be careful with "or". A "king or a heart" is 4 kings + 13 hearts − 1, because the king of hearts has been counted twice. That is 16 cards.

### Two or more cards drawn

Total = 52C2 = 1,326 for two cards. Total = 52C3 = 22,100 for three cards.

Both aces: choose 2 from the 4 aces: 4C2 = 6. Probability = 6 / 1,326 = 1/221.

One king and one queen: 4 × 4 = 16 ways.

### Balls from a bag

A bag has 4 red and 6 blue balls. Two balls are drawn.

Total = 10C2 = 45. Both red = 4C2 = 6. Probability = 6/45 = 2/15.

Treat every ball as a different ball, even when the colours are the same.

For one ball of each colour, multiply: choose 1 red AND 1 blue = 4 × 6 = 24.

Drawing the balls "together" and drawing them "one by one without putting back" give the same answer.

### At least one

As before, P(at least one) = 1 − P(none).

"At least one black ball" = 1 − P(no black ball).

### Committees and other selections

A committee is the same as balls in a bag. The men and women are like two colours.

### Probability with arrangements

Sometimes the outcomes are arrangements. Then both counts are permutations.

5 people stand in a row. Total = 5! = 120. A and B together = 4! × 2! = 48. Probability = 48/120 = 2/5.

## 2. Formulas and rules

### Rule 1: Choosing r things from n

Total outcomes = nCr

### Rule 2: The pack of cards

52 cards. 4 suits of 13. 26 red and 26 black. 4 of each rank. 12 face cards. 36 number cards.

### Rule 3: Two cards

Total = 52C2 = 1,326

### Rule 4: All of one kind

Choosing r, all from a group of k: kCr / nCr

### Rule 5: Some of each kind

Choosing a from group A and b from group B: multiply the two combinations, then divide by the total.

### Rule 6: At least one

P(at least one) = 1 − P(none)

### Rule 7: Arrangements

P = favourable arrangements / total arrangements

## 3. Solved examples

**Example 1.** A card is drawn from a pack. Find the probability that it is (a) a king, (b) a face card, (c) a king or a heart.

(a) 4/52 = 1/13.
(b) 12/52 = 3/13.
(c) 4 kings + 13 hearts − 1 king of hearts = 16. 16/52 = 4/13.
Answer: (a) 1/13 (b) 3/13 (c) 4/13

**Example 2.** Two cards are drawn from a pack. Find the probability that both are aces.

Total = 52C2 = 1,326. Both aces = 4C2 = 6. 6/1,326 = 1/221.
Answer: 1/221

**Example 3.** Two cards are drawn from a pack. Find the probability that one is a king and the other is a queen.

Favourable = 4 × 4 = 16. 16/1,326 = 8/663.
Answer: 8/663

**Example 4.** A bag has 4 red and 6 blue balls. Two balls are drawn. Find the probability that both are red.

Total = 10C2 = 45. Both red = 4C2 = 6. 6/45 = 2/15.
Answer: 2/15

**Example 5.** A bag has 5 red, 4 green and 3 blue balls. Three balls are drawn. Find the probability that there is one ball of each colour.

Total = 12C3 = 220. Favourable = 5 × 4 × 3 = 60. 60/220 = 3/11.
Answer: 3/11

**Example 6.** A bag has 6 white and 4 black balls. Three balls are drawn. Find the probability that at least one is black.

Total = 10C3 = 120. No black (all white) = 6C3 = 20. P(no black) = 20/120 = 1/6. 1 − 1/6 = 5/6.
Answer: 5/6

**Example 7.** A committee of 3 is chosen from 5 men and 4 women. Find the probability that it has exactly 2 men.

Total = 9C3 = 84. 2 men and 1 woman = 5C2 × 4C1 = 10 × 4 = 40. 40/84 = 10/21.
Answer: 10/21

**Example 8.** 5 people stand in a row at random. Find the probability that A and B are next to each other.

Total = 5! = 120. Together = 4! × 2! = 48. 48/120 = 2/5.
Answer: 2/5

## 4. Practice questions

In all card questions, the cards are drawn from a full pack of 52 cards.

| No. | Level | Use | Question |
|---|---|---|---|
| PB2-01 | Easy | Practice | A card is drawn. Find the probability that it is an ace. |
| PB2-02 | Easy | Practice | A card is drawn. Find the probability that it is a spade. |
| PB2-03 | Easy | Practice | A card is drawn. Find the probability that it is black. |
| PB2-04 | Easy | Practice | A card is drawn. Find the probability that it is the queen of hearts. |
| PB2-05 | Easy | Practice | A bag has 3 red and 7 blue balls. One ball is drawn. Find the probability that it is blue. |
| PB2-06 | Easy | Practice | A card is drawn. Find the probability that it is a red king. |
| PB2-07 | Easy | Practice | A bag has 4 white, 5 black and 6 yellow balls. One ball is drawn. Find the probability that it is not black. |
| PB2-08 | Easy | Practice | A card is drawn. Find the probability that it is a number card (2 to 10). |
| PB2-09 | Medium | Class | A card is drawn. Find the probability that it is a red card or an ace. |
| PB2-10 | Medium | Practice | A card is drawn. Find the probability that it is neither a king nor a queen. |
| PB2-11 | Medium | Practice | Two cards are drawn. Find the probability that both are red. |
| PB2-12 | Medium | Class | Two cards are drawn. Find the probability that both are spades. |
| PB2-13 | Medium | Practice | Two cards are drawn. Find the probability that one is red and the other is black. |
| PB2-14 | Medium | Practice | Two cards are drawn. Find the probability that both are face cards. |
| PB2-15 | Medium | Practice | A bag has 5 red and 3 blue balls. Two balls are drawn. Find the probability that both are red. |
| PB2-16 | Medium | Class | A bag has 5 red and 3 blue balls. Two balls are drawn. Find the probability that they are of different colours. |
| PB2-17 | Medium | Class | A bag has 4 white and 5 black balls. Two balls are drawn. Find the probability that they are of the same colour. |
| PB2-18 | Medium | Practice | A bag has 6 red and 4 green balls. Three balls are drawn. Find the probability that all are red. |
| PB2-19 | Medium | Practice | A box has 12 bulbs, of which 3 are defective. Two bulbs are chosen. Find the probability that both are good. |
| PB2-20 | Medium | Practice | A box has 10 pens, of which 2 are defective. Two pens are chosen. Find the probability that neither is defective. |
| PB2-21 | Medium | Practice | Two people are chosen from 4 men and 3 women. Find the probability that both are women. |
| PB2-22 | Medium | Practice | Three students are chosen from 6 boys and 4 girls. Find the probability that all are boys. |
| PB2-23 | Medium | Practice | The letters of the word CHAIR are arranged at random. Find the probability that the arrangement begins with C. |
| PB2-24 | Medium | Practice | 4 people sit in a row at random. Find the probability that A and B sit next to each other. |
| PB2-25 | Hard | Practice | A bag has 4 red, 3 blue and 2 green balls. Three balls are drawn. Find the probability that there is one ball of each colour. |
| PB2-26 | Hard | Practice | A bag has 6 red and 4 blue balls. Three balls are drawn. Find the probability that 2 are red and 1 is blue. |
| PB2-27 | Hard | Class | A bag has 5 white and 3 black balls. Three balls are drawn. Find the probability that at least one is black. |
| PB2-28 | Hard | Practice | A bag has 7 red and 5 blue balls. Two balls are drawn. Find the probability that at least one is red. |
| PB2-29 | Hard | Class | Two cards are drawn. Find the probability that at least one is an ace. |
| PB2-30 | Hard | Practice | Three cards are drawn. Find the probability that all are hearts. |
| PB2-31 | Hard | Class | A committee of 4 is chosen from 6 men and 4 women. Find the probability that it has exactly 2 women. |
| PB2-32 | Hard | Practice | A committee of 3 is chosen from 6 men and 4 women. Find the probability that it has at least 2 women. |
| PB2-33 | Hard | Class | The letters of the word ORANGE are arranged at random. Find the probability that all the vowels are together. |
| PB2-34 | Hard | Practice | 7 people sit round a table at random. Find the probability that A and B sit next to each other. |
| PB2-35 | Hard | Practice | A box has 15 bulbs, of which 4 are defective. Three bulbs are chosen. Find the probability that exactly one is defective. |
| PB2-36 | Hard | Practice | Two cards are drawn. Find the probability that both are of the same suit. |

## 5. Answers

**PB2-01. Answer: 1/13**
4/52 = 1/13.

**PB2-02. Answer: 1/4**
13/52 = 1/4.

**PB2-03. Answer: 1/2**
26/52 = 1/2.

**PB2-04. Answer: 1/52**
There is only one queen of hearts.

**PB2-05. Answer: 7/10**
7 blue out of 10 balls.

**PB2-06. Answer: 1/26**
Red kings: king of hearts and king of diamonds. 2/52 = 1/26.

**PB2-07. Answer: 2/3**
Total = 15. Not black = 4 + 6 = 10. 10/15 = 2/3.

**PB2-08. Answer: 9/13**
9 number cards in each suit: 36. 36/52 = 9/13.

**PB2-09. Answer: 7/13**
26 red cards + 4 aces − 2 red aces = 28. 28/52 = 7/13.

**PB2-10. Answer: 11/13**
Kings and queens: 8. Others: 44. 44/52 = 11/13.

**PB2-11. Answer: 25/102**
26C2 = 325. 325/1,326 = 25/102.

**PB2-12. Answer: 1/17**
13C2 = 78. 78/1,326 = 1/17.

**PB2-13. Answer: 26/51**
26 × 26 = 676. 676/1,326 = 26/51.

**PB2-14. Answer: 11/221**
12C2 = 66. 66/1,326 = 11/221.

**PB2-15. Answer: 5/14**
Total = 8C2 = 28. Both red = 5C2 = 10. 10/28 = 5/14.

**PB2-16. Answer: 15/28**
One red and one blue = 5 × 3 = 15. 15/28.

**PB2-17. Answer: 4/9**
Total = 9C2 = 36. Both white = 4C2 = 6. Both black = 5C2 = 10. (6 + 10)/36 = 16/36 = 4/9.

**PB2-18. Answer: 1/6**
Total = 10C3 = 120. All red = 6C3 = 20. 20/120 = 1/6.

**PB2-19. Answer: 6/11**
Good bulbs = 9. Total = 12C2 = 66. Both good = 9C2 = 36. 36/66 = 6/11.

**PB2-20. Answer: 28/45**
Good pens = 8. Total = 10C2 = 45. Both good = 8C2 = 28. 28/45.

**PB2-21. Answer: 1/7**
Total = 7C2 = 21. Both women = 3C2 = 3. 3/21 = 1/7.

**PB2-22. Answer: 1/6**
Total = 10C3 = 120. All boys = 6C3 = 20. 20/120 = 1/6.

**PB2-23. Answer: 1/5**
Total = 5! = 120. Beginning with C = 4! = 24. 24/120 = 1/5.

**PB2-24. Answer: 1/2**
Total = 4! = 24. Together = 3! × 2! = 12. 12/24 = 1/2.

**PB2-25. Answer: 2/7**
Total = 9C3 = 84. Favourable = 4 × 3 × 2 = 24. 24/84 = 2/7.

**PB2-26. Answer: 1/2**
Total = 10C3 = 120. Favourable = 6C2 × 4C1 = 15 × 4 = 60. 60/120 = 1/2.

**PB2-27. Answer: 23/28**
Total = 8C3 = 56. No black = 5C3 = 10. 1 − 10/56 = 46/56 = 23/28.

**PB2-28. Answer: 28/33**
Total = 12C2 = 66. No red (both blue) = 5C2 = 10. 1 − 10/66 = 56/66 = 28/33.

**PB2-29. Answer: 33/221**
No ace: choose 2 from the other 48 cards: 48C2 = 1,128. 1 − 1,128/1,326 = 198/1,326 = 33/221.

**PB2-30. Answer: 11/850**
Total = 52C3 = 22,100. All hearts = 13C3 = 286. 286/22,100 = 11/850.

**PB2-31. Answer: 3/7**
Total = 10C4 = 210. 2 women and 2 men = 4C2 × 6C2 = 6 × 15 = 90. 90/210 = 3/7.

**PB2-32. Answer: 1/3**
Total = 10C3 = 120. 2 women and 1 man = 4C2 × 6 = 36. 3 women = 4C3 = 4. (36 + 4)/120 = 40/120 = 1/3.

**PB2-33. Answer: 1/5**
Total = 6! = 720. Vowels together = 4! × 3! = 144. 144/720 = 1/5.

**PB2-34. Answer: 1/3**
Total = (7 − 1)! = 720. Together: the block and 5 others make 6 units round a table: 5! × 2 = 240. 240/720 = 1/3.

**PB2-35. Answer: 44/91**
Good bulbs = 11. Total = 15C3 = 455. 1 defective and 2 good = 4 × 11C2 = 4 × 55 = 220. 220/455 = 44/91.

**PB2-36. Answer: 4/17**
For one suit: 13C2 = 78. For 4 suits: 4 × 78 = 312. 312/1,326 = 4/17.
