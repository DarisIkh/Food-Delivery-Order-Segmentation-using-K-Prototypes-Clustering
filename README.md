# Food Delivery Order Segmentation using K-Prototypes Clustering

## 📌 Project Overview

This project aims to segment food delivery orders based on transaction characteristics, delivery behavior, and operational attributes using the K-Prototypes Clustering method.

Because the dataset consists of a combination of numeric and categorical features, the K-Prototypes algorithm was chosen because it can handle both data types simultaneously.

Clustering results are used to identify order patterns to aid business decision-making, such as:

- Delivery strategy optimization
- Customer/order segmentation
- Operational performance monitoring
- Pricing & promotion targeting

---

## 📂 Dataset

Dataset used:

**Talabat Enhanced Orders Dataset**

Dataset contains information related to:

- Order details
- Customer & restaurant location
- Driver information
- Payment method
- Delivery performance
- Order status

### Main Features

#### Numerical Features
- `Quantity`
- `Total_Price`
- `Delivery_Distance_km`
- `Delivery_Duration_Minutes`

#### Categorical Features
- `City`
- `Payment_Method`
- `Driver_Vehicle`
- `Traffic_Level`
- `Driver_Availability`
- `Item_Name`
- `Order_Status`

---

## ⚙️ Workflow

### 1. Data Acquisition

The dataset is downloaded using `gdown` from Google Drive.

```python
gdown.download(url, output)
```

---

### 2. Data Understanding

Initial exploration stages:

- Dataset shape
- Data types
- Unique values
- Missing values
- Duplicate checking

---

### 3. Exploratory Data Analysis (EDA)

Visual analysis includes:

- Histogram of numerical feature distribution
- Boxplot of outlier detection
- Countplot of categorical features
- Scatterplot of relationships between variables:
- Distance vs. Duration
- Price vs. Duration
- Delivery duration comparison:
- based on traffic level
- based on driver vehicle

---

### 4. Data Preprocessing

Irrelevant columns Deleted:

```text
Order_ID
User_ID
Restaurant_ID
Driver_ID
Restaurant_Lat
Restaurant_Lon
Customer_Lat
Customer_Lon
Driver_Lat
Driver_Lon
Delivery_Time
```

---

### 5. Feature Engineering

Several new features have been created to improve clustering quality.

### Time Period Classification

`Order_Time` is converted into time categories:

- Morning
- Afternoon
- Evening
- Night
- Late Night

---

### Delivery Speed

```python
Delivery_Speed ​​= Delivery_Distance_km / Delivery_Duration_Minutes
```

---

### Late Delivery Indicator

Orders are categorized:

- `Normal`
- `Late`

Based on the 3rd quartile (`Q3`) of `Delivery_Duration_Minutes`.

---

### 6. Feature Selection for Clustering

#### Numerical Variables

- Quantity
- Total_Price
- Delivery_Distance_km
- Delivery_Duration_Minutes

#### Categorical Variables

- City
- Payment_Method
- Driver_Vehicle
- Traffic_Level
- Driver_Availability
- Item_Name
- Time_Period

---

### 7. Data Transformation

Numerical features are normalized using:

```python
StandardScaler()
```

---

### 8. Determine the Optimal Number of Clusters

Using the **Elbow Method** in the range:

```python
k = 2 to 10
```

Cost visualization is used to determine the optimal number of clusters.

---

### 9. K-Prototypes Clustering

Final model:

```python
KPrototypes( 
n_clusters=4, 
init="Cao", 
random_state=42
)
```

---

## 📊 Clustering Results

**4 main clusters** were formed:

| Clusters | Labels |
|--------|-------|
| 0 | Low Value Short Distance Delivery |
| 1 | High Value Efficient Delivery |
| 2 | High Value High Duration Delivery |
| 3 | Long Distance Efficient Delivery |

---

## 📈 Visualization

Visualization of clustering results:

### Scatter Plot

- Delivery Distance vs. Delivery Duration
- Total Price vs. Delivery Duration
- Quantity vs. Total Price

---

### PCA Visualization

Dimension reduction using:

```python
PCA(n_components=2)
```

To see cluster separation.

---

### Cluster Profiling

Cluster profile analysis:

- Mean numerical features
- Order status distribution
- Late delivery proportion
- Delivery speed comparison

---

### Heatmap Cluster Profile

Visualization of the numerical characteristics of each cluster.

---

## 🛠️ Libraries Used

```text
pandas
numpy
matplotlib
seaborn
scikit-learn
kmodes
gdown
```

Install dependencies:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn kmodes gdown
```

---

## 🚀 How to Run

### Clone repository

```bash
git clone https://github.com/yourusername/food-delivery-clustering.git
cd food-delivery-clustering
```

---

### Install dependencies

```bash
pip install -r requirements.txt
```

---

### Run notebook

```bash
jupyter notebook
```

Open:

```text
Source Group Code 3 Progress.ipynb
```

---

## 💡 Business Insights

Examples of insights that can be gained:

- Identify high-value orders with efficient delivery
- Identify order clusters with a high risk of delay
- Adjust driver allocation based on order type
- Determine promotional strategies for specific segments
- Optimize delivery SLAs
- 
