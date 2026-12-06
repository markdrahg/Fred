# Matplotlib Practice Assignments

Install: `pip install pandas matplotlib`

Use the CSV or JSON version of each dataset in `datasets/`. Attempt the tasks before checking the instructor solutions.

## Assignment 1: Student Performance (Beginner)
**Dataset:** `student_scores.csv` (or `.json`)

A school wants to understand how students performed in four subjects.

1. Import pandas and `matplotlib.pyplot`.
2. Load the CSV into a DataFrame and display the first five rows.
3. Create a **bar chart** showing each student's Maths score.
4. Create a **line plot** comparing Maths and Science scores across students.
5. Create a **histogram** showing the distribution of Maths scores.
6. Create a **pie chart** showing the number of students in these Maths bands: Excellent (80–100), Good (60–79), Needs Improvement (0–59).
7. Add a title, axis labels and readable tick labels to every chart.

**Challenge:** Which subject has the highest average score? Calculate each subject's mean and plot the averages in a bar chart.

## Assignment 2: Monthly Business Sales (Beginner–Intermediate)
**Dataset:** `monthly_sales.csv` (or `.json`)

A small business wants to review its sales performance over one year. Revenue is in Ghana cedis (GH₵).

1. Load the dataset and inspect its columns and data types.
2. Create a **line plot** of monthly revenue.
3. Create a **bar chart** of orders per month.
4. Create a **scatter plot** to explore the relationship between orders and revenue.
5. Create a **histogram** of monthly revenue.
6. Add grid lines, titles, axis labels and markers where appropriate.

**Challenge:** Calculate average monthly revenue and identify the month with the highest revenue. Annotate that month on the line plot.

## Assignment 3: Ghana City Weather Comparison (Intermediate)
**Dataset:** `ghana_weather.csv` (or `.json`)

This contains illustrative monthly weather figures for Accra and Kumasi. It is practice data, not official climate data.

1. Load the dataset and inspect it.
2. Create a **line plot** comparing average high temperatures for Accra and Kumasi.
3. Create a **grouped bar chart** comparing monthly rainfall for both cities.
4. Create a **scatter plot** of average high temperature against rainfall, using a different marker or colour for each city and adding a legend.
5. Create **box plots** comparing monthly rainfall distributions.
6. Add titles, axis labels, legends and readable month labels.

**Challenge:** Which city has greater variation in monthly rainfall? Use the box plot and calculate standard deviation to support your answer.

## Submission
Submit one `.py` file containing your code. Include all required plots, comments explaining what each plot communicates, and use `plt.show()` or `plt.savefig()` to display/save the charts.
