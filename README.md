# Food Delivery Order Segmentation using K-Prototypes Clustering

## 📌 Project Overview

Project ini bertujuan untuk melakukan **segmentasi order pengiriman makanan** berdasarkan karakteristik transaksi, perilaku pengiriman, dan atribut operasional menggunakan metode **K-Prototypes Clustering**.

Karena dataset terdiri dari kombinasi **numerical features** dan **categorical features**, algoritma **K-Prototypes** dipilih karena mampu menangani kedua tipe data secara bersamaan.

Hasil clustering digunakan untuk mengidentifikasi pola order sehingga dapat membantu pengambilan keputusan bisnis seperti:

- Optimasi delivery strategy
- Segmentasi pelanggan/order
- Monitoring performa operasional
- Pricing & promotion targeting

---

## 📂 Dataset

Dataset yang digunakan:

**Talabat Enhanced Orders Dataset**

Dataset berisi informasi terkait:

- Order detail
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

Dataset diunduh menggunakan `gdown` dari Google Drive.

```python
gdown.download(url, output)
```

---

### 2. Data Understanding

Tahapan eksplorasi awal:

- Dataset shape
- Data types
- Unique values
- Missing values
- Duplicate checking

---

### 3. Exploratory Data Analysis (EDA)

Analisis visual meliputi:

- Histogram distribusi numerical features
- Boxplot outlier detection
- Countplot categorical features
- Scatterplot hubungan antar variabel:
  - Distance vs Duration
  - Price vs Duration
- Delivery duration comparison:
  - berdasarkan traffic level
  - berdasarkan driver vehicle

---

### 4. Data Preprocessing

Kolom yang tidak relevan dihapus:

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

Beberapa fitur baru dibuat untuk meningkatkan kualitas clustering.

### Time Period Classification

`Order_Time` dikonversi menjadi kategori waktu:

- Morning
- Afternoon
- Evening
- Night
- Late Night

---

### Delivery Speed

```python
Delivery_Speed = Delivery_Distance_km / Delivery_Duration_Minutes
```

---

### Late Delivery Indicator

Order dikategorikan:

- `Normal`
- `Late`

Berdasarkan kuartil ke-3 (`Q3`) dari `Delivery_Duration_Minutes`.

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

Numerical features dinormalisasi menggunakan:

```python
StandardScaler()
```

---

### 8. Determine Optimal Number of Clusters

Menggunakan **Elbow Method** pada rentang:

```python
k = 2 sampai 6
```

Visualisasi cost digunakan untuk menentukan jumlah cluster optimal.

---

### 9. K-Prototypes Clustering

Model final:

```python
KPrototypes(
    n_clusters=4,
    init="Cao",
    random_state=42
)
```

---

## 📊 Clustering Results

Terbentuk **4 cluster utama**:

| Cluster | Label |
|---------|-------|
| 0 | Low Value Short Distance Delivery |
| 1 | High Value Efficient Delivery |
| 2 | High Value High Duration Delivery |
| 3 | Long Distance Efficient Delivery |

---

## 📈 Visualization

Visualisasi hasil clustering:

### Scatter Plot

- Delivery Distance vs Delivery Duration
- Total Price vs Delivery Duration
- Quantity vs Total Price

---

### PCA Visualization

Reduksi dimensi menggunakan:

```python
PCA(n_components=2)
```

Untuk melihat separasi cluster.

---

### Cluster Profiling

Analisis profil cluster:

- Mean numerical features
- Order status distribution
- Late delivery proportion
- Delivery speed comparison

---

### Heatmap Cluster Profile

Visualisasi karakteristik numerik tiap cluster.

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

Install dependency:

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
Source Code Kelompok 3 Progress.ipynb
```

---

## 💡 Business Insights

Contoh insight yang dapat diperoleh:

- Identifikasi order bernilai tinggi dengan delivery efisien
- Menemukan cluster order dengan risiko keterlambatan tinggi
- Menyesuaikan alokasi driver berdasarkan tipe order
- Menentukan strategi promosi untuk segmen tertentu
- Optimasi SLA delivery berdasarkan pola cluster

---

## 📌 Methodology Summary

```text
Data Collection
→ Data Understanding
→ EDA
→ Data Cleaning
→ Feature Engineering
→ Feature Selection
→ Scaling
→ Elbow Method
→ K-Prototypes Clustering
→ Cluster Profiling
→ Business Interpretation
```

---

## 👥 Authors

Kevin Febrian Widhiarta, Mohammad Tyas Subianto, Daris Ikhwana Khoir Suhaya

---

## License

This project is for educational purposes.
