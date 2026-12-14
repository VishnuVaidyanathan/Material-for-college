# Reasoning 14: Calendars

Question code: CA1

## Class and practice

Questions marked **Class** are solved in class. Questions marked **Practice** are for the student to do alone.
Solved examples 1, 3, 4, 5, 6 and 7 are done in class. The others are for self-study.

## 1. Theory

### The idea behind every calendar question

The days of the week repeat every 7 days. So only the days **left over after full weeks** matter. These left-over days are called **odd days**.

Odd days = remainder when the number of days is divided by 7

45 days = 6 weeks + 3 days. So 45 days have 3 odd days. If today is Monday, the day after 45 days is 3 days after Monday: Thursday.

To go back in time, count the odd days backwards.

### Ordinary years and leap years

- An **ordinary year** has 365 days = 52 weeks + 1 day. It has **1 odd day**.
- A **leap year** has 366 days = 52 weeks + 2 days. It has **2 odd days**. The extra day is 29 February.

**Which years are leap years?**

1. A year that is divisible by 4 is a leap year: 2020, 2024, 2028.
2. But a **century year** (ending in 00) is a leap year only if it is divisible by **400**: 1600 and 2000 are leap years. 1700, 1800, 1900 and 2100 are not.

### Odd days in the months

| Month | Days | Odd days |
|---|---|---|
| January | 31 | 3 |
| February | 28 or 29 | 0 or 1 |
| March | 31 | 3 |
| April | 30 | 2 |
| May | 31 | 3 |
| June | 30 | 2 |
| July | 31 | 3 |
| August | 31 | 3 |
| September | 30 | 2 |
| October | 31 | 3 |
| November | 30 | 2 |
| December | 31 | 3 |

A 31-day month has 3 odd days. A 30-day month has 2.

### Odd days in long periods

In 100 years there are 24 leap years and 76 ordinary years: 24 × 2 + 76 × 1 = 124 odd days = 17 weeks + 5 days.

| Period | Odd days |
|---|---|
| 100 years | 5 |
| 200 years | 3 |
| 300 years | 1 |
| 400 years | 0 |

400 years have 0 odd days, because the 400th year is a leap year and adds one more day. So the calendar repeats every 400 years. The periods 800, 1200, 1600 and 2000 years also have 0 odd days.

### The same date in the next year

From a date to the same date in the next year, the day moves forward by:

- **1 day**, if there is no 29 February in between
- **2 days**, if there is a 29 February in between

What matters is whether a 29 February lies **between the two dates**, not whether either year is a leap year.

From 15 February 2023 to 15 February 2024: no 29 February lies in between. The day moves 1.
From 1 March 2023 to 1 March 2024: 29 February 2024 lies in between. The day moves 2.

In an ordinary year, 1 January and 31 December fall on the same day. In a leap year, 31 December is one day later.

### Finding the day for any date

Count the odd days from the beginning (1 January of the year 1) up to the date. Then read the day:

| Odd days | 0 | 1 | 2 | 3 | 4 | 5 | 6 |
|---|---|---|---|---|---|---|---|
| Day | Sunday | Monday | Tuesday | Wednesday | Thursday | Friday | Saturday |

Steps, for 15 August 1947:

1. **Full years before the date:** 1946 = 1600 + 300 + 46.
2. 1600 years: 0 odd days.
3. 300 years: 1 odd day.
4. 46 years: 11 leap years and 35 ordinary years. 11 × 2 + 35 = 57. 57 ÷ 7 leaves 1.
5. **In 1947, January to July:** 3 + 0 + 3 + 2 + 3 + 2 + 3 = 16. 16 ÷ 7 leaves 2.
6. **In August:** 15 days. 15 ÷ 7 leaves 1.
7. Total = 0 + 1 + 1 + 2 + 1 = 5. That is Friday.

To count the leap years in the first 46 years of a century, divide by 4 and drop the remainder: 46 ÷ 4 = 11.

### When does a calendar repeat?

A year has the same calendar as an earlier year if it starts on the same day and both are leap years or both are ordinary years.

Add the odd days of each year, one year at a time, until the total is a multiple of 7. Check that the new year is of the same kind.

- A **leap year** repeats after **28 years**.
- An **ordinary year** repeats after 6 or 11 years, depending on where the leap years fall.

