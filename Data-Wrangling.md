# Created on 01/18/2018
**Create a short document (1-2 pages) in your GitHub describing the data wrangling steps that you undertook to clean your capstone project data set. What kind of cleaning steps did you perform? How did you deal with missing values, if any? Were there outliers, and how did you decide to handle them? This document will eventually become part of your milestone report.**
 
Generally, the data analysis process can be thought about in four parts:
Data Cleaning
Data Transformation
Data Visualization
Data Modeling
 
Just wanted to write up a short documentation on Data Wrangling steps that I worked on till date for my dataset. This is for my first capstone project (“IBM HR Analytics Employee Attrition & Performance”) that I am writing in form of a story. Hope this will be a good one.

Cleaning data using Pandas and Jupyter notebook.

It's all well and good saying we're going to clean data but do we even know how it's dirty? We need to eyeball that sucker and figure how it looks. It sounds tedious but I believe that this will be really helpful in all my future projects.
The very first step that I performed for my dataset was importing and taking a look of the data. For this, we need to read our data into pandas and take a look for ourselves.
 
**Step1:-Importing and reading CSV file**

file_input = 'C:\\Users\\Sneha Rani\\CapstoneProject-LR\\ibm-hr-attrition.csv'

df1 = pd.read_csv(file_input, index_col=None)

df1.head(5) 
 
Here I am trying to import pandas using the alias 'pd', then we read in our data.Code df1.head(5) shows us the first 5 rows and headers-it gives us an idea what to expect.While loading my dataset, I didn't find any missing value and my dataset is precleaned. But still, to double check that my dataset contains any missing value, I verified by using .isnull() method and chained it with .sum()method to get the count of any missing value in my data frame.
Since I didn't encounter any missing value, there was no such scenario of filling up the missing values. But there are a lot of ways for filling up the missing values like below:
    
pad / ffill:-Fill values forward

bfill / backfill:-Fill values backward and many more.
 
**Step2:-Checking the data types/shaping/describing**

I also have to consider what type of values each of our columns are stored as. We might see in some cases that numbers are imported as text strings making it impossible to perform calculations on them.To check this I use the following command:
df1.info()
This will return a list with the data types in it - the most common types are int, float, datetime, and object. An object is often an alias for a string. All Pandas knows is that it can't perform mathematical calculations on an object.
Next, I want to know how many columns and rows are in our dataset. To do that I use .shape like:

df1.shape

I want to see some key stats in my data frame without delving too deep, mean values, min, and max so that we can get a feel for what we're working with. To do that I use the .describe like:

df1.describe

**Step3**:-Coming to outliers, I haven’t come across any high impact outliers for my dataset till yet.
 
Finally, after all these stuff, now my data is ready to deal with some sort of manipulation, filtering and merging/concatenating/joining depending upon the requirement.
 
As of now, I think "Attrition" will be good to be considered as target variable as it consists of categories.(Yes/No) and rest can be considered as features/predictor variables for my project “IBM HR Analytics Employee Attrition & Performance”. 
