Readme · MD
Messy Employee Data — My NumPy & Pandas Practice Project

I'm learning NumPy and Pandas, and honestly, tutorials that use perfectly clean datasets don't really prepare you for real life. Real data is messy — missing values, weird formatting, duplicate rows, values that make no sense. So instead of practicing on a "nice" dataset, I built my own messy one and wrote a script to clean it up.

This repo has both: the dirty data, and the script I used to fix it.

What's in here
messy_employee_data.csv — a fake employee dataset (229 rows) that I intentionally made messy
clean_employee_data.py — my cleaning script
cleaned_employee_data.csv — what you get after running the script
About the dataset

It's a made-up dataset of employees — name, age, city, department, salary, join date, email, and a performance rating. Nothing here is real, it's all generated for practice.

I made sure to sneak in pretty much every kind of "dirty data" problem I could think of:

Missing values (some just blank, some literally the text "NaN")
inf and -inf values sitting in numeric columns
Numbers stored as text, like age being "twenty-five" or rating being "good"
Impossible values — negative ages, salary of -40000, age 1200, rating 999
Messy formatting — salary written as "$55,000" or "N/A", dates in different formats, some dates that don't even exist (like Feb 31st)
Inconsistent text casing and random extra spaces ("  Chicago ", "LOS ANGELES")
Broken emails (missing @, or a stray @@)
A bunch of duplicate rows and a couple of repeated employee IDs

Basically, I tried to break it in every way I've read data can break in the real world.

What the cleaning script does

Nothing fancy, just the standard cleanup steps in an order that actually works:

Force age, salary, and rating to be real numbers (anything that can't convert becomes NaN)
Get rid of inf / -inf values before doing any calculations with them
Fill in missing values using the mean or median
Drop duplicate rows
Fix negative salaries
Remove salary outliers using the 3-sigma rule
Fix unrealistic ages
Save the cleaned result to a new CSV
How to run it
bash
pip install pandas numpy
python clean_employee_data.py

Just update the file path at the top of the script to wherever you've saved messy_employee_data.csv on your machine.

Why I made this

I wanted actual hands-on practice with the stuff that comes up constantly in real data work — handling NaNs, converting types, catching duplicates, dealing with outliers — instead of just reading about it. This is very much a learning project, so if you spot something I could've done better, feel free to open an issue or a PR. I'd genuinely like to know.

Note

All the data here is completely made up — no real people, no real companies. It exists purely so I (and anyone else practicing Pandas) can have something realistically messy to clean.
