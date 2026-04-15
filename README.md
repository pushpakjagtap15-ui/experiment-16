Basics Charts and Visual Encoding

 Student Details
Name: Pushpak J

PRN: 25070123148

Branch: F.Y. Electronics & Telecommunication (2025–29)

Batch: A1

Subject: Exploratory Data Analysis with Python

 Objective
To understand the basics of chart creation and visual encoding using Python libraries.
The experiment demonstrates how to represent tabular data visually and interpret relationships between variables.

 Tools & Libraries Used
pandas → DataFrame creation and handling

numpy → Numerical operations

matplotlib.pyplot → Plotting charts

seaborn → Advanced visualization support

 Dataset
A custom dataset of fruits with attributes:

Fruit	Price	Calories	Weight	Nutritional Rating	Protein
Apple	1500	13000	10	3.0	1.2
Banana	600	50000	50	3.5	0.4
Mango	4000	20070	20	4.6	4.1
Orange	2000	6000	60	2.0	0.9
Grapes	700	40020	80	4.0	–

 Visualization
Chart Type: Line Chart

X‑Axis: Nutritional Rating

Y‑Axis: Calories

Marker: Square ('s')

Title: Nutritional Rating vs Calories

This chart helps in analyzing how calorie content varies with nutritional rating across different fruits.

 Code Summary
python
# Import libraries
import pandas as pd
import seaborn as sns
import matplotlib.pyplot as plt
import numpy as np

# Create dataset
Fruits = {...}
df = pd.DataFrame(Fruits)

# Line Chart
plt.plot(df['NutritionalRating'], df['Calories'], marker='s')
plt.title("Nutritional Rating Vs Calories")
plt.xlabel("Nutritional Rating")
plt.ylabel("Calories")
plt.show()
📈 Output & Interpretation
The line chart shows a non-linear relationship between nutritional rating and calories.

Fruits like Banana and Grapes have high calories despite moderate nutritional ratings.

Mango balances high nutritional rating with moderate calories.

Such visualization aids in comparative analysis and decision-making in exploratory data analysis.

✅ Conclusion
This experiment successfully demonstrates:

How to encode categorical and numerical data into a visual chart.

The importance of visual encoding in identifying trends and anomalies.

Practical application of Python libraries for data visualization
