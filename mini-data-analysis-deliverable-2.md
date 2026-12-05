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
library(moderndive)
library(here)
library(readr)
#--- Add any other packages below this line ---#
music <- read_csv("dat/RollingStone500.csv")
glimpse(music)
```

    Rows: 691
    Columns: 26
    $ `Sort Name`                             <chr> "Sinatra, Frank", "Diddley, Bo…
    $ `Clean Name`                            <chr> "Frank Sinatra", "Bo Diddley",…
    $ Album                                   <chr> "In the Wee Small Hours", "Bo …
    $ `2003 Rank Old`                         <dbl> 101, 212, 56, 302, 50, NA, NA,…
    $ `2003 Rank`                             <dbl> 100, 214, 55, 306, 50, NA, NA,…
    $ `2012 Rank`                             <dbl> 101, 216, 56, 308, 50, NA, 451…
    $ `2020 Rank`                             <dbl> 282, 455, 332, NA, 227, 32, 33…
    $ `2020-2003 Differential`                <dbl> -182, -241, -277, -195, -177, …
    $ `Release Year`                          <dbl> 1955, 1955, 1956, 1956, 1957, …
    $ `Album Genre`                           <chr> "Big Band/Jazz", "Rock n' Roll…
    $ `Album Type`                            <chr> "Studio", "Studio", "Studio", …
    $ `Wks on Billboard`                      <chr> "14", "-", "100", "?", "5", "8…
    $ `Peak Billboard Position`               <dbl> 2, 201, 1, 2, 13, 1, 2, 201, 3…
    $ `Spotify Popularity`                    <chr> "48", "50", "58", "62", "64", …
    $ `Spotify URI`                           <chr> "spotify:album:3GmwKB1tgPZgXeR…
    $ `Chartmetric Link`                      <chr> "https://app.chartmetric.com/a…
    $ `Artist Member Count`                   <chr> "1", "1", "1", "1", "1", "1", …
    $ `Artist Gender`                         <chr> "Male", "Male", "Male", "Male"…
    $ `Artist Birth Year Sum`                 <chr> "1915", "1928", "1935", "1915"…
    $ `Debut Album Release Year`              <chr> "1946", "1955", "1956", "1946"…
    $ `Avg. Age at Top 500 Album`             <chr> "40", "27", "21", "41", "25", …
    $ `Years Between Debut and Top 500 Album` <chr> "9", "0", "0", "10", "0", "13"…
    $ `Album ID`                              <chr> "3GmwKB1tgPZgXeRJZSm9WX", "1cb…
    $ `Album ID Quoted`                       <chr> "\"3GmwKB1tgPZgXeRJZSm9WX\",",…
    $ ...25                                   <chr> NA, NA, NA, NA, NA, NA, NA, NA…
    $ ...26                                   <chr> NA, NA, NA, NA, NA, NA, NA, NA…

# Task 1: Your Research Questions

### 1.1: Write Research Questions (1 point)

First, write out the two research questions you defined in Milestone 1.
If you’d like to refine them, you can do so here and just write the new
question. This will guide your work through Milestone 2:

<!-------------------------- Start your work below ---------------------------->

Q1 (Primary): Does Spotify popularity average for men exceed women? Does
popularity correspond at all to gender?

Q2 (Secondary): Does the artist(s) average age they released their album
correspond to Spotify popularity?

<!----------------------------------------------------------------------------->

# Task 2: Summarizing Your Data

### 2.1: Summarize Over Levels of a Categorical Variable **(8 points)**

Use your `tidyverse` knowledge to create one table that calculates mean
of one numeric variable for each of the levels of another categorical
variable (for example, the mean age of each class in the titanic data).

Show the outputted table.

<!-------------------------- Start your work below ---------------------------->

``` r
music_means <- music |>
  rename(gender = `Artist Gender`, 
         pop = `Spotify Popularity`) |>
  mutate(pop = as.numeric(pop, na.rm = TRUE)) |>
  select(gender, pop) |>
  filter(gender == "Male" | gender == "Female") |>
