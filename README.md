# Students' Perspectives on Using Generative AI in Mathematics-Related Courses

This repository holds the data and analysis notebooks for a survey study on how master's students at Universitas Islam Internasional Indonesia (UIII) use Generative AI (GenAI) tools in their mathematics-related courses. It covers how students use these tools, what drives their use, and how they view accuracy, ethics, and challenges.

## Research Questions

| RQ | Focus | Notebook |
|----|-------|----------|
| **RQ1** | How students use GenAI in mathematics-related courses: which tools, why they chose them, and how often they use them | `RQ_1_GenAI_in_Math.ipynb` |
| **RQ2** | Which factors influence how often students use GenAI | `Validity_Test_RQ2_3_GenAI_in_Math.ipynb` |
| **RQ3** | How students perceive GenAI's accuracy and reliability, its ethical implications, and the challenges of using it | `Validity_Test_RQ2_3_GenAI_in_Math.ipynb` |

## Repository Contents

| File | Description | Open |
|------|-------------|------|
| `RQ_1_GenAI_in_Math.ipynb` | Descriptive analysis of GenAI usage (items B1–B6) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ankirani/GenAI-in-Math/blob/main/RQ_1_GenAI_in_Math.ipynb) |
| `Validity_Test_RQ2_3_GenAI_in_Math.ipynb` | Instrument validity and reliability tests, plus the RQ2 and RQ3 analyses | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ankirani/GenAI-in-Math/blob/main/Validity_Test_RQ2_3_GenAI_in_Math.ipynb) |
| `Generative AI in Mathematics-Related Courses (UIII Master’s Students) (Jawaban).xlsx` | Survey responses (Google Forms export) | – |

## Dataset

- **Respondents:** UIII master's students taking at least one mathematics-related course. The analysis includes the 30 students who reported using GenAI.
- **Instrument:** An online questionnaire with closed items on a 5-point scale and open-ended questions.

| Section | Items | Content |
|---------|-------|---------|
| A | A2–A5 | Background: study program, semester, mathematics course enrolment, prior GenAI use |
| B | B1–B6 | GenAI usage: most-used app, reason for choosing it, overall and task-specific frequency of use |
| C | C1–C8 | Factors influencing use, adapted from UTAUT: usefulness, social influence, lecturer permission, motivation, facilitating conditions, and an open-ended reason |
| D | D1–D4 | Perceived accuracy and reliability, verification habits |
| E | E1–E4 | Ethical implications: disclosure, academic integrity, privacy |
| F | F1–F3 | Challenges: overreliance, difficulty evaluating answers, and open-ended concerns |

Frequency items (B3–B6) are coded 1 = never, 2 = rarely, 3 = sometimes, 4 = often, 5 = very often. Agreement items are coded from 1 = strongly disagree to 5 = strongly agree.

## Methods

**Instrument validation**
- **Validity:** Pearson item–total correlation. An item is valid if r ≥ 0.30 and p < 0.05.
- **Reliability:** Cronbach's alpha. α ≥ 0.80 is good, 0.70 ≤ α < 0.80 is acceptable, and α < 0.70 is poor.

**RQ1: GenAI usage**
- Frequencies and percentages of the most-used GenAI applications (B1)
- Word cloud and term frequencies of students' reasons for choosing an application (B2)
- Mean, standard deviation, and boxplots of usage frequency (B3–B6)

**RQ2: Influencing factors**
- Four simple linear regressions (OLS) testing the effect of each factor on overall GenAI use (B3):
  - H1: Perceived Usefulness (C1, C2)
  - H2: Social Influence (C3)
  - H3: Learning Motivation (C5)
  - H4: Facilitating Conditions (C6, C7)
- Word cloud of open-ended reasons for using or not using GenAI (C8)

**RQ3: Perceptions and challenges**
- Descriptive statistics and one-sample t-tests against the neutral value (3) for D1–D3, E1, E2, E4, F1, and F2
- Thematic analysis of open-ended challenges (F3), using keyword-based coding with manual corrections. Six themes were identified:
  1. Accuracy and Reliability
  2. Lack of Detailed Mathematical Explanations
  3. Overreliance and Reduced Critical Thinking
  4. Prompting and Contextual Understanding
  5. Differences in Mathematical Approaches
  6. Limited Access and AI Usage Restrictions

## Requirements

- Python 3.10+
- `pandas`, `numpy`, `scipy`, `statsmodels`, `pingouin`
- `matplotlib`, `seaborn`, `wordcloud`
- `openpyxl` (for reading Excel files)

The code is released under the MIT License. The survey data is provided for academic and research purposes only.
