# Pandas Python Assignment -- Series, DataFrames and Sales Analysis

## Overview

This assignment demonstrates the use of the Pandas library for working
with Series and DataFrames, performing mathematical and statistical
operations, sorting and filtering records, grouping data, and analyzing
sales information.

The assignment is completed in a Jupyter Notebook. It uses predefined
student marks, student details, and sales data to demonstrate common
data manipulation and analysis operations. It also uses Pandas built-in
plotting to create simple charts.

## Assignment Task Overview

  -------------------------------------------------------------------------
  Task              Topic             What the program  Main concepts
                                      does              
  ----------------- ----------------- ----------------- -------------------
  Task 1            Pandas Series     Creates a Series  `pd.Series()`,
                    Basics            from a list of    `.values`,
                                      student marks and `.index`, `.dtype`,
                                      displays its      indexing and
                                      values, index,    slicing
                                      data type,        
                                      selected element, 
                                      and last values.  

  Task 2            Mathematical      Adds grace marks, Series arithmetic,
                    Operations on     subtracts marks,  element-wise
                    Series            multiplies marks, operations
                                      and divides marks 
                                      across the        
                                      Series.           

  Task 3            Python            Finds maximum,    `.max()`, `.min()`,
                    Functionalities   minimum, sum, and `.sum()`,
                    on Series         mean marks;       `.mean()`,
                                      checks which      `.apply()`, lambda
                                      students passed   functions
                                      and counts the    
                                      passing students. 

  Task 4            Create a          Creates a student `pd.DataFrame()`,
                    DataFrame         DataFrame         dictionaries,
                                      containing names, `.head()`,
                                      marks, and        `.tail()`,
                                      subjects;         `.shape`,
                                      displays the      `.columns`
                                      first and last    
                                      records, shape,   
                                      and column names. 

  Task 5            Important         Displays          `.info()`,
                    DataFrame         DataFrame         `.describe()`,
                    Functions         information and   `.sort_values()`,
                                      descriptive       `.reset_index()`
                                      statistics, sorts 
                                      students by       
                                      marks, and resets 
                                      the index.        

  Task 6            Filtering and     Filters students  Boolean indexing,
                    Conditional       based on marks,   comparison
                    Selection         subject, average  operators,
                                      marks, and        conditional
                                      failing criteria. filtering

  Task 7            Grouping and      Calculates        `.groupby()`,
                    Basic Analysis    average marks,    `.mean()`,
                                      student counts,   `.count()`,
                                      and maximum marks `.max()`
                                      for each subject. 

  Task 8            Pandas Plotting   Creates a bar     `.plot()`, bar
                                      chart, line       plot, line plot,
                                      chart, and        histogram
                                      histogram using   
                                      student marks.    

  Task 9            Sales Data        Creates a sales   DataFrame creation,
                    Analysis          DataFrame and     `.sum()`,
                                      calculates total  `.mean()`,
                                      revenue, average  `.max()`, Boolean
                                      revenue,          filtering, plotting
                                      highest-revenue   
                                      day, days above   
                                      average, and a    
                                      revenue bar       
                                      chart.            
  -------------------------------------------------------------------------

## Project Structure

``` text
GenAI_Assignment(10)_ShyamChidraw.ipynb
README.md
```

The assignment is provided as a single Jupyter Notebook. Each task is
organized into Markdown and code cells.

## Task Details

### 1. Pandas Series Basics

Creates a Pandas Series from a list of student marks.

**Input data**

``` python
marks = [78, 85, 90, 66, 72]
marks_series = pd.Series(marks)
```

**Operations performed**

-   Displays the Series values using `.values`.
-   Displays the index using `.index`.
-   Displays the data type using `.dtype`.
-   Accesses the first element using `marks_series[0]`.
-   Displays the last two elements using `marks_series[-2:]`.

**Main Pandas concepts:**

-   `pd.Series()`
-   `.values`
-   `.index`
-   `.dtype`
-   Series indexing and slicing

### 2. Mathematical Operations on Series

Performs arithmetic operations on the `marks_series` created in Task 1.

**Operations performed**

-   Adds 5 grace marks to all students.
-   Subtracts 2 marks from all values.
-   Multiplies all marks by `1.05`.
-   Divides all marks by `2`.

These operations are applied element-wise to the Series. The original
Series remains unchanged because the results are printed directly
without assigning them back to `marks_series`.

### 3. Python Functionalities on Series

Uses built-in Series methods and the `apply()` function to analyze
student marks.

**Operations performed**

-   `marks_series.max()` -- finds the highest mark.
-   `marks_series.min()` -- finds the lowest mark.
-   `marks_series.sum()` -- calculates the total marks.
-   `marks_series.mean()` -- calculates the average marks.
-   `marks_series.apply(lambda x: x >= 70)` -- checks whether each
    student's marks are at least 70.
-   Sums the Boolean results to count the students who passed.

### 4. Create a DataFrame

Creates a DataFrame from a dictionary containing student names, marks,
and subjects.

**Input data**

``` python
students_dict = {
    'Name': ['Amit', 'Neha', 'Rahul', 'Sneha', 'Pooja'],
    'Marks': [78, 85, 90, 66, 72],
    'Subject': ['Math', 'Math', 'Science', 'Science', 'Math']
}

students = pd.DataFrame(students_dict)
```

