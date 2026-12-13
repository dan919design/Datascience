# CCM computing recruitment • CMP 262 Project 1

Daniel Nguyen | Fall 2024 Majors Survey

I explored how students heard about County College of Morris, why they chose computing and who answered the survey. The goal is to help the IT department decide which messages and outreach channels to test.

[Read the analysis and charts](Part_3.ipynb)

## Findings

Of 135 respondents who answered the job question, 127 wanted a computing job. Family or friends helped 137 of 195 respondents hear about CCM. Admissions and the IT website were common sources of program information. A guide that families can share could pair career examples with transfer paths.

CMP 128 contributed 119 responses. The survey reflects students already in class and cannot establish which recruiting methods caused enrollment.

## Files and run order

- [Part_1.ipynb](Part_1.ipynb) presents the five study questions and the plan for comparing responses.
- [Majors Survey Results - Fall 2024.csv](Majors%20Survey%20Results%20-%20Fall%202024.csv) is the original CCM course dataset with 197 responses and 90 fields.
- [DNproject1_part2.ipynb](DNproject1_part2.ipynb) explores the survey, renames fields, removes timestamps and checks for repeated answers.
- [Majors_Survey_Cleaned.csv](Majors_Survey_Cleaned.csv) contains 195 responses and 89 fields after dropping two repeated answer sets.
- [Part_3.ipynb](Part_3.ipynb) compares responses, displays four charts and suggests recruiting actions.

Keep all files together. Install Jupyter, pandas and Matplotlib with Python 3. Open the notebooks in order and run all cells from the repository folder. Part 2 regenerates the cleaned CSV. Part 3 reports package versions and uses the cleaned file.
