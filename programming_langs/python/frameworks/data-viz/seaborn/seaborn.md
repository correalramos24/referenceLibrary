# Seaborn

## Introduction
Build on the top of matplotlib.
Easy & quick to use for data viz (mainly in pandas data structures)

Widely use in data analysis workflows (explore data and generate plots to communicate results).

Official webpage: https://seaborn.pydata.org/

## Installation & usage
pyplot is inside the seaborn package, it can be installed via:

* `pip install seaborn` 
* `uv add seaborn`

````python
import seaborn as sns
import matplotlib.pyplot as plt
````
## Plots
All the plots functions in sns share attributes for data source (`data=`) and
x and y axis data sources (`x="data_source_key` and `y="data_source_key`).

> It is important that the pandas dataFrame is tidy (i.e. 1 row per observation)!

### Plot three variables and subgrouping
Using the `hue` argument we can add information of a third variable to the data represented from the x and y values. On the same way, using `size` and `style` will provide additional information to the plot based on a third variable.

> With `hue_order=[]` and `palette={}` the user can customize the plot.

Using `col=key` and `row=key` arguments is it possible to do subgrouping on `relplot` and `catplot`. The values 
should be a key in the dataframe. This will instruct Seaborn to generate one subplot for each value.

This additional arguments will tune the array generation:
* {row|col}_wrap=int : set the max number of columns or rows
* {row|col}_order=[] : set the order of the columns

### Relational plots
Check trend of two quantitative variables.

> Scatter plots represent independant observation while line plots show the trend of the same think.

Using `sns.relplot(kind="scatter|line",...)` we can generate different kind of plots with subploting capabilities.

Using `hue`, `size`, `style` and `alpha` arguments, we can tune the plot to add additional information.

> Scatter and line plots can be generated using `sns.scatterpot()` and `sns.lineplot` without the subplot capabilities.

Line plots show aggregated/error data (if multiple data per point is available) via mean operation. Using the argument `estimator='mean'` and `errorbar=('ci', 95)` the user can tune this behaviour:
* Disable errorbar: `errorbar=None`
* Change estimator: Add a custom function from numpy (i.e. `median`)


### Categorical data plots
Distribution of a quantitative variable within categories defined by a categorical variable. There are different plots for different categorical analysis.

> By convention categorical variables are placed in the x-axis.

Using `sns.catplot(kind="box|point|bar|count", ...)` we can generate different kind of plots with subploting capabilities.

> Box, point, bar and count plots can be generated using `sns.boxplot()`, `sns.pointplot()`, `sns.barplot()` and `sns.countplot()` without the subplot capabilities.

Since the order of the categorical variables in the plot is important, using `order=[]` we can assign the order.

#### Box plots
Show the distribution of a quantitative variable (median, quartiles and outliers) for each category.

* `showfliers=False`: hide the outliers
* `whis=(low, high)`: set the whiskers to the given percentiles, e.g. `(5, 95)` or `(0, 100)` for min/max. The default, `whis=1.5`, extends them up to 1.5 × IQR

#### Point plots
Show the mean of a quantitative variable for each category, with error bars for the 95% confidence interval of the mean. The points are joined by lines, which makes it easy to compare changes across categories.

> The x-axis often holds time-like values (e.g. year or month), but they are treated as categories. For a continuous x-axis use a line plot.

* `linestyle="none"`: remove the lines joining the points
* `capsize=0.2`: add caps to the error bars
* `errorbar=None`: remove the error bars
* `estimator="median"`: use the median instead of the mean (more robust to outliers)

## Styles
Improve readability and help guide the audience.

* `sns.set_style("name")`: background and axes. Presets: `white`, `dark`, `whitegrid`, `darkgrid`, `ticks`
* `sns.set_palette("name")`: colors of the main elements
  * Diverging palettes: `RdBu`, `PRGn` (add `_r` to reverse them)
  * Sequential palettes: `Blues`, `rocket`
  * Custom palettes: pass a list of colors, e.g. `["#39A7D0", "#36ADA4"]`
* `sns.set_context("name")`: scale of the plot elements and labels. From smallest to largest: `paper`, `notebook`, `talk`, `poster`

Titles and labels make the plot easier to understand. Subplots return a `FacetGrid` and single plots an `AxesSubplot`:

* `g.figure.suptitle("Title", y=1.03)`: add a title to a `FacetGrid`
* `g.set_title("Title", y=1.03)`: add a title to an `AxesSubplot`
* `g.set(xlabel="", ylabel="")`: set the axis labels
* `plt.xticks(rotation=90)`: rotate the tick labels

