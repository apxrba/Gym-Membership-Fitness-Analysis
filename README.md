# Gym and Fitness Membership Analysis

This project performs data visualization in Python on a gym membership dataset. The Excel file (sheet `Data`) holds 2,000 member records across nine columns: Member_ID, Joining_Month, Workout_Goal, Gender, Membership_Type, Trainer_Level, Visits_Per_Month, Membership_Fee and Weight_kg. Each row is one member: their goal, plan type, trainer level, monthly visits, fee paid and body weight.

The code runs in Google Colab using pandas, Matplotlib and Seaborn. It uploads the Excel file, then cleans the data by removing rows with null values and 100 duplicate rows, leaving 1,111 clean records. Four graphs are then created, each with a title and axis labels:

1. Strip plot of Membership_Fee for each Workout_Goal
2. Scatter plot of Visits_Per_Month against Membership_Fee
3. Box plot of Visits_Per_Month for each Trainer_Level
4. Bar plot of average Weight_kg for each Membership_Type

To run it, open the notebook in Colab, execute the cells in order and upload the Excel file when prompted.

Key observations: visit frequency is nearly identical across trainer levels, and average member weight stays between 76.9 and 79.1 kg across membership types.

Author: Apurba Mondal, BBA Honours, Bhawanipur Global Campus.