group_by(gender) |>
  summarize(pop_mean = mean(pop, na.rm = TRUE))
```

    Warning: There was 1 warning in `mutate()`.
    ℹ In argument: `pop = as.numeric(pop, na.rm = TRUE)`.
    Caused by warning:
    ! NAs introduced by coercion

``` r
music_means
```

    # A tibble: 2 × 2
      gender pop_mean
      <chr>     <dbl>
    1 Female     58.1
    2 Male       55.8

Female artists mean popularity rank is 58 and male artists is 55.8.
Therefore female have the higher mean popularity!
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

Does Spotify popularity average for men exceed women? Does popularity
correspond at all to gender?
<!-------------------------- Start your work below ---------------------------->

``` r
#part1
music_male <- music |>
    rename(gender = `Artist Gender`, 
         pop = `Spotify Popularity`,
         year = `Release Year`) |>
  mutate(pop = as.numeric(pop, na.rm = TRUE)) |>
  select(gender, pop, year) |>
  filter(gender == "Male")
```

    Warning: There was 1 warning in `mutate()`.
    ℹ In argument: `pop = as.numeric(pop, na.rm = TRUE)`.
    Caused by warning:
    ! NAs introduced by coercion

``` r
music_male |>
  ggplot(aes(pop)) +
  geom_histogram(bins=20) +
  labs(title = "Male Spotify Popularity",
       x="Popularity rank", 
       y= "Count")
```

    Warning: Removed 25 rows containing non-finite outside the scale range
    (`stat_bin()`).

![](mini-data-analysis-deliverable-2_files/figure-commonmark/unnamed-chunk-3-1.png)

``` r
#part2
music_clean <- music |>
  rename(gender = `Artist Gender`,
         pop = `Spotify Popularity`,
         year = `Release Year`) |>
  mutate(pop = as.numeric(pop)) |>
  select(gender, pop, year) |>
  filter(gender == "Male" | gender == "Female")
```

    Warning: There was 1 warning in `mutate()`.
    ℹ In argument: `pop = as.numeric(pop)`.
    Caused by warning:
    ! NAs introduced by coercion

``` r
music_clean |>
  ggplot(aes(x = gender)) +
  geom_bar() +
  labs(title = "Number of Albums for Male vs Femal Artists",
       x = "Artist gender",
       y = "Number of albums")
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

**Primary Question:** Does Spotify popularity average for men exceed
women? Does popularity correspond at all to gender?

Task: G4. Create 3 histograms, with each histogram having different
sized bins. Pick the “best” one and explain why it is the best.

``` r
# Plot 1
#Histogram 1
music_male |>
  ggplot(aes(pop)) +
  geom_histogram(bins=10) +
  labs(title = "Male Spotify Popularity",
       x="Popularity score",
       y= "Numnber of artists with 'x' score")
```

    Warning: Removed 25 rows containing non-finite outside the scale range
    (`stat_bin()`).

![](mini-data-analysis-deliverable-2_files/figure-commonmark/unnamed-chunk-4-1.png)

``` r
#Histogram 2
music_male |>
  ggplot(aes(pop)) +
  geom_histogram(bins=30) +
  labs(title = "Male Spotify Popularity",
       x="Popularity score",
       y= "Numnber of artists with 'x' score")
```

    Warning: Removed 25 rows containing non-finite outside the scale range
    (`stat_bin()`).

![](mini-data-analysis-deliverable-2_files/figure-commonmark/unnamed-chunk-4-2.png)

``` r
#Histogram 3
music_male |>
  ggplot(aes(pop)) +
  geom_histogram(bins=80) +
  labs(title = "Male Spotify Popularity",
       x="Popularity score",
       y= "Numnber of artists with 'x' score")
```

    Warning: Removed 25 rows containing non-finite outside the scale range
    (`stat_bin()`).

![](mini-data-analysis-deliverable-2_files/figure-commonmark/unnamed-chunk-4-3.png)

