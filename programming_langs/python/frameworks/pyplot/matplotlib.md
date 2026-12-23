# pyplot - matplotlib

- [Introduction](#introduction)
- [Installation](#installation)
- [Main concepts](#main-concepts)
- [Plot costumization](#plot-costumization)
  - [Multiple plots - Small multiples](#multiple-plots---small-multiples)
  - [Plotting time series data](#plotting-time-series-data)
  - [twinx - Share x axis](#twinx---share-x-axis)
  - [Annotations](#annotations)

## Introduction

Matplotlib is the most widely used plotting library in Python. `pyplot` is its
high-level module: a set of functions to create figures, draw data on them and
show or save the result.

Official webpage: https://matplotlib.org/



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
import matplotlib.pyplot as plt

months = [1, 2, 3, 4, 5, 6]
temperature = [8, 10, 14, 18, 23, 28]
rain = [60, 48, 52, 40, 30, 12]

fig, ax = plt.subplots()
ax.plot(months, temperature, color="red", label="Temperature")
ax.set_xlabel("Month")
ax.set_ylabel("Temperature (ºC)", color="red")
ax.tick_params("y", colors="red")

ax2 = ax.twinx()
ax2.plot(months, rain, color="blue", linestyle="--", label="Rain")
ax2.set_ylabel("Rain (mm)", color="blue")
ax2.tick_params("y", colors="blue")

# Each Axes has its own legend, so merge both into a single one:
lines = ax.get_lines() + ax2.get_lines()
ax.legend(lines, [line.get_label() for line in lines], loc="upper center")

plt.show()
````

* Use the same color for each line, its label and its ticks, to know which y axis to read
* `ax.twiny()` does the opposite: shares the y axis and adds a second x axis

> The two scales are independent, so the point where the lines cross has no meaning. If it is confusing, use small multiples with `sharex=True`.

### Annotations

`ax.annotate()` adds a text to the plot, optionally with an arrow pointing to a data-point.

````python
import matplotlib.pyplot as plt

x_values = [1, 2, 3, 4, 5]
y_values = [2, 3, 9, 4, 3]

fig, ax = plt.subplots()
ax.plot(x_values, y_values, marker="o")

ax.annotate("Max value",
            xy=(3, 9),          # Point to annotate
            xytext=(4, 8),      # Text position
            arrowprops={"arrowstyle": "->", "color": "gray"})

plt.show()
````