### Days inside one month

Dates that are 7 apart fall on the same day: the 1st, 8th, 15th, 22nd and 29th.

A month of 31 days has 4 weeks and 3 extra days. So the first three days of the week in that month come 5 times. A month of 30 days has 2 extra days.

## 2. Formulas and rules

### Rule 1: Odd days

Odd days = remainder after dividing the number of days by 7.

### Rule 2: Years

Ordinary year: 1 odd day. Leap year: 2 odd days.

### Rule 3: Leap year

Divisible by 4. A century year must be divisible by 400.

### Rule 4: Centuries

100 years: 5. 200 years: 3. 300 years: 1. 400 years: 0.

### Rule 5: Months

31 days: 3 odd days. 30 days: 2. February: 0, or 1 in a leap year.

### Rule 6: Same date next year

Moves 1 day. Moves 2 days if a 29 February lies in between.

### Rule 7: Day codes

0 Sunday, 1 Monday, 2 Tuesday, 3 Wednesday, 4 Thursday, 5 Friday, 6 Saturday.

### Rule 8: Repeating calendar

A leap year repeats after 28 years. An ordinary year repeats after 6 or 11 years.

## 3. Solved examples

**Example 1.** Today is Monday. What day will it be after 45 days?

45 ÷ 7 leaves 3. Three days after Monday is Thursday.
Answer: Thursday

**Example 2.** Today is Wednesday. What day was it 100 days ago?

100 ÷ 7 leaves 2. Two days before Wednesday is Monday.
Answer: Monday

**Example 3.** Which of these are leap years: 1900, 2000, 2024?

1900 is a century year and is not divisible by 400. Not a leap year.
2000 is divisible by 400. Leap year.
2024 is divisible by 4. Leap year.
Answer: 2000 and 2024

**Example 4.** What day of the week was 15 August 1947?

From the steps in the theory: 0 + 1 + 1 + 2 + 1 = 5 odd days.
Answer: Friday

**Example 5.** 1 January 2023 was a Sunday. What day was 1 January 2024? What day was 1 January 2025?

2023 is an ordinary year: 1 odd day. 1 January 2024 was a Monday.
2024 is a leap year: 2 odd days. 1 January 2025 was a Wednesday.
Answer: Monday and Wednesday

**Example 6.** 10 March 2024 was a Sunday. What day was 10 March 2025?

No 29 February lies between these two dates (February 2025 has only 28 days). The day moves 1.
Answer: Monday

**Example 7.** Which is the next year after 2023 with the same calendar as 2023?

Add the odd days of each year from 2023 onwards:
2023 (1), 2024 (2), 2025 (1), 2026 (1), 2027 (1), 2028 (2), 2029 (1), 2030 (1), 2031 (1), 2032 (2), 2033 (1).
Running total: 1, 3, 4, 5, 6, 8, 9, 10, 11, 13, 14. It reaches a multiple of 7 after 2033.
So 2034 starts on the same day as 2023, and both are ordinary years.
Answer: 2034

## 4. Practice questions