Discussion: I created 3 histograms with 3 different amount of bins– 10,
30, and 80 bins. Looking at the histogram with 10 bins, it appears that
most male albums sit in the middle scale on popularity, around 40 to 75
pretty consistently with the most albums having around 55 on the
popularity scale. However, looking at the bin size of 30, we see that
the consistency is not the case at all. Popularity of 40 to 75
fluctuations a lot more. Albums are spread out and jump around and have
the most count sitting at 45 and 55. 80 bins is too specific and is not
helpful for our need of a general range of men popularity in order to
compare it to popularity of women. So I think 30 bins is the best option
here.

**Secondary Question:** Does the artist(s) average age they released
their album correspond to Spotify popularity?

Task: G2. Make a graph where it makes sense to customize the alpha
transparency.

``` r
# Plot 2
music_age_pop <- music |>
    rename(pop = `Spotify Popularity`,
         year = `Release Year`,
         ave_age = `Avg. Age at Top 500 Album`) |>
  mutate(pop = as.numeric(pop, na.rm = TRUE),
         ave_age = as.numeric(ave_age, na.rm = TRUE)) |>
  select(pop, year, ave_age) 
```

    Warning: There were 2 warnings in `mutate()`.
    The first warning was:
    ℹ In argument: `pop = as.numeric(pop, na.rm = TRUE)`.
    Caused by warning:
    ! NAs introduced by coercion
    ℹ Run `dplyr::last_dplyr_warnings()` to see the 1 remaining warning.

``` r
music_age_pop |>
  ggplot(aes(x=ave_age, y=pop)) +
  geom_point(alpha = 0.5) +
  labs(title = "Age of Artists who Released Album vs Popularity",
       x = "Ave age of artists who released album",
       y = "Popularity rank")
```

    Warning: Removed 38 rows containing missing values or values outside the scale range
    (`geom_point()`).

![](mini-data-analysis-deliverable-2_files/figure-commonmark/unnamed-chunk-5-1.png)

Discussion: From the graph, there is a large group of artists of ages 25
to early 30’s that released their albums and were significantly more
popular than those of an older age. Artists who released from ages 50 to
80 sit around 25 to 50 in popularity, however, it is interesting that
none from that age group reached less than 25 in popularity unlike many
young artists. Side note–I also thought it was interesting how the
majority of artists who released are around 30 years old.

<!----------------------------------------------------------------------------->

### 3.2: Fit a Model **(3 points)**

Fit a linear model or run a hypothesis test that provides insight on
this variable with respect to the research question. Store the model
object as a variable, and print its output to screen.

Does the artist(s) average age they released their album correspond to
Spotify popularity?
<!-------------------------- Start your work below ---------------------------->

``` r
model1 <- lm(pop ~ ave_age, data = music_age_pop)
model1
```

    Call:
    lm(formula = pop ~ ave_age, data = music_age_pop)

    Coefficients:
    (Intercept)      ave_age  
        65.6502      -0.3379  

<!----------------------------------------------------------------------------->

### 3.3: Investigate Your Model (3 points)

Produce something relevant from your fitted model: either predictions on
Y, or a single value like a regression coefficient or a p-value.

- Be sure to indicate in writing what you chose to produce.
- Your code should either output a tibble (in which case you should
  indicate the column that contains the thing you’re looking for), or
  the thing you’re looking for itself.
- Obtain your results using the `moderndive` package we have used in
  class.

<!-------------------------- Start your work below ---------------------------->

``` r
get_regression_table(model1)
```

    # A tibble: 2 × 7
      term      estimate std_error statistic p_value lower_ci upper_ci
      <chr>        <dbl>     <dbl>     <dbl>   <dbl>    <dbl>    <dbl>
    1 intercept   65.6       2.08      31.6        0   61.6     69.7  
    2 ave_age     -0.338     0.069     -4.91       0   -0.473   -0.203

