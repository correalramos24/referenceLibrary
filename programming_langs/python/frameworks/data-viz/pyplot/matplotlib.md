# pyplot - matplotlib

- [Introduction](#introduction)
- [Installation](#installation)
- [Main concepts](#main-concepts)
- [Plot costumization](#plot-costumization)
  - [Multiple plots - Small multiples](#multiple-plots---small-multiples)
  - [Plotting time series data](#plotting-time-series-data)
  - [twinx - Share x axis](#twinx---share-x-axis)
  - [Annotations](#annotations)
- [Statical plotting](#statical-plotting)
  - [Categorical visualization: bar and stacked bar charts](#categorical-visualization-bar-and-stacked-bar-charts)
  - [Histograms](#histograms)
  - [error bars and boxplots](#error-bars-and-boxplots)
  - [Quantitative visualization: scatter plots](#quantitative-visualization-scatter-plots)
- [Share visualizations](#share-visualizations)

## Introduction

Matplotlib is the most widely used plotting library in Python. `pyplot` is its
high-level module: a set of functions to create figures, draw data on them and
show or save the result.

Official webpage: https://matplotlib.org/
Official gallery: https://matplotlib.org/gallery


## Installation
pyplot is inside the matplotlib package, it can be installed via:

* `pip install matplotlib` 
* `uv add matplotlib`

## Main concepts
* Figure: the whole canvas, which contains one or more plots
* Axes: a single plot inside the figure (data, labels, title, ticks...)
* Axis: the x or y axis of an Axes (scale and ticks)

![Parts of a Matplotlib figure](pyplot_figure_axes.png)



There are two ways of using it:

* Implicit (pyplot): `plt.plot(...)` acts on the current figure. Handy for quick plots
* Explicit (object-oriented): `fig, ax = plt.subplots()` and then call methods on `ax`. Recommended for anything more complex, and the one used in this document

## Plot costumization

pyplot allows the user to modify each of the parts of the plot, such as:

* Show data-points : marker "o", "v", etc...
* Change color :  data colors "red", "green", etc...
* Change linestyle :   "--", "None", etc...
* Axes and figure labels : ax.set_xlabel("") , ax.set_ylabel(""), ax.set_title("")
* Change axis tick params: ax.tick_params('x|y', colors="...")
* rotate tick labels: ax.set_xticklabels(x_indexes_list, rotation=90)

### Multiple plots - Small multiples
To use several plots (and avoid too much data in one plot)

fig, ax = plt.subplots(num_rows, num_columns, [sharey=True])

> Then ax is a numpy array with a concrete shape, despite only one dimension is used.

### Plotting time series data
Instruct pandas to set the index and set the proper timeseries type. 

pyplot will take the type and plot accordingly.

### twinx - Share x axis

`ax.twinx()` creates a second Axes that shares the x axis, with its own y axis on the
right side. Useful to compare two variables with different units or scales.

````python
ax2 = ax.twinx()
ax2.plot(months, rain, color="blue", linestyle="--", label="Rain")
ax2.set_ylabel("Rain (mm)", color="blue")
ax2.tick_params("y", colors="blue")

plt.show()
````

* Use the same color for each line, its label and its ticks, to know which y axis to read
* `ax.twiny()` does the opposite: shares the y axis and adds a second x axis

> The two scales are independent, so the point where the lines cross has no meaning. If it is confusing, use small multiples with `sharex=True`.

### Annotations

`ax.annotate()` adds a text to the plot, optionally with an arrow pointing to a data-point.

````python
ax.annotate("Max value",
            xy=(3, 9),          # Point to annotate
            xytext=(4, 8),      # Text position
            arrowprops={"arrowstyle": "->", "color": "gray"})
````

## Statical plotting

### Categorical visualization: bar and stacked bar charts
Show the values for a variable across categories.

````python
ax.bar(indexes, values) # x and y
ax.bar("category 1", value for cat 1) # x and y
ax.bar(indexes, values, bottom=)
ax.bar(indexes, values, bottom=, labels="")
ax.legend() call
````

### Histograms
Show the entire distribution of a variable. The input is a sequence or an array of data.
````python
ax.hist(data) # 10 bins by default
ax.hist(bins=) #bins | list of bins
ax.hist(histtype="step") #solid bars by default
````
### error bars and boxplots
Both show how spread the data is. Error bars show a value (usually the mean) and its uncertainty, boxplots show the distribution of a variable.
````python
ax.errorbar(x, means, yerr=stds, fmt="o", capsize=5)
ax.bar(sports, means, yerr=stds, capsize=5)

ax.boxplot([data_1, data_2], tick_labels=["A", "B"]) # One box per dataset
````

### Quantitative visualization: scatter plots
Compare different variables across observations.
ax.scatter(x_values, y_values)
ax.scatter(x_values, y_values, c="third value")

## Visualization styles and sharing

### Figure style
The setting of the style will update multiple elements of the whole figure.

plt.style.use("ggplot") #or bmh, seaborn-colorblind, tableau-colorblind10, etc...

> Use colorblind-friendly options!

### Export plots

Figures can be saved as a file, using `fig.savefig("filename.png")`.

> The extension provided in the filename
will be used for the exporting the plot (jpg (+quality), svg, png (+dpi))

Setting the size of a figure via `fig.set_size_inches([width, height])` can be used to set the figure aspect ratio.