| No. | Level | Use | Question |
|---|---|---|---|
| CA1-01 | Easy | Practice | How many days are there in a leap year? |
| CA1-02 | Easy | Practice | How many odd days are there in an ordinary year? |
| CA1-03 | Easy | Practice | How many odd days are there in a leap year? |
| CA1-04 | Easy | Practice | How many odd days are there in 30 days? |
| CA1-05 | Easy | Practice | Is 2100 a leap year? |
| CA1-06 | Easy | Practice | Today is Friday. What day will it be after 10 days? |
| CA1-07 | Easy | Practice | How many days are there in February 2028? |
| CA1-08 | Easy | Practice | How many odd days are there in the month of March? |
| CA1-09 | Easy | Practice | Today is Sunday. What day will it be after 21 days? |
| CA1-10 | Medium | Practice | Today is Tuesday. What day will it be after 61 days? |
| CA1-11 | Medium | Practice | Today is Saturday. What day was it 30 days ago? |
| CA1-12 | Medium | Practice | How many odd days are there in 100 years? |
| CA1-13 | Medium | Practice | How many odd days are there in 400 years? |
| CA1-14 | Medium | Practice | How many odd days are there in 250 days? |
| CA1-15 | Medium | Class | 1 January 2021 was a Friday. What day was 1 January 2022? |
| CA1-16 | Medium | Practice | 1 January 2024 was a Monday. What day was 1 January 2025? |
| CA1-17 | Medium | Practice | 5 May 2022 was a Thursday. What day was 5 May 2023? |
| CA1-18 | Medium | Practice | 15 February 2023 was a Wednesday. What day was 15 February 2024? |
| CA1-19 | Medium | Class | 1 March 2023 was a Wednesday. What day was 1 March 2024? |
| CA1-20 | Medium | Practice | In an ordinary year, 1 January is a Monday. What day is 31 December of that year? |
| CA1-21 | Medium | Practice | In a leap year, 1 January is a Monday. What day is 31 December of that year? |
| CA1-22 | Medium | Class | The 8th of a month is a Thursday. What day is the 27th of that month? |
| CA1-23 | Medium | Class | The first day of a month is a Wednesday. What is the date of the fourth Saturday of that month? |
| CA1-24 | Medium | Practice | How many leap years are there from 1901 to 2000? |
| CA1-25 | Medium | Practice | The day after tomorrow is Friday. What day was yesterday? |
| CA1-26 | Medium | Practice | 1 April 2023 was a Saturday. What day was 1 May 2023? |
| CA1-27 | Medium | Practice | 26 January 2023 was a Thursday. What day was 15 August 2023? |
| CA1-28 | Hard | Class | What day of the week was 26 January 1950? |
| CA1-29 | Hard | Class | What day of the week was 1 January 2000? |
| CA1-30 | Hard | Practice | What day of the week will 15 August 2047 be? |
| CA1-31 | Hard | Practice | What day of the week was 2 October 1869? |
| CA1-32 | Hard | Class | Which is the next year after 2024 with the same calendar as 2024? |
| CA1-33 | Hard | Practice | Which is the next year after 2021 with the same calendar as 2021? |
| CA1-34 | Hard | Practice | 29 February 2024 was a Thursday. In which year will 29 February next fall on a Thursday? |
| CA1-35 | Hard | Class | A month of 31 days begins on a Friday. Which days of the week come 5 times in that month? |
| CA1-36 | Hard | Practice | How many months of an ordinary year have a 29th day? |
| CA1-37 | Hard | Class | Which of these can be the last day of a century: Tuesday, Wednesday, Thursday or Saturday? |
| CA1-38 | Hard | Practice | How many odd days are there from 1 January 2023 to 31 March 2023, counting both days? |
| CA1-39 | Hard | Practice | Ravi was born on 29 February 2004. How many times has his birthday come on its exact date up to the end of 2024? |
| CA1-40 | Hard | Practice | Today is Monday. What day will it be after 365 days, and after 366 days? |

## 5. Answers

**CA1-01. Answer: 366**

**CA1-02. Answer: 1**
365 = 52 weeks + 1 day.

**CA1-03. Answer: 2**
366 = 52 weeks + 2 days.

**CA1-04. Answer: 2**
30 = 4 weeks + 2 days.

**CA1-05. Answer: No**
It is a century year and is not divisible by 400.

**CA1-06. Answer: Monday**
10 ÷ 7 leaves 3. Three days after Friday.

**CA1-07. Answer: 29**
2028 is divisible by 4, so it is a leap year.

**CA1-08. Answer: 3**
31 = 4 weeks + 3 days.

**CA1-09. Answer: Sunday**
21 is exactly 3 weeks.

**CA1-10. Answer: Sunday**
61 ÷ 7 leaves 5. Five days after Tuesday.

**CA1-11. Answer: Thursday**
30 ÷ 7 leaves 2. Two days before Saturday.

**CA1-12. Answer: 5**
24 leap years and 76 ordinary years: 48 + 76 = 124. 124 ÷ 7 leaves 5.

**CA1-13. Answer: 0**

**CA1-14. Answer: 5**
250 = 35 weeks + 5 days.

**CA1-15. Answer: Saturday**
2021 is an ordinary year. The day moves 1.

**CA1-16. Answer: Wednesday**
2024 is a leap year, and 29 February 2024 lies in between. The day moves 2.

**CA1-17. Answer: Friday**
No 29 February lies in between. The day moves 1.

**CA1-18. Answer: Thursday**
29 February 2024 comes after 15 February 2024, so it is not in between. The day moves 1.

