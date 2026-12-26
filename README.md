# Patient Appointment No-Shows

Exploratory data analysis of 110,527 medical appointments, looking at how many are missed and how attendance differs by age and gender.

## Findings

| Question | Result |
|---|---|
| How many appointments were missed? | 22,319 of 110,527 (20.2%), about 1 in 5 |
| Does age matter? | Patients who missed were younger: median age 33, against 38 for those who attended |
| Does gender matter? | Almost no difference: 20.3% of women's and 20.0% of men's appointments were missed |

These results describe the data. They do not show what causes a missed appointment.

![Age distribution by attendance](images/age-by-attendance.png)

## What the notebook does

1. **Inspect:** shape, types, missing values, duplicates and unique values
2. **Clean:** correct an invalid age (-1), drop ID columns, fix misspelled column names, reduce `handicap` to 0 or 1, and convert dates
3. **Explore:** distributions and charts by attendance, gender and age
4. **Summarize:** no-show rate, median age and rate by gender

See [no-show-analysis.ipynb](no-show-analysis.ipynb). Code comments are in Arabic.

## Data

`noshowapps.csv` is the public [Medical Appointment No Shows](https://www.kaggle.com/datasets/joniarroba/noshowappointments) dataset from Kaggle, covering appointments in Brazil in April to June 2016.

## Run it

```bash
git clone https://github.com/khaled21developer/data-analysis-see-data.git
cd data-analysis-see-data
pip install -r requirements.txt
jupyter notebook no-show-analysis.ipynb
```

## Tools

Python, Pandas, Matplotlib, Seaborn, Jupyter

## Author

**Khaled Hammad** (Gaza, Palestine)

[LinkedIn](https://www.linkedin.com/in/khaled-hammad-90b34425b) · [GitHub](https://github.com/khaled21developer) · khalidrhamad@gmail.com