Looking at the estimate column: Interpreting the reference coeff and
slope: When the ave_age is 0 then the popularity is 65.650 (reference
intercept). Every year added to age subtracts 0.3379 (slope) from the
popularity.

<!----------------------------------------------------------------------------->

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
write_csv(music_means, here("output", "music_means.csv"))
music <- read_csv(here("dat", "RollingStone500.csv"))
```

    New names:
    Rows: 691 Columns: 26
    ── Column specification
    ──────────────────────────────────────────────────────── Delimiter: "," chr
    (19): Sort Name, Clean Name, Album, Album Genre, Album Type, Wks on Bill... dbl
    (7): 2003 Rank Old, 2003 Rank, 2012 Rank, 2020 Rank, 2020-2003 Differen...
    ℹ Use `spec()` to retrieve the full column specification for this data. ℹ
    Specify the column types or set `show_col_types = FALSE` to quiet this message.
    • `` -> `...25`
    • `` -> `...26`

<!----------------------------------------------------------------------------->

### 4.2 Input Using `here()` (3 points)

Write your model object from Task 3.2 to an R binary file (an RDS), and
load it again. Be sure to save the binary file in your `output` folder.
Use the functions `saveRDS()` and `readRDS()`.

- The same robustness and reproducibility criteria as in 4.1 apply here.

<!-------------------------- Start your work below ---------------------------->

``` r
saveRDS(model1, here("output", "model1.rds"))

readRDS(here("output", "model1.rds"))
```

    Call:
    lm(formula = pop ~ ave_age, data = music_age_pop)

    Coefficients:
    (Intercept)      ave_age  
        65.6502      -0.3379  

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

### 5.4 Generative AI Disclosure **(3 points)**

In this course, Generative AI can be used in the following ways:

- to clarify concepts discussed in class

- as an “advanced search engine” (i.e., searching error codes)

- debugging code that students wrote and attempted to debug on their own

Generative AI **CANNOT** be used to generate text or code (including
comments) from scratch.

Any use of Generative AI must be disclosed.

**To disclose your use, please copy and paste the following template
into the README of your GitHub Repository and fill out the relevant
details** \[in square brackets\]. BE SPECIFIC. Saying you used it to
debug your code is not enough. Explicitly describe where you got stuck

Here is an example of a specific, explicit debug:

> “I had the error `attempt to apply non-function` after running my
> code. I used Claude to help me identify that this error was due to me
> attempting to multiply two numbers together without the use of a `*`,
> i.e. `(2)(3)` instead of `2*3`.”

``` markdown

## Generative AI Statement 

Generative AI (through [LIST MODELS USED, i.e. ChatGPT, CoPilot)] was used to 
help me complete  this assignment in the following ways. 

1. [Describe here]

2. [Describe here]

...

I affirm that Generative AI was not used to generate text, code, or comments for 
my assessments. 
```

If you did not use Generative AI, please include the following in your
README:

``` markdown

## Generative AI Statement 

Generative AI was not used in any way throughout this assignment.
```

Assessments suspected of having AI-generated text and/or code, or
assignments where the Generative AI use was not disclosed, will be
flagged and temporarily assigned a grade of zero. Students will be
required to meet with the instructor to receive a grade.

### 5.5 Output **(4 points)**

All output on GitHub is readable, recent and relevant:

- All `.qmd` files have been rendered to their output `.md` files.
- All rendered `.md` files are viewable without errors on Github.
  Examples of errors: Missing plots, “Sorry about that, but we can’t
  show files that are this big right now” messages, error messages from
  broken R code
- All of these output files are up-to-date – that is, they haven’t
  fallen behind after the source (`.qmd`) files have been updated.
- There should be no relic output files. For example, if you were
  rendering a `.qmd` to `.html`, but then changed the output to be only
  a markdown file, then the `.html` file is a relic and should be
  deleted.

# Step 4: Submission

### 4.1: Tag a Release **(1 point)**

To submit this milestone, tag a release on GitHub and submit the link to
Canvas.