**CA1-19. Answer: Friday**
29 February 2024 lies in between. The day moves 2.

**CA1-20. Answer: Monday**
From 1 January to 31 December is 364 days, which is exactly 52 weeks.

**CA1-21. Answer: Tuesday**
From 1 January to 31 December is 365 days: 52 weeks + 1 day.

**CA1-22. Answer: Tuesday**
27 − 8 = 19 days. 19 ÷ 7 leaves 5. Five days after Thursday.

**CA1-23. Answer: The 25th**
The 1st is a Wednesday, so the 4th is the first Saturday. The Saturdays are the 4th, 11th, 18th and 25th.

**CA1-24. Answer: 25**
1904, 1908, ..., 1996 are 24 years. The year 2000 is also a leap year, because it is divisible by 400.

**CA1-25. Answer: Tuesday**
Today is Wednesday.

**CA1-26. Answer: Monday**
April has 30 days: 2 odd days. Two days after Saturday.

**CA1-27. Answer: Tuesday**
Days from 26 January to 15 August: 5 (rest of January) + 28 + 31 + 30 + 31 + 30 + 31 + 15 = 201. 201 ÷ 7 leaves 5. Five days after Thursday.

**CA1-28. Answer: Thursday**
Full years: 1949 = 1600 + 300 + 49.
1600 years: 0. 300 years: 1.
49 years: 12 leap and 37 ordinary. 24 + 37 = 61. 61 ÷ 7 leaves 5.
January 1950: 26 days. 26 ÷ 7 leaves 5.
Total = 0 + 1 + 5 + 5 = 11. 11 ÷ 7 leaves 4. Thursday.

**CA1-29. Answer: Saturday**
Full years: 1999 = 1600 + 300 + 99.
1600 years: 0. 300 years: 1.
99 years: 24 leap and 75 ordinary. 48 + 75 = 123. 123 ÷ 7 leaves 4.
1 day in January 2000: 1.
Total = 0 + 1 + 4 + 1 = 6. Saturday.

**CA1-30. Answer: Thursday**
Full years: 2046 = 2000 + 46.
2000 years: 0.
46 years: 11 leap and 35 ordinary. 22 + 35 = 57. 57 ÷ 7 leaves 1.
January to July 2047: 3 + 0 + 3 + 2 + 3 + 2 + 3 = 16. 16 ÷ 7 leaves 2.
15 days in August: 1.
Total = 0 + 1 + 2 + 1 = 4. Thursday.

**CA1-31. Answer: Saturday**
Full years: 1868 = 1600 + 200 + 68.
1600 years: 0. 200 years: 3.
68 years: 17 leap and 51 ordinary. 34 + 51 = 85. 85 ÷ 7 leaves 1.
January to September 1869: 3 + 0 + 3 + 2 + 3 + 2 + 3 + 3 + 2 = 21. 21 ÷ 7 leaves 0.
2 days in October: 2.
Total = 0 + 3 + 1 + 0 + 2 = 6. Saturday.

**CA1-32. Answer: 2052**
2024 is a leap year. A leap year repeats after 28 years.

**CA1-33. Answer: 2027**
Odd days: 2021 (1), 2022 (1), 2023 (1), 2024 (2), 2025 (1), 2026 (1). Total 7. So 2027 starts on the same day as 2021, and both are ordinary years.

**CA1-34. Answer: 2052**
From one 29 February to the next is 4 years with 5 odd days. The total becomes a multiple of 7 after 7 such steps: 28 years.

**CA1-35. Answer: Friday, Saturday and Sunday**
31 days = 4 weeks + 3 days. The first three days of the month come a fifth time.

**CA1-36. Answer: 11**
Every month except February.

**CA1-37. Answer: Wednesday**
100 years have 5 odd days (Friday), 200 years have 3 (Wednesday), 300 years have 1 (Monday) and 400 years have 0 (Sunday). So a century can end only on a Friday, Wednesday, Monday or Sunday.

**CA1-38. Answer: 6**
31 + 28 + 31 = 90 days. 90 ÷ 7 leaves 6.

**CA1-39. Answer: 5**
29 February came in 2008, 2012, 2016, 2020 and 2024.

**CA1-40. Answer: Tuesday and Wednesday**
365 days have 1 odd day. 366 days have 2 odd days.
