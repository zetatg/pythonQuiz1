# Python for Data Analysis — exam-prep quiz

A Kahoot-style practice quiz for **Python for Data Analysis (SFT6503)**. Open `index.html` in a browser or visit the GitHub Pages site.

**2209 questions in 39 batches:**

- **Tests:** the real Midterm 1 and Endterm questions, word for word, in two variants each.
- **Sample questions:** the course sample bank (English PDF plus the 3 extra questions only in the Russian PDF), and the syllabus's sample test questions, IWS topics and course rules.
- **Lectures:** one batch per lecture (1–14).
- **Labs:** one batch per lab (1–10).
- **Practice:** one batch per practice notebook.

## How to play

1. **Pick a batch** (or **All**).
2. **Set a timer** (Off / 20 s / 30 s / 60 s).
3. **Choose an order:**
   - **Shuffle** randomizes the questions.
   - **In order** follows the source.
4. **Answer.** Tap an answer tile, or press **1–9**.
   - Multi-answer questions say how many answers to pick; press **Submit** when done.
   - A few questions ask you to type the answer.
5. **Go to the next question** with **Enter**, **Space** or the **Next** button. Enter never skips a question you have not answered.

**Code questions.** "What does this code print?" questions show the code in a monospace block. Every code-output answer was checked by running the code (pandas 3 / NumPy 2).

**Saving and review.**

- Your progress is saved in the browser (localStorage keys `pyQuizProgress` and `pyQuizActivity`), so you can continue later.
- At the end you get an accuracy ring, a full review, and **Retry wrong** to replay only the questions you missed.

## Batches

| Group | Chip | Batch | Questions |
|---|---|---|---|
| Tests | Mid 1 · V1 | Midterm 1 · Variant 1 | 25 |
| Tests | Mid 1 · V2 | Midterm 1 · Variant 2 | 25 |
| Tests | End · V1 | Endterm · Variant 1 | 25 |
| Tests | End · V2 | Endterm · Variant 2 | 25 |
| Sample questions | Sample | Sample questions (course bank) | 106 |
| Sample questions | Syllabus | Syllabus: sample test questions, IWS topics and course rules | 22 |
| Lectures | Lec 1 | Lecture 1: Intro to data science. Python basics | 102 |
| Lectures | Lec 2 | Lecture 2: Data structures and sequences | 97 |
| Lectures | Lec 3 | Lecture 3: Functions and files | 82 |
| Lectures | Lec 4 | Lecture 4: NumPy basics | 159 |
| Lectures | Lec 5 | Lecture 5: Getting started with pandas | 136 |
| Lectures | Lec 6 | Lecture 6: Data loading, storage and file formats | 107 |
| Lectures | Lec 7 | Lecture 7: Data cleaning and preparation | 101 |
| Lectures | Lec 8 | Lecture 8: Data wrangling: join, combine, reshape | 80 |
| Lectures | Lec 9 | Lecture 9: Plotting and visualization | 92 |
| Lectures | Lec 10 | Lecture 10: Data aggregation and group operations | 74 |
| Lectures | Lec 11 | Lecture 11: Time series | 103 |
| Lectures | Lec 12 | Lecture 12: Time series (periods, resampling, moving windows) | 75 |
| Lectures | Lec 13 | Lecture 13: Advanced pandas | 65 |
| Lectures | Lec 14 | Lecture 14: Introduction to machine learning | 59 |
| Labs | Lab 1 | Lab 1: Comprehensions; lists, tuples, sets, dicts, functions, files | 34 |
| Labs | Lab 2 | Lab 2: Built-in data structures | 42 |
| Labs | Lab 3 | Lab 3: Files | 22 |
| Labs | Lab 4 | Lab 4: NumPy tasks and NumPy I/O | 21 |
| Labs | Lab 5 | Lab 5: DataFrames | 49 |
| Labs | Lab 6 | Lab 6: Sorting, groupby, pivot, missing values, file formats | 41 |
| Labs | Lab 7 | Lab 7: Combining data (concat, joins, reshaping) | 42 |
| Labs | Lab 8 | Lab 8: Plotting data | 33 |
| Labs | Lab 9 | Lab 9: Group by | 51 |
| Labs | Lab 10 | Lab 10: Time series | 60 |
| Practice | Pr 1 | Practice 1: Python fundamentals and NumPy intro | 35 |
| Practice | Pr 3 | Practice 3: Functions and modules | 29 |
| Practice | Pr 4 | Practice 4: NumPy arrays | 33 |
| Practice | Pr 5 | Practice 5: pandas Series | 25 |
| Practice | Pr 6 | Practice 6: Descriptive statistics | 21 |
| Practice | Pr 7 | Practice 7: Merging data | 24 |
| Practice | Pr 8 | Practice 8: Plotting with Matplotlib | 35 |
| Practice | Pr 9 | Practice 9: Aggregation | 19 |
| Practice | Pr 10 | Practice 10: Time series | 33 |
| | All | All questions | 2209 |

## Coverage

`COVERAGE.md` lists every term, function, method, parameter, definition and figure from each lecture, lab and practice file, including text in slide images, code screenshots, and the images embedded in the lab, practice and lecture notebooks (tables, sample runs, figures). It also covers the Russian-language lecture slides and notebooks, the syllabus, and the alternative Lab 1 from the solved-labs archive. Each term is listed with the question that covers it. **0 terms are missing.** Question numbers refer to the batch played **In order**.

## Notes

- The code uses current pandas spellings: `'ME'` (month end), `'YE'` and `'Y-DEC'` (year), `'min'` (minutes), `'h'` (hours), `'ms'` (milliseconds), and `ffill()` instead of `fillna(method='pad')`.
  - The lectures use the older aliases: `'M'`, `'A-DEC'`, `'T'`, `'H'`, `'L'`.
  - Questions about the lecture code name both spellings.
- **Midterm keys:** the midterm forms showed no correct answers, so these keys were set from the lecture material. Judgment calls:
  - Variant 1: Q20.
  - Variant 2: Q4, Q11, Q18, Q20.
- **Sample bank:** a few keys disagree with what pandas actually prints:
  - `freq='infer'` does not raise; the result simply has no frequency.
  - `ewm(span=2)` gives 17.5 / 26.153846, not 16.666667 / 26.666667.
  - The quiz keeps the bank's key and flags it here.
- **Lecture 1:** the slide says `np.linalg.solve([[3,2],[1,4]], [7,10])` prints `[1. 2.]`; the real result is `[0.8 2.3]`, which is the answer used.
- **Lab 9:** in `items_ordered.xlsx`, five prices were turned into dates by Excel (e.g. 12.50 → Dec 1950). The quiz uses the corrected prices, which reproduce the lab's expected answers.
- **Lab 10, Exercise 2:** the desired-output image lists 10-28 before 10-30, which contradicts the stated rule (ties sorted by start date descending). The quiz follows the rule.
- **Lecture 8 notebook:** Table 8-1 lists `'output'`; the correct option is `how='outer'`.
- **Syllabus one-choice sample:** both `sorted(total_costs, reverse=True)` and `sorted(total_costs.keys(), reverse=True)` give the right answer, so the quiz asks it as select-all.
- **Lab 9, Exercise 10:** the maker lists say "mercedes", but the data spells it "mercedes-benz", so only 7 makers match.
