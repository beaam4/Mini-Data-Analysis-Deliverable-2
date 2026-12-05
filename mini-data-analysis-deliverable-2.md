# Mini Data-Analysis: Deliverable 2


Total points available: 61

# Task 0: Setup

Begin by loading your data and the tidyverse package below:

**0.1: Load Packages**

Typically, R Packages are loaded in at the very beginning of the
analysis. If you later want to use other packages, please come back and
add them here:

``` r
library(tidyverse)
library(diversedata)
library(here)



#--- Add any other packages below this line ---#
#install.packages("pak")
library(pak)
library(dplyr)
library(infer)
library(moderndive)
```

# Task 1: Your Research Questions

### 1.1: Write Research Questions (1 point)

First, write out the two research questions you defined in Milestone 1.
If you’d like to refine them, you can do so here and just write the new
question. This will guide your work through Milestone 2:

<!-------------------------- Start your work below ---------------------------->

Q1 (Primary): Is there a relationship between flirts with partner and
age?

Q2 (Secondary): Does it differ by income?

<!----------------------------------------------------------------------------->

# Task 2: Summarizing Your Data

### 2.1: Summarize Over Levels of a Categorical Variable **(8 points)**

Use your `tidyverse` knowledge to create one table that calculates mean
of one numeric variable for each of the levels of another categorical
variable (for example, the mean age of each class in the titanic data).

Show the outputted table.

<!-------------------------- Start your work below ---------------------------->

``` r
df_dating <- read_csv("https://diverse-data-hub.github.io/data/clean/hcmst.csv")
```

    Rows: 1328 Columns: 21
    ── Column specification ────────────────────────────────────────────────────────
    Delimiter: ","
    chr (18): subject_education, subject_sex, subject_ethnicity, subject_income_...
    dbl  (3): subject_age, relationship_duration, children

    ℹ Use `spec()` to retrieve the full column specification for this data.
    ℹ Specify the column types or set `show_col_types = FALSE` to quiet this message.

``` r
dating_summary <- df_dating |>
  drop_na(subject_age, flirts_with_partner) |>
  group_by(flirts_with_partner) |>
  summarise(
    mean_age = mean(subject_age),
    n = n()
  )

dating_summary
```

    # A tibble: 6 × 3
      flirts_with_partner    mean_age     n
      <chr>                     <dbl> <int>
    1 1_to_3_times_a_month       52.5    92
    2 a_few_times_a_week         48.3   208
    3 every_day                  51.9   116
    4 less_than_once_a_month     54.9   197
    5 never                      60.6   622
    6 once_a_week                48.8    73

<!----------------------------------------------------------------------------->

### 2.2: Plot Distributions (8 points)

- **2.2.1** Use `ggplot` to plot the distribution of one of the numeric
  variables in your tidied data set.

- **2.2.2** Use `ggplot` to create a visualization showing the relative
  proportions of each category/level for one of categorical variable in
  your tidied data set.

Clearly label the variable that is being plotted in each plot. Make sure
the output is as clear as possible, provide an English title along with
readable x and y column names

<!-------------------------- Start your work below ---------------------------->

``` r
df_dating |>
  drop_na(subject_age) |>
  ggplot(aes(x = subject_age)) +
  geom_histogram(binwidth = 5) +
  labs(title = "distribution of age",
       x = "age",
       y = "count")
```

![](mini-data-analysis-deliverable-2_files/figure-commonmark/unnamed-chunk-3-1.png)

``` r
df_dating |>
  drop_na(subject_income_category) |>
  count(subject_income_category) |>
  mutate(proportion = n / sum(n)) |>
  ggplot(aes(x = reorder(subject_income_category, proportion),
             y = proportion)) +
  geom_col() +
  coord_flip() +
  labs(title = "distribution of income",
       x = "income",
       y = "proportion")
```

![](mini-data-analysis-deliverable-2_files/figure-commonmark/unnamed-chunk-3-2.png)

<!----------------------------------------------------------------------------->

# Task 3: Exploring Relationships

### 3.1: Visualize Relationships **(12 points)**

Now, for *each* of your research questions, choose one Graphing Task.
Discuss the results (does this help answer your research question, or
point toward more things to further explore?).

Ensure that the output of each operation is printed!

Also make sure that you’re using `dplyr` and `ggplot2` rather than base
R. Outside of this project, you may find that you prefer using base R
functions for certain tasks, and that’s just fine! But part of this
project is for you to practice the tools we learned in class, which is
dplyr and ggplot2.

**Graphing Tasks:**

- G1. Create a graph of your choosing, make one of the axes logarithmic,
  and format the axes labels so that they are easier to read but still
  say what is being measured (log-scaled).

- G2. Make a graph where it makes sense to customize the alpha
  transparency.

