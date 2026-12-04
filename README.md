# Asteroid Analysis

## About the project

In this project I explored a dataset of around 958,000 asteroids to understand how they are spread across classes, how many of them come close to Earth, how many are potentially hazardous and how big they are. I also looked at how the size of an asteroid relates to its absolute magnitude (H). The whole analysis was done in Python in a Kaggle notebook.

## Dataset

The dataset has 958,524 rows and 45 columns. It includes the name and ID of each asteroid, its class, NEO and PHA flags, absolute magnitude (H), diameter, albedo and orbit details like eccentricity, inclination and MOID.

The data comes from the NASA JPL Small Body Database and was shared on Kaggle by Mir Sakhawat Hossain. The file is around 450 MB so it is too big for GitHub, but you can download it here:

https://www.kaggle.com/datasets/sakhawat18/asteroid-dataset

## Requirements

* Python 3
* Jupyter Notebook or a Kaggle notebook
* The libraries listed below

To install the libraries:

```
pip install pandas numpy matplotlib seaborn
```

## Tools and technologies

Python (Pandas, NumPy, Matplotlib, Seaborn) in a Kaggle notebook.

## Process

First I checked the shape, data types and missing values before changing anything. There were no exact duplicates. I dropped prefix because it is almost empty and equinox because it is J2000 for every row. Then I removed extra spaces from the text columns, converted the rest to numbers and made proper date columns from epoch_cal and tp_cal.

Next I turned impossible values into missing values (like negative diameters or albedo above 1), wrapped the angles so they stay between 0 and 360, and removed 4 objects with hyperbolic orbits (e >= 1) because they are not normal asteroids.

For missing values:

* moid was filled using moid_ld, since they are the same distance in different units
* Missing PHA labels were filled using the PHA rule (NEO, moid <= 0.05 au and H <= 22). I checked the rule first and it matched 99.99% of the known labels
* H was filled with the median of each class
* Diameter and albedo were not filled because about 86% of them are missing, and filling them would give wrong results

After cleaning I counted asteroids by class, NEO and PHA, looked at diameter statistics and the median diameter of each class, and checked the correlation between diameter and H. I used bar charts, a histogram, a box plot and a scatter plot. For the size charts I used a log scale because the diameters go from a few metres to almost 1,000 km.

## Insights

* Most asteroids are in the Main Belt, 855,954 of them are MBA
* Only 22,895 asteroids are NEOs, which is about 2.4% of the data
* 2,067 asteroids are PHAs, roughly 9% of the NEOs
* Diameter is only known for 136,209 asteroids. Most of them are between 2.8 and 5.8 km and the median is 3.97 km
* The biggest asteroid is Ceres at 939.4 km
* Size changes a lot by class. TNOs (median 45.3 km) are much bigger than near Earth classes like ATE (median 0.37 km), probably because small asteroids are only spotted when they come close to Earth
* Diameter and H have a strong negative relationship. The normal correlation is only -0.57 but on a log scale it is almost a straight line

## Recommendations

* PHAs are only 2,067 asteroids but they are the ones that matter most, so their orbits should be tracked closely
* The 127 asteroids with unknown PHA status need better orbit data first
* Diameter is known for only about 14% of asteroids, so more size measurements are needed, especially for NEOs
* H can be used as a rough size estimate when diameter is missing

## Future improvements

* I would like to estimate the missing diameters from H and albedo instead of leaving them empty
* Using the log of diameter for the correlation would probably show how strong the link with H really is
* Next I want to look at the orbits of the PHAs to see what makes them different
* Maybe try a simple model to predict if an asteroid is a PHA

## How to run

1. Download the dataset from Kaggle or add it to a Kaggle notebook
2. Open the notebook and change the file path in the first cell if needed
3. Run all cells

The cleaned data is saved as asteroid_cleaned.csv.

## Author

**Manisha Mali**

LinkedIn: https://www.linkedin.com/in/manisha-mali-970b44129/
