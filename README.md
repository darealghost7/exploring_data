What This Project Does
This is a simple analysis of Steam game data that looks at player counts and earnings by artist.

What's in the Data?
The dataset includes:

Game names and artists

Peak player numbers (highest players at once)

All-time peak players

Average gross (earnings)

What the Code Does
Loads the data

Reads the CSV file

Shows first 12 rows to see what's inside

Cleans up the data

Removes weird characters (like brackets [ ]) from numbers

Fixes missing values by filling them with averages

Checks data types to make sure numbers are stored as numbers

Explores the data

Counts rows and columns

Finds missing data

Groups games by artist to see total earnings

Simple Commands Used
df.head() - Look at first few rows

df.info() - Check data types and missing values

df.isnull().sum() - Count missing values

df.groupby('Artist')['Average gross'].sum() - Add up earnings by artist

What You Need
bash
pip install pandas numpy
How to Run
Put your CSV file in the same folder

Run the Python script

Check the output in your terminal

Example Output
The code will show you things like:

Total earnings grouped by different artists

How many games have missing data

Cleaned up player count numbers
