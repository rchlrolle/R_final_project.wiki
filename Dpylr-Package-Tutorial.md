# 1: Overview

In this tutorial, we will learn about the package `dpylr` and how to apply it to the data we want to run a Statistical Analysis on.

### Learning objectives:

> -   Gain a deeper understanding about `dyplr`
>
> -   Apply the `dyplr` functions you learned to any set of data you are working with
>
> -   Make inferences using Anova test results

# 2: Dplyr Package

The `dplyr` is commonly using to manipulate data for analysis. Given the phrase assigned with this package is "A Grammar of Data Manipulation" it is an analysts most valuable tool when processing data in R (Wickham et al.).

> There are over 100 functions available, each aiding in the reconstruction of the data frame, BUT we will only using the following to analyze our set of data:

```         
 filter(): select specific rows

 mutate(): create new columns or modify within the same data frame

 rename(): change names of columns

 group_by(): group data base on specified variable

 summarize(): usually paired with a function like `group_by()`; helps achieve 
               calculated values for the certain groups

 glimpse(): shows a brief summary of a dataset. For example, displays the 
            structure of a column such as whether it is a character or double

 arrange(): reorder rows based on specified variable

   desc() : paired with `arrange` function; displays column in descending order
```

![(Data Bentobox)](dplyr%20image.png)

## Additional Features 2.1

We will be needed a couple of additional functions to help us manipulate the data frame provided. The `separate()` function from the `tidyr` package will be useful later on. We can separate columns by specifying a delimiter function.

The piping operator `%>%` is apart of the `magrittr` package and will be essential throughout the cleaning process. Instead of writing lines of code and forgetting to close parentheses `(`. This function, will simplify our code.

## Sample Data 2.3

We will be using the following sample data to practice the new functions we have learned.

```{r}
# Creating sample data
student_data <- data.frame(
  StudentID = c(1, 2, 3, 4, 5),
  Full_Name = c("Doe, John", "Smith, Alison", "Johnson, Robert", "Brown, Evelyn", "Smith, Jamie"),
  Math_Score = c(85, 72, 90, 65, 78),
  Science_Score = c(92, 88, 75, 80, 85),
  History_Score = c(78, 85, 70, 60, 92)
  
)

```

Now it is time to apply the functions. We will need to call the packages. If you have not installed them, do so now using `install.packages("name_of_package")`.

```{r, echo=FALSE}
library(dplyr)
library(tidyverse)
library(magrittr)
```

Using the piping operator `%>%`, we can combine all of these arguments

```{r}

analyzed_data <- student_data%>%
  select(Full_Name, Math_Score, Science_Score,History_Score)%>% #did not want studentID included
  rename(Math= Math_Score, Science= Science_Score, History = History_Score)%>% #New name is on left of '=' & old name is on the right
  mutate(total= Math+Science+History)%>% #Using the New names now
  separate(Full_Name, into= c("Last_name", "First_name"), sep=",")%>% #1st call the variable you want to alter, then name the columns that will separate
  group_by(Last_name)%>%
  summarize(avg_math=mean(Math))%>%
  arrange(desc(avg_math))%>%
  filter(avg_math>70)%>%
  glimpse()
  
  
  

```

# 3: Data Description

Now that you got a taste of using these functions, it is time to implement this in the larger data frame. For this tutorial, we will clean and manipulate data from the U.S. Census Bureau website (Bureau).

The data provided a sample of 2022 payroll from the government positions. The following variables were provided:

> State Government position Full-time Payroll Count of Full-time Employers Part-time Payroll Count of Part-time Employers Total Payroll

# 4: Exploring a Large Dataset

### Where to begin?

Before I clean the data and decide on a research question, it is important to explore the data to see what variables I will be dealing with. I will do this my using the following functions in the Base R package: `view()`, `nrow()`, `ncol()`, `length(names())`. These functions will assist with my exploration process and get me familiarized with the dataset I will be working with.

```{r}
#loading data in script
library(readxl)
salaries<- read_excel("2022_state.xlsx")
salaries
```

```{r}
head(salaries)  #looking a the first few rows
nrow(salaries)/50  #how positions for 50 states
ncol(salaries)     #how many columns

```

