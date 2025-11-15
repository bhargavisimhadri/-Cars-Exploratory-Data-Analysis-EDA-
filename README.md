# 🚗 **Cars Exploratory Data Analysis (EDA)**

This project performs an in-depth Exploratory Data Analysis on a car dataset to understand patterns that influence **car pricing**, **performance**, and **market behavior**.
The analysis includes data cleaning, feature engineering, statistical exploration, and visual insights.

---

## 📌 **Project Objectives**

* Clean and preprocess the dataset
* Analyze car attributes and distributions
* Identify key factors impacting car price
* Visualize patterns using Python plotting libraries
* Generate actionable insights for used-car marketplaces

---

## 📂 **Dataset Description**

The dataset includes information such as:

* **Brand**
* **Model**
* **Year**
* **Fuel Type**
* **Transmission**
* **Engine Size**
* **Horsepower (HP)**
* **Mileage (km driven)**
* **Price**

> *(Add your dataset file link or upload it under the `/data` folder in your repo.)*

---

## 🛠️ **Technologies & Libraries Used**

* **Python 3.x**
* **Pandas**
* **NumPy**
* **Matplotlib**
* **Seaborn**
* **Jupyter Notebook**

---

## 🔧 **Data Cleaning & Preparation**

Steps performed:

* Removed missing values & duplicates
* Treated outliers using IQR and visual checks
* Converted data types (e.g., year to int)
* Created new features:

  * `car_age = current_year - year`
  * `price_per_hp = price / horsepower`

---

## 📊 **Exploratory Data Analysis**

### **Univariate Analysis**

* Price distribution
* Mileage distribution
* Brand-wise counts
* Fuel type frequency

### **Bivariate / Multivariate Analysis**

* Price vs horsepower
* Price vs engine size
* Price vs mileage
* Correlation heatmap
* Brand-wise price comparison
* Transmission/fuel type vs price

---

## 🔍 **Key Insights**

* **Horsepower and engine size have strong positive correlations with car price.**
* **Car age significantly decreases resale value.**
* **Diesel cars generally show higher prices than petrol cars.**
* **Higher mileage is associated with lower resale value.**
* **Premium brands show wider price variations.**

---

## 📈 **Visualizations Included**

* Histograms
* Boxplots
* Scatterplots
* Heatmaps
* Pair plots
* Brand comparison charts

All visualizations are available in the notebook.

---

## 📁 **Project Structure**

```
📦 car-eda
 ┣ 📂 data
 ┃ ┗ cars.csv
 ┣ 📂 notebooks
 ┃ ┗ cars_eda.ipynb
 ┣ 📂 images
 ┃ ┗ *.png (optional visualization exports)
 ┗ README.md
```

---

## 🚀 **How to Run the Project**

```bash
git clone <your-repo-link>
cd car-eda
jupyter notebook
```

Open `notebooks/cars_eda.ipynb` and run all cells.

---

## 🤝 **Contributing**

Contributions, issues, and suggestions are welcome!
Feel free to open a pull request or raise an issue.

---

## ⭐ **Support**

If you like this project, consider **starring** the repository!
