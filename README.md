Exploring Causes of Death Across Four Countries Using SQL

Introduction

I've been learning SQL and wanted to move beyond practising queries with sample datasets. For this project, I decided to explore real-world public health data from the World Health Organization (WHO).
Coming from a pharmacy background, I am  particularly interested in healthcare data. I was curious about the leading causes of death in different countries and whether the patterns varied between males and females.

I used SQL Server to explore the data for Canada, the United States, the United Kingdom and China.

What I wanted to find out
What are the ten leading recorded causes of death in each country?
Are there differences between male and female mortality data?
How do the results compare across the four countries?

Dataset
I obtained the data from the World Health Organization's Global Health Observatory.
The analysis covers four countries:
Country Code
Canada  CAN
United States USA
United Kingdom GBR
China   CHN

I organised the data into separate datasets for males and females.

What I did with SQL
I used SQL Server to query the datasets and retrieve the information I needed.
Some of the SQL concepts I practised include:
SELECT and WHERE to retrieve and filter records.
GROUP BY to organise the data by country, cause of death and sex.
MAX() to identify the highest recorded deaths-per-population value.
ORDER BY to sort the results.
TOP 10 to retrieve the ten highest values.
Subqueries to structure individual queries.
UNION to bring the results together.

I initially wrote separate queries for each country and sex, then combined them to produce one result set.

What I learned
This project allowed me to apply what I've been learning in SQL to a dataset related to my professional background.
I also got more comfortable working with multiple datasets, filtering information and combining query results.
I'm still learning, so this is very much part of my development as I explore the world of data analytics.

What's next?
I'd like to continue exploring this dataset, particularly by looking at changes over time and finding ways to present the results visually.
I'm also continuing to develop my skills in Sql, Python, Power BI and Tableau.

Data Source
World Health Organization (WHO)
WHO Global Health Observatory – Canada