> [Note:]{.underline} Once the data was imported from Excel, the names of the columns did not transfer properly. `rename columns; starting w/ line 15` The number of rows are way too large for analyzing. The total rows are 1992 and for each state, there are about 39 variables. `condense and/or omit variables` Again, to simplify results, we will be viewing on the total payroll for all forms of employment. `filter necessary collumns and rows`

## 4.1. Research Question--Cleaning Data

After exploring the data, I was able to develop my research question.

> **Which state government pays the highest salary?** *As I stated in the previous section, it is important to have a plan before tackling your data*. In order to find the highest salary, I will most likely use a graph for visualization and a table to look at the concrete numbers. After using visualization tools, I want to ensure that the conclusion is statistical significant and run a `one-way anova test`. Alpha will equal 0.05. Therefore, if the `p-value is less than 0.05`, it will ensure it's significance.

We will be calling the `tidyverse` package to utilize both features in `dplyr`and `ggplot2`

```{r, echo=FALSE}
library(tidyverse) 

```

Now we will isolate the 4th & 6th columns & rows 14:1992. Then rename it to total_salaries. The `select` , `slice`, and `mutate` functions from the `dplyr` package will help us execute this task.

```{r}
salaries%>%
  select("STATE GOVERNMENT: EMPLOYMENT AND PAYROLL DATA","...2","...4","...6")%>%
  slice(15:1992)%>%
  filter(...6 > 0)%>% #decided to filter out the positions that had a zero total
  mutate(full_time = "...4",
         part_time = "...6",
         states = "STATE GOVERNMENT: EMPLOYMENT AND PAYROLL DATA",
         positions = "...2"
         )%>%
  print()

```

Ran into a problem when mutating the columns. For some reason each equates the whole column to assigned title and replaces the numeric values.

> Let's try this again...

So `rename` specifies renaming the column. ALWAYS remember that `mutate` manipulates the rows in columns.

```{r}


payroll <- salaries %>%
  select("STATE GOVERNMENT: EMPLOYMENT AND PAYROLL DATA", "...2", "...4", "...6") %>%
  slice(15:1992) %>%
  rename(
    full_time = "...4",
    part_time = "...6",
    states = "STATE GOVERNMENT: EMPLOYMENT AND PAYROLL DATA",
    positions = "...2"
  ) %>%
  filter(full_time != 0 ,
    !positions%in% c(
      "Total - All Government Employment Functions",
      "Police Protection Total",
      "Fire Protection Total",
      "Education Total",
      "Education - Elementary and Secondary Total",
      "Education - Higher Education Total"
    )
  ) %>%                     #Also decided to filter out sub totals and 0s in each column
  filter(part_time != 0,
    !positions %in% c(
      "Total - All Government Employment Functions",
      "Police Protection Total",
      "Fire Protection Total",
      "Education Total",
      "Education - Elementary and Secondary Total",
      "Education - Higher Education Total"
    )
  )


  print(payroll)

```

> After cleaning the data, now it's time to draw some inferences.

```{r}

join_salary <- payroll%>%
  group_by(states)%>%
  summarize(mean_salary = mean(n()))
 print(join_salary)
```

> Had trouble with finding the mean because the salaries are being treated as characters not doubles

```{r}
glimpse(payroll)# full_time and part_time salaries are characters


join_salaries <- payroll %>%
  mutate(
    full_time = as.numeric(full_time),
    part_time = as.numeric(part_time),
    total_pay = full_time + part_time
  )%>%
  group_by(states)%>%
  summarize(mean_salary = mean(total_pay))
 head(join_salaries)

glimpse(join_salaries) # now full_time and part_time are doubles

  
  
  
```

> Now it's time to time mean and median of `total_pay.` Also, add these columns together

```{r}
#To include positions we had to add full_time and part_time with payroll dataset
  
complete_pay <- payroll %>%
  mutate(
    full_time = as.numeric(full_time),
    part_time = as.numeric(part_time),
    total_pay = full_time + part_time
  )

 position_calc_pay <- complete_pay %>%
  group_by(positions) %>%
  summarize(mean_pay = mean(total_pay, na.rm = TRUE), median_pay= median(total_pay)) %>%
  arrange(desc(mean_pay))
 head(position_calc_pay)
 
state_calc_pay <- complete_pay%>%
  group_by(states)%>%
  summarize(mean_pay = mean(total_pay, na.rm = TRUE), median_pay= median(total_pay)) %>%
  arrange(desc(mean_pay))
head(state_calc_pay)

```