- G3. Create a graph that has at least two geom\_\* layers.

- G4. Create 3 histograms, with each histogram having different sized
  bins. Pick the “best” one and explain why it is the best.

- G5: Create a graph where you map the colour of a line/point/plot to
  the level of categorical variable, using a colourblind-friendly
  palette

- G6: Create a plot that involves facets (sub-panels)

All of your plots should follow the guidelines presented in class with
clear axis labels, titles, etc.

<!------------------------- Start your work below ----------------------------->

**Primary Question:** Is there a relationship between flirts with
partner and age?

Task:

``` r
df_dating |>
  drop_na(subject_age, flirts_with_partner) |>
  ggplot(aes(x = flirts_with_partner, y = subject_age)) +
  geom_boxplot() +
  geom_jitter(alpha = 0.1) +
  coord_flip() +
  labs(title = "age and flirting",
       x = "flirting frequency",
       y = "age")
```

![](mini-data-analysis-deliverable-2_files/figure-commonmark/unnamed-chunk-4-1.png)

Discussion: There appears to be a relationship between age and flirting
frequency. Respondents who never flirt with their partners tend to be
older than those who flirt more frequently. However, there is still
considerable overlap between the age distributions, so further analysis
would be necessary to determine whether this relationship is
statistically significant.

Does this relationship differ by income?

Task:

``` r
df_dating |>
  drop_na(subject_age, flirts_with_partner) |>
  filter(subject_income_category %in% c("20k_25k", "50k_60k", "100k_125k")) |>
  ggplot(aes(x = flirts_with_partner, y = subject_age)) +
  geom_boxplot() +
  facet_wrap(~ subject_income_category, ncol = 1) +
  coord_flip() +
  labs(title = "age and flirting by income",
       x = "flirting frequency",
       y = "age") 
```

![](mini-data-analysis-deliverable-2_files/figure-commonmark/unnamed-chunk-5-1.png)

Discussion:

I couldn’t select all of the categories to facet without making the
graph difficult to read, so I decided to only select three income
categories. In this chart, we can see that people who never flirt with
their partners generally tend to be older across all three income
groups. While there are some differences between the income groups,
there does not appear to be a clear pattern suggesting that income
changes the relationship between age and flirting frequency. Further
analysis would be needed to determine this.

<!----------------------------------------------------------------------------->

### 3.2: Fit a Model **(3 points)**

Fit a linear model or run a hypothesis test that provides insight on
this variable with respect to the research question. Store the model
object as a variable, and print its output to screen.

<!-------------------------- Start your work below ---------------------------->

``` r
dating_test <- df_dating |>
  drop_na(subject_age, flirts_with_partner) |>
  filter(flirts_with_partner %in% c("never", "every_day"))


obs_diff <- dating_test |>
  specify(subject_age ~ flirts_with_partner) |>
  calculate(stat = "diff in means",
            order = c("never", "every_day"))

obs_diff
```

    Response: subject_age (numeric)
    Explanatory: flirts_with_partner (factor)
    # A tibble: 1 × 1
       stat
      <dbl>
    1  8.76

``` r
set.seed(67)

null_distribution <- dating_test |>
  specify(subject_age ~ flirts_with_partner) |>
  hypothesize(null = "independence") |>
  generate(reps = 1000, type = "permute") |>
  calculate(stat = "diff in means",
            order = c("never", "every_day"))

null_distribution
```

    Response: subject_age (numeric)
    Explanatory: flirts_with_partner (factor)
    Nul...
    # A tibble: 1,000 × 2
       replicate   stat
           <int>  <dbl>
     1         1 -1.58 
     2         2  0.447
     3         3 -0.576
     4         4  1.85 
     5         5  0.559
     6         6  0.457
     7         7 -0.924
     8         8 -0.658
     9         9  2.67 
    10        10  1.62 
    # ℹ 990 more rows

``` r
visualize(null_distribution) +
  shade_p_value(obs_stat = obs_diff, direction = "both")
```

![](mini-data-analysis-deliverable-2_files/figure-commonmark/unnamed-chunk-6-1.png)

``` r
null_distribution |>
  get_p_value(obs_stat = obs_diff, direction = "both")
```

    Warning: Please be cautious in reporting a p-value of 0. This result is an approximation
    based on the number of `reps` chosen in the `generate()` step.
    ℹ See `get_p_value()` (`?infer::get_p_value()`) for more information.

    # A tibble: 1 × 1
      p_value
        <dbl>
    1       0

<!----------------------------------------------------------------------------->