**Operations performed**

-   Displays the first three rows using `students.head(3)`.
-   Displays the last two rows using `students.tail(2)`.
-   Displays the DataFrame dimensions using `students.shape`.
-   Displays column names using `students.columns`.

### 5. Important DataFrame Functions

Demonstrates commonly used DataFrame inspection and sorting methods.

**Operations performed**

-   `students.info()` -- displays column names, non-null counts, and
    data types.
-   `students.describe()` -- displays descriptive statistics for numeric
    columns.
-   `students.sort_values(by='Marks', ascending=False)` -- sorts
    students by marks in descending order.
-   `reset_index(drop=True, inplace=True)` -- resets the sorted
    DataFrame index and drops the old index.

The sorting operation is performed on a separate DataFrame named
`marks_sorted`, so the original `students` DataFrame is retained.

### 6. Filtering and Conditional Selection

Uses Boolean conditions to select particular student records from the
`students` DataFrame.

**Filters performed**

-   Students who scored more than 75 marks.
-   Students belonging to the `Math` subject.
-   Students who scored more than the average marks.
-   Students who failed, with marks below 70.

**Main concepts:**

-   Boolean indexing
-   Comparison operators such as `>`, `<`, and `==`
-   Selecting DataFrame rows based on conditions

### 7. Grouping and Basic Analysis

Groups student records by subject and performs calculations on each
group.

**Operations performed**

-   `students.groupby('Subject')['Marks'].mean()` -- calculates average
    marks per subject.
-   `students.groupby('Subject')['Marks'].count()` -- counts the
    students in each subject.
-   `students.groupby('Subject')['Marks'].max()` -- finds the maximum
    marks per subject.

### 8. Pandas Plotting -- Simple Graphs

Uses the built-in Pandas plotting functionality to visualize student
marks.

**Plots created**

-   Bar graph of student names versus marks.
-   Line graph of marks across student names.
-   Histogram showing the distribution of marks.

The plots are created using:

``` python
students.plot(kind='bar', x='Name', y='Marks')
students.plot(kind='line', x='Name', y='Marks')
students.plot(kind='hist', y='Marks')
```

### 9. Mini Use Case -- Sales Data Analysis

Creates a DataFrame containing daily revenue for five days and performs
basic sales analysis.

**Input data**

``` python
sales = {
    'Day': ['Mon', 'Tue', 'Wed', 'Thu', 'Fri'],
    'Revenue': [1200, 1500, 900, 2000, 1800]
}

sales_df = pd.DataFrame(sales)
```

**Operations performed**

-   Displays the sales DataFrame.
-   Calculates total revenue using `sales_df['Revenue'].sum()`.
-   Calculates average daily revenue using `sales_df['Revenue'].mean()`.
-   Finds the day with the highest revenue using the maximum revenue
    value and Boolean filtering.
-   Displays days where revenue is greater than the average.
-   Creates a bar chart of revenue against day.

## Requirements

-   Python 3.9 or later
-   Jupyter Notebook or JupyterLab
-   Pandas
-   Matplotlib

## How to Run

1.  Install Python if it is not already installed.
2.  Install the required libraries:

``` bash
pip install pandas matplotlib notebook
```

3.  Open a terminal in the folder containing the notebook.
4.  Start Jupyter Notebook:

``` bash
jupyter notebook
```

5.  Open `GenAI_Assignment(10)_ShyamChidraw.ipynb`.
6.  Run the cells in order using **Run All** or execute each code cell
    individually.

The notebook uses data defined within its cells. No external dataset,
database, web server, or API is required.

## Expected Output

The notebook displays:

-   Pandas Series values, index, data type, and selected elements.
-   Results of arithmetic operations on student marks.
-   Maximum, minimum, total, and average marks, along with pass/fail
    checks.
-   A student DataFrame and its structure.
-   DataFrame information, descriptive statistics, and sorted student
    records.
-   Filtered student records based on marks and subjects.
-   Subject-wise average, count, and maximum marks.
-   Bar, line, and histogram plots for student marks.
-   Sales records, total revenue, average daily revenue, highest-revenue
    day, days above average, and a revenue bar chart.

## Concepts Demonstrated

-   Creating and inspecting Pandas Series
-   Series indexing and slicing
-   Performing arithmetic operations on Series
-   Applying functions and lambda expressions to Series
-   Creating DataFrames from dictionaries
-   Inspecting DataFrame structure and descriptive statistics
-   Sorting DataFrame records
-   Resetting DataFrame indexes
-   Filtering rows using Boolean conditions
-   Grouping data with `groupby()`
-   Performing group-wise aggregation
-   Creating bar charts, line charts, and histograms
-   Analyzing daily sales and revenue data

## Notes

-   The tasks are completed in the order presented in the Jupyter
    Notebook.
-   Task 2 and the following Series tasks use the `marks_series` created
    in Task 1.
-   Tasks 4 to 8 use the `students` DataFrame created in Task 4.
-   Task 9 creates a separate `sales_df` DataFrame.
-   Run the notebook cells from top to bottom so that variables are
    defined before they are used.
-   The pass condition in Task 3 is marks greater than or equal to 70,
    while the failing condition in Task 6 is marks below 70.
-   Task 8 and Task 9 require Matplotlib for displaying plots.
-   The notebook contains predefined sample data; it does not request
    user input.