> From the calculated `mean()`, it appears that California has the highest mean salary out of the all of the states.

## 4.2. GGplot2

As a part of the `tidyverse` package, we will also be utilizing the `ggplot2` to help use visual aid in our analysis.

```{r}
library(tidyverse)
#Scatterplot of 50 States Salary

ggplot(join_salaries, aes(states, mean_salary)) +
  geom_point()+ labs(title= "                                     Means Salaries of AK-NH", x = "States", y = "Mean") +
  coord_cartesian(xlim = c(0, 30)) #
```
![image](https://github.com/rchlrolle/R_final_project/assets/155335768/a8716c5a-e101-49d4-ad65-f6a03c1eaadf)

```{r}
ggplot(join_salaries, aes(states, mean_salary)) +
  geom_point()+ labs(title= "                                     Means Salaries of NH-WY", x = "States", y = "Mean") +
  coord_cartesian(xlim = c(30, 51)) #
```
![image](https://github.com/rchlrolle/R_final_project/assets/155335768/c73e69a1-1b3c-42ed-8077-17d0712405f9)

```{r}
#Boxplot Plots
p<-ggplot(data=complete_pay, mapping = aes(x = states, y = total_pay, color= states)) +
   geom_boxplot(show.legend = FALSE)+
   #California looks the highest
  labs(title= "                                     Means Salaries of Each State", x = "States", y = "Count")
p
```
![image](https://github.com/rchlrolle/R_final_project/assets/155335768/b81dad48-5d0b-4ac2-bbe2-899e48347364)


Since there are so many states, it is difficult for the end-user to see all of the points. There is a feature that we tried in the scatterplot, `coord_cartesian(xlim= c(0,30))`, allowing us to change and manipulate the length. But as shown, we needed at least two or more intervals. For a cleaner look, the `plotly` library was a great addition to our presentation.

> First I assigned the plot a name. Then I called the `ggplotly()`function to convert the ggplot2 to plotly. This feature allows the end-user to interact with the data.

```{r}
library(plotly)
ggplotly(p)

```

## 4.3. Using more Data to Confirm Conclusion

California can be expected to have a highest mean salary because it may have the highest cost of living. Using the data from the `advisorsmith.com` website,"City Cost of Living Index Article", we can confirm this conclusion(Mak).

Full set of data is provided in the Rmarkdown file.

```{r, echo=FALSE}
  
library(tibble)


        var_data <- tribble(
          ~Lat,~Lon,~City, ~Cost_of_Living_Index,
37.08339, -88.60005, 'Paducah, KY', 85.7, 
)%>%separate(City, into= c("City", "states"), sep=",")%>%print()

    
```

```{r}

  var_data%>%
  group_by(states) %>%
  plot_geo(x = ~Lon, y = ~Lat) %>%
  add_markers(size = ~Cost_of_Living_Index, text= ~Cost_of_Living_Index)%>%#marker size is determined by index value
  layout(title = "Cost of Living Index by US City") 
  
```
![image](https://github.com/rchlrolle/R_final_project/assets/155335768/8cbd4503-0149-4a97-a838-33f9276281ba)


```{r}
mean_cost <- var_data%>%
  group_by(states)%>%
  summarize(mean_cost_of_living = mean(Cost_of_Living_Index))%>%
  arrange(desc(mean_cost_of_living))%>%print()

 
```

From this table, we can see that California is the second highest cost of living. This further explains why mean_salary is expected to be so high.

![image](https://github.com/rchlrolle/R_final_project/assets/155335768/a1d85161-8768-4288-94d3-ae74e2553ae3)

```{r}
plot<-ggplot(var_data, aes(y = Cost_of_Living_Index, x = states, color=states)) + 
  geom_boxplot(show.legend = FALSE) +
ggtitle("Cost_of_Living_Index in Each State")
  
library(plotly)
ggplotly(plot)


```
![image](https://github.com/rchlrolle/R_final_project/assets/155335768/6e0d7546-69fc-46a9-9c53-0d97716a0123)

# 5: Statistical Analysis

> In order to confirm that our descriptive statistics has statistical significance, we will need to run tests. The common tests that can be ran in `R` are: t-test, linear regression, chi-squared test, and ANOVA.

We will be running `two-way anova` test without interaction between the variables. This is an appropriate test for our data because we want to know the relationship between the dependent variable (total_pay) and two categorical independent-variables (states and positions). Once we run the anova test, we will want to look at the p-value. If it is under `.05`, then we claim that the state and position group means are different. This indicates, that where the position is located and the title of the job will have an impact on the salary.

```{r}
#Two_Way Anova Testing
sal_aov <- aov(total_pay ~ states+positions, complete_pay)
summary(sal_aov)
```
![image](https://github.com/rchlrolle/R_final_project/assets/155335768/c47ad430-0480-4695-91df-0035b7c7dd69)

```{r}
#Two_Way Anova Testing w/o US

w_o_US_pay <- payroll %>%
  mutate(
    full_time = as.numeric(full_time),
    part_time = as.numeric(part_time),
    total_pay = full_time + part_time
  )%>%
  filter(states != "US")
w_o_US_aov <- aov(total_pay ~ states+positions, w_o_US_pay)
summary(w_o_US_aov)


```
![image](https://github.com/rchlrolle/R_final_project/assets/155335768/558a769b-4f61-4963-92c1-0af9a34722a8)

Both p-values are under .05, which means we can reject the null hypothesis. The states and positions will have an impact on the individuals payroll in the year 2022. Another thing to pay attention to, is the US (sum for all states) was inclusion in the first two_way testing that was ran. The residual, distance from mean, was decreased once the US was removed. This makes sense because there is a lot of variation across the states. Therefore, this variable would silence a states' influence on salary.

# Conclusion

From this tutorial, you can see how dplyr plays an extensive role in data analytics. As shown earlier, it would be difficult to catch under lying problems without using our `glimpse()` function. Additionally, we get a lot of information from our data by grouping our data using the `group_by()` and `summarize` function. Before using any data visualization, we knew that California was going to have one of the highest means in the group. And we discovered later on it was because of the their cost of living. Now to make things more intriguing is that Hawaii was actually the highest cost of living and California came second. That came as a surprise, because it was not even in the top 5 mean salaries. We could have discover some more data to see what jobs are more prevalent and/or lucrative in the state of Hawaii. If we refer back to our ANOVA test, the location and position tend to influence pay.

# Follow-Up Resources

> To dive deeper into the topics mentioned, please refer to these resources:

-   `Plotly` Package:

<http://127.0.0.1:21681/help/library/plotly/html/ggplotly.html>

-   `Dplyr` Package:

<http://127.0.0.1:21681/help/library/dplyr/doc/base.html> <http://127.0.0.1:21681/help/library/dplyr/doc/grouping.html>

-   ANOVA test:

<https://researchmethod.net/anova/>

-   `GGplot2` Package:

<http://127.0.0.1:21681/help/library/ggplot2/doc/ggplot2-in-packages.html>

# Appendix A: References

## Function reference

### Data frame verbs

### Rows

Verbs that principally operate on rows.

`arrange()`: Order rows using column values

`distinct()`: Keep distinct/unique rows

`filter()`: Keep rows that match a condition

`slice()` `slice_head()` `slice_tail()` `slice_min()` `slice_max()` `slice_sample()` Subset rows using their positions

### Columns

Verbs that principally operate on columns.

`glimpse`: Get a glimpse of your data

`mutate()`: Create, modify, and delete columns

`pull()`: Extract a single column

`relocate()`: Change column order

`rename()` `rename_with()`: Rename columns

`select()`: Keep or drop columns using their names and types

`Groups`: Verbs that principally operate on groups of rows.

`count()` `tally()` `add_count()` `add_tally()`: Count the observations in each group

`group_by()` `ungroup()`: Group by one or more variables

`dplyr_by`: Per-operation grouping with

`.by/by` `rowwise()`: Group input by rows

`summarise()` `summarize()`: Summarise each group down to one row

`reframe()`: Transform each group to an arbitrary number of rows

`n()` `cur_group()` `cur_group_id()` `cur_group_rows()` `cur_column()`: Information about the "current" group or variable

### Data frames

Verbs that principally operate on pairs of data frames.

`bind_cols()`: Bind multiple data frames by column

`bind_rows()`: Bind multiple data frames by row

`intersect()` `union()` `union_all()` `setdiff()` `setequal()` `symdiff()`: Set operations

`inner_join()` `left_join()` `right_join()` `full_join()`: Mutating joins

`nest_join()`: Nest join

`semi_join()` `anti_join()`: Filtering joins

`cross_join()`: Cross join

`join_by()`: Join specifications

`rows_insert()` `rows_append()` `rows_update()` `rows_patch()` `rows_upsert()` `rows_delete()`: Manipulate individual rows

### Multiple columns

Pair these functions with `mutate()`, `summarise()`, `filter()`, and `group_by()` to operate on multiple columns simultaneously.

`across()` `if_any()` `if_all()`: Apply a function (or functions) across multiple columns `c_across()`: Combine values from multiple columns `pick()`: Select a subset of columns

### Vector functions

Unlike other dplyr functions, these functions work on individual vectors, not data frames.

`between()`: Detect where values fall in a specified range

`case_match()`: A general vectorised

`switch()` `case_when()`: A general vectorised if-else

`coalesce()`: Find the first non-missing element

`consecutive_id()`: Generate a unique identifier for consecutive combinations

`cumall()` `cumany()` `cummean()`: Cumulativate versions of any, all, and mean

`desc()`: Descending order

`if_else()`: Vectorised if-else

`lag()` `lead()`: Compute lagged or leading values

`n_distinct()`: Count unique combinations

`na_if()`: Convert values to NA

`near()`: Compare two numeric vectors

`nth()` `first()` `last()`: Extract the first, last, or nth value from a vector

`ntile()`: Bucket a numeric vector into n groups

`order_by()`: A helper function for ordering window function output

`percent_rank()` `cume_dist()`: Proportional ranking functions

`recode()` `recode_factor()`: Recode values

`row_number()` `min_rank()` `dense_rank()`: Integer ranking functions

### Built in datasets

`band_members` `band_instruments` `band_instruments2`: Band membership

`starwars`: Starwars characters `storms`: Storm tracks data

### Grouping helpers

This (mostly) experimental family of functions are used to manipulate groups in various ways.

`group_cols()`: Select grouping variables

`group_map()` `group_modify()` `group_walk()`: Apply a function to each group

`group_trim()`: Trim grouping structure

### Superseded

Superseded functions have been replaced by new approaches that we believe to be superior, but we don't want to force you to change until you're ready, so the existing functions will stay around for several years.

`sample_n()` `sample_frac()`: Sample n rows from a table

`top_n()` `top_frac()`: Select top (or bottom) n rows (by value)

`scoped`: Operate on a selection of variables

`all_vars()` `any_vars()`: Apply predicate to all variables

`vars()`: Select variables `with_groups()`: Perform an operation with temporary groups

### Remote tables

`auto_copy()`: Copy tables to same source, if necessary

`compute()` `collect()` `collapse()`: Force computation of a database query

`copy_to()`: Copy a local data frame to a remote src

`ident()`: Flag a character vector as SQL identifiers

`explain()` `show_query()`: Explain details of a tbl

`tbl()` `is.tbl()`: Create a table from a data source

`sql()`: SQL escaping.

# Works Cited

Bureau, US Census. "2022 Census of Governments, Survey of Public Employment & Payroll Datasets & Tables." Census.gov, www.census.gov/data/datasets/2022/econ/apes/2022.html. Accessed 7 Dec. 2023.

Dwi Cahyaningtyas, Rany . "RPubs - R Markdown Themes Guide: Unleash Your Creativity with Captivating Document Styles." Rpubs.com, 28 May 2023, rpubs.com/ranydc/rmarkdown_themes. Accessed 7 Dec. 2023.

Mak, Adrian. "U.S. Cost of Living Index by City: Downloadable Data -- AdvisorSmith." Advisorsmith.com, 2021, advisorsmith.com/data/coli/.

Sievert, Carson. Interactive Web-Based Data Visualization with R, Plotly, and Shiny. Chapman and Hall/CRC, 2020, plotly-r.com.

Wickham, Hadley. Ggplot2: Elegant Graphics for Data Analysis. Springer-Verlag New York, 2016, ggplot2.tidyverse.org.

Wickham, Hadley , et al. Dplyr: A Grammar of Data Manipulation. 2023, CRAN.R-project.org/package=dplyr.

<Https://Www.databentobox.com/2019/11/01/Dplyr-With-String/Featured.png>

<https://dplyr.tidyverse.org/reference/index.html#vector-functions>
