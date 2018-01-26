Hello Everyone,

Just writing a short documentation on data storytelling part for my capstone project "IBM HR Analytics Employee Attrition & Performance". 
As if now, I came across with few interesting questions while doing analysis on my dataset.Before moving to some interesting questions,I just want to list the columns that my dataset contains. It consists of 35 columns/features which includes Age,Attrition,BusinessTravel,DailyRate,Department,DistanceFromHome,Education,EmployeeCount,EmployeeNumber,EnvironmentSatisfaction,Gender,HourlyRate,JobInvolvement,JobLevel,JobRole,JobSatisfaction,MaritalStatus,MonthlyIncome,MonthlyRate,NumCompaniesWorked,Over18,OverTime,PercentSalaryHike,PerformanceRating,RelationshipSatisfaction,StandardHours,StockOptionLevel,TotalWorkingYears,TrainingTimesLastYear,WorkLifeBalance,YearsAtCompany,YearsInCurrentRole,YearsSinceLastPromotion,YearsWithCurrManager.
          So,these are list of questions that struct into my mind while seeing the dataset such as:
								
**_Which age-group people contribute maximum attrition?_**

**_What is the count of married people and unmarried people attrition rate? Are married people more prone to attrition?_**

**_What is the count of people working OverTime and YearsInCurrentRole? Are these features one of major cause for people moving out of company?_**

**_What is the count of attrition of each department on the basis of RelationshipSatisfaction?_**

**_Does JobSatisfaction and JobRole impact gradual loss of employees? Are these two features have a common pattern? _**

**Analysis 1:**

I first started my analysis by surveying "Age" feature of my dataset.I explored ten most working age people in company by using 
value_counts().I also plotted bar garph  and found that people of Age 34 and 35 are top most ages employeed. Also the mean 
age of the people is 37 which is quite close to the top age working employees in company.This means most of the people belong to mid-age adults and it can be one of the factor for higher attrition.

**Analysis 2:**

So, I further deep dived into that and divided age into four groups:
(Age 15-24):-Young_adults
(Age 25-40):-Mid_age_adults
(Age 41-54):-Mid_to_old_adults
(Age 55-64):-Old_adults
Also counted number of Attrition('No'/'Yes') for each group and plotted barh graph. From the graph,I found that count of Mid_age_adults are more and are the highest contributor for Attrition and Old_adults group of people have least attrition rate.

**Analysis 3:**

Coming to second question survey , we found that based on MaritalStatus, people who are 'Single' are more prone to attrition than people who are married or divorced which is another interesting fact.

**Analysis 4:**

First I counted number of employees who have spent same number of years in their current role.I analyzed that maximum number of employees leaving the company have spent less than a year, between 2-3yrs or 7-8yrs in the company.
I further included overtime feature in the above analysis to see if people who are working overtimeand spending same number of years in the company are leaving the company more frequently or not.After plotting factorplot graph , I observed that people who worked overtime have left the company most.

**Analysis 5:**

First I counted attrition on each department by using count plot and observed that research and development field has highest attrition count. Then I added another feature 'RelationshipSatisfaction' to see if the satisfaction level has any impact on employees leaving these department. After plotting  factorplot, I don't see any variance on attrition based on the RelationshipSatisfaction feature. All four different levels(Low, Medium, High, Very High) has the similar number of attrition.

**Analysis 6:**

From the plotted graph based on JobRole and JobSatisfaction feature, I see that employees in these roles(Sales Executive, Research Scientist, Laboratory Technician) leave the company most if they have low job satisfaction or high job satisfaction(which is not very high).
Sales Representative employees count of attrition are very similar under all job satisfaction levels.