# Compare Data Science

Who graduates on time? This notebook looks at first-year student data to find out. It was made for the Compare Data Science hackathon at Universitas Negeri Jakarta in June 2025.

![Who graduates on time?](docs/cover.webp)

The chart shows how much each factor weighs in the model.

## How it works

1. **Clean the data.** 140 students, minus 6 rows with missing values.
2. **Compare the two groups**, on time and late, across six factors such as grades, credits, and family support.
3. **Train a Random Forest** to predict who graduates on time.
4. **Predict 60 new students** in the test file.

![On time or late: what differs?](docs/groups.webp)

## Findings

- First-semester GPA and the number of credits taken matter most.
- Tested on 27 students it had not seen, the model got 23 right (85%). It found all 20 late graduates, but only 3 of the 7 who graduated on time.
- The 93% shown in the notebook comes from an earlier run that kept the rows with missing values.

Open `Copy_of_Welcome_To_Colab.ipynb` to see every step.