Since my dataset consists mostly of categorical variables, I decided to
conduct a hypothesis test instead of fitting a linear regression model.
I compared the mean age of respondents who never flirt with their
partners to those who flirt every day. The observed difference in mean
age was approximately 8.76 years. After running 1,000 simulations, none
produced a difference as extreme as the observed statistic, resulting in
an estimated p-value of zero. Therefore, I rejected the null hypothesis
and concluded that there is statistically significant evidence of a
relationship between age and flirting frequency for these two groups.

### 3.3: Investigate Your Model (3 points)

Produce something relevant from your fitted model: either predictions on
Y, or a single value like a regression coefficient or a p-value.

- Be sure to indicate in writing what you chose to produce.
- Your code should either output a tibble (in which case you should
  indicate the column that contains the thing you’re looking for), or
  the thing you’re looking for itself.
- Obtain your results using the `moderndive` package we have used in
  class.

\<————————– Start your work below

``` r
bootstrap_distribution <- dating_test |>
  specify(subject_age ~ flirts_with_partner) |>
  generate(reps = 1000, type = "bootstrap") |>
  calculate(stat = "diff in means",
            order = c("never", "every_day"))


confidence_interval <- bootstrap_distribution |>
  get_confidence_interval(level = 0.95)

confidence_interval
```

    # A tibble: 1 × 2
      lower_ci upper_ci
         <dbl>    <dbl>
    1     5.79     11.6

``` r
visualize(bootstrap_distribution) +
  shade_confidence_interval(endpoints = confidence_interval)
```

![](mini-data-analysis-deliverable-2_files/figure-commonmark/unnamed-chunk-7-1.png)

—————————-\>

<!-----------------------------------------------------------------
I chose to use bootstrapping to construct a 95% confidence interval for the difference in mean age between respondents who never flirt with their partners and those who flirt every day. Based on the results, I am 95% confident that respondents who never flirt are, on average, between 5.79 and 11.55 years older than those who flirt every day. Since the confidence interval does not contain zero, this further supports the conclusion from my hypothesis test in section 3.2.
&#10;------------>

# Task 4: Reading and writing data

Get set up for this exercise by making a folder called `output` in the
top level of your project folder / repository. You’ll be saving things
there.

### 4.1 Output Using `here()` (3 points)

Take a summary table that you made from Task 2.1, and write it as a csv
file in your `output` folder. Use the `here::here()` function.

- **Robustness criteria**: You should be able to move your Mini Project
  repository / project folder to some other location on your computer,
  or move this very `.qmd` file to another location within your project
  repository / folder, and your code should still work.
- **Reproducibility criteria**: You should be able to delete the csv
  file, and remake it simply by rendering this `.qmd` file.

<!-------------------------- Start your work below ---------------------------->

``` r
dir.create(here("output"), showWarnings = FALSE)

write_csv(dating_summary, here("output", "dating_summary.csv"))
```

<!----------------------------------------------------------------------------->

### 4.2 Input Using `here()` (3 points)

Write your model object from Task 3.2 to an R binary file (an RDS), and
load it again. Be sure to save the binary file in your `output` folder.
Use the functions `saveRDS()` and `readRDS()`.

- The same robustness and reproducibility criteria as in 4.1 apply here.

<!-------------------------- Start your work below ---------------------------->

``` r
saveRDS(null_distribution, here("output", "null_distribution.rds"))

null_distribution_loaded <- readRDS(here("output", "null_distribution.rds"))

null_distribution_loaded
```

    Response: subject_age (numeric)
    Explanatory: flirts_with_partner (factor)
    Nul...
    # A tibble: 1,000 × 2
       replicate   stat
           <int>  <dbl>
     1         1 -1.58 
     2         2  0.447
     3         3 -0.576
     4         4  1.85 
     5         5  0.559
     6         6  0.457
     7         7 -0.924
     8         8 -0.658
     9         9  2.67 
    10        10  1.62 
    # ℹ 990 more rows

<!----------------------------------------------------------------------------->

# Task 5: Tidy Your Submission Overall

Check over your document and GitHub repository for the following:

### 5.1: Coherence **(2 points)**

The document should read sensibly from top to bottom, with no major
continuity errors. An example of a major continuity error is having a
data set listed for Task 3 that is not part of one of the data sets
listed in Task 1.

### 5.2: Error-free code **(2 points)**

For full marks, all code in the document should run without error and be
completely reproducible.

### 5.3 README **(6 points)**

There should be a file named `README.md` at the top level of your
repository. Its contents should automatically appear when you visit the
repository on GitHub.

Minimum contents of the README file:

- In a sentence or two, explains what this repository is, so that
  future-you or someone else stumbling on your repository can be
  oriented to the repository.
- List the files/folders contained in the repository
- In a sentence or two, briefly explains how to engage with the
  repository. You can assume the person reading knows the material from
  CSI 2300. Basically, if a visitor to your repository wants to explore
  your project, what should they know? How can they reproduce your
  report?
