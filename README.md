
# Matplotlib – Subplots and Histogram

## Project Overview
This project demonstrates how to create multiple types of charts using Python's Matplotlib library. It covers creating multiple charts in a single figure using `subplot()` and visualizing data distributions using a histogram.

## Technologies Used
- Python
- Matplotlib

## Concepts Covered

### 1. Subplots
The `plt.subplot()` function allows you to display multiple charts in a single figure.

Syntax:
```python
plt.subplot(rows, columns, index)
```

This example creates a 2 × 2 grid containing four different charts.

**Charts included:**

| Subplot | Chart Type | Function |
|---|---|---|
| G1 | Line Chart | `plt.plot()` |
| G2 | Scatter Plot | `plt.scatter()` |
| G3 | Bar Chart | `plt.bar()` |
| G4 | Pie Chart | `plt.pie()` |

Other functions used:
- `plt.figure(figsize=(5,5))` – Sets the figure size.
- `plt.suptitle()` – Adds a main heading.
- `plt.title()` – Adds individual chart titles.
- `plt.tight_layout()` – Adjusts spacing between charts.
- `plt.show()` – Displays the figure.

### 2. Histogram
A histogram represents the frequency distribution of numerical data.

The example uses `plt.hist()` to create a horizontal histogram.

**Parameters used:**

| Parameter | Purpose |
|---|---|
| `bins=10` | Divides data into 10 intervals. |
| `rwidth=0.8` | Controls the relative width of the bars. |
| `color="darkred"` | Sets the bar color. |
| `histtype="stepfilled"` | Creates filled histogram bars with outlined edges. |
| `orientation="horizontal"` | Displays the histogram horizontally. |
| `zorder=5` | Controls the drawing order. |
| `align="right"` | Aligns bars to the right side of their bins. |

## Learning Outcomes
After completing this practice, I learned how to:

- Create multiple charts in a single figure.
- Use `subplot()` to arrange charts in rows and columns.
- Create line, scatter, bar and pie charts.
- Customize chart titles and figure sizes.
- Create horizontal histograms.
- Customize histogram appearance using different parameters.

## Conclusion
This practice helped me understand how to create and customize different visualizations using Matplotlib in Python. These concepts are useful for data analysis and data visualization.
