# Tugas 3: Mencoba Modul yang Mengimplementasikan K-Means Clustering

## Identitas

Nama: Nazwa Yulianti Munjana
NIM: 1237050023
Kelas: Pembelajaran Mesin Kelas D

---

## Deskripsi Project

Project ini dibuat untuk mencoba implementasi **K-Means Clustering** menggunakan dataset **GPS Trajectories**. Dataset yang digunakan adalah `go_track_tracks.csv`, yaitu data perjalanan atau trajectory yang berasal dari aplikasi Android Go!Track.

Pada project ini, data akan diproses untuk melakukan clustering berdasarkan pola data perjalanan. Proses yang dilakukan meliputi:

1. Import library
2. Load dataset
3. Melihat informasi dataset
4. Menghapus kolom yang tidak digunakan
5. Menentukan variabel yang akan diklusterkan
6. Visualisasi persebaran data
7. Mengubah data frame menjadi array
8. Normalisasi data menggunakan Min-Max Scaling
9. Membuat model K-Means Clustering
10. Menambahkan hasil cluster ke dataset
11. Membuat report hasil clustering
12. Visualisasi hasil clustering

---

## Dataset

Dataset yang digunakan:

```text
go_track_tracks.csv
```

Dataset ini memiliki beberapa kolom, seperti:

| Kolom | Keterangan |
|---|---|
| `id` | ID data perjalanan |
| `id_android` | ID pengguna/perangkat Android |
| `speed` | Kecepatan perjalanan |
| `time` | Waktu perjalanan |
| `distance` | Jarak perjalanan |
| `rating` | Rating perjalanan |
| `rating_bus` | Rating terkait bus |
| `rating_weather` | Rating kondisi cuaca |
| `car_or_bus` | Label kendaraan |
| `linha` | Kolom tambahan yang tidak digunakan dalam clustering |

Pada praktikum ini, kolom `linha` dihapus karena tidak digunakan dalam proses clustering.

---

## Struktur File

Struktur file yang disarankan:

```text
project-kmeans/
├── README.md
├── Tugas_3_KMeans_Clustering_Format_Kosong.ipynb
└── go_track_tracks.csv
```

Jika menggunakan Google Colab, pastikan file `go_track_tracks.csv` sudah di-upload ke environment Colab.

---

## Cara Menjalankan di Google Colab

### 1. Upload Notebook

Upload file notebook:

```text
Tugas_3_KMeans_Clustering_Format_Kosong.ipynb
```

ke Google Colab.

### 2. Upload Dataset

Upload file dataset:

```text
go_track_tracks.csv
```

ke Google Colab melalui panel **Files** di sebelah kiri.

### 3. Cek Lokasi File

Jika terjadi error seperti berikut:

```text
FileNotFoundError: [Errno 2] No such file or directory: 'go_track_tracks.csv'
```

artinya file CSV belum berada di lokasi yang sama dengan notebook atau path file belum sesuai.

Gunakan kode berikut untuk mengecek lokasi kerja saat ini:

```python
import os

print("Current working directory:")
print(os.getcwd())

print("\nIsi folder saat ini:")
print(os.listdir())
```

Biasanya di Google Colab, lokasi kerja default adalah:

```text
/content
```

Jika file berada di `/content`, maka gunakan:

```python
baca = pd.read_csv("/content/go_track_tracks.csv")
```

Jika file berada di root `/`, maka gunakan:

```python
baca = pd.read_csv("/go_track_tracks.csv")
```

---

## Cara Menjalankan di Local

Jika menjalankan project secara lokal, pastikan Python sudah terinstall.

### 1. Buat Virtual Environment

Untuk Mac/Linux:

```bash
python -m venv venv
source venv/bin/activate
```

Untuk Windows:

```bash
python -m venv venv
venv\Scripts\activate
```

### 2. Install Library

Install library yang dibutuhkan:

```bash
pip install pandas numpy seaborn matplotlib scikit-learn
```

### 3. Jalankan Notebook

Buka notebook menggunakan Jupyter Notebook atau VS Code:

```bash
jupyter notebook
```

Lalu buka file:

```text
Tugas_3_KMeans_Clustering_Format_Kosong.ipynb
```

Pastikan file `go_track_tracks.csv` berada di folder yang sama dengan notebook.

---

## Library yang Digunakan

Library yang digunakan pada project ini:

```python
import pandas as pd
import numpy as np
import seaborn as sns
import matplotlib.pyplot as plt
from sklearn.cluster import KMeans
from sklearn.preprocessing import MinMaxScaler
```

Penjelasan singkat:

| Library | Fungsi |
|---|---|
| `pandas` | Membaca dan mengolah dataset |
| `numpy` | Mengubah data menjadi array |
| `seaborn` | Membantu visualisasi data |
| `matplotlib` | Membuat grafik atau plot |
| `KMeans` | Membuat model clustering |
| `MinMaxScaler` | Melakukan normalisasi data |

---

## Tahapan Program

### 1. Import Library

Tahap pertama adalah melakukan import library yang dibutuhkan.

```python
import pandas as pd
import numpy as np
import seaborn as sns
import matplotlib.pyplot as plt
from sklearn.cluster import KMeans
from sklearn.preprocessing import MinMaxScaler
```

---

### 2. Load Dataset

Dataset dibaca menggunakan `pandas`.

```python
baca = pd.read_csv("go_track_tracks.csv")
baca.head()
```

Jika menggunakan Google Colab dan file berada di folder `/content`, gunakan:

```python
baca = pd.read_csv("/content/go_track_tracks.csv")
baca.head()
```

---

### 3. Melihat Informasi Dataset

Informasi dataset dapat dilihat menggunakan:

```python
baca.info()
```

Kode ini digunakan untuk melihat jumlah data, nama kolom, tipe data, dan jumlah data non-null.

---

### 4. Menghapus Kolom yang Tidak Digunakan

Kolom `linha` dihapus karena tidak digunakan dalam proses clustering.

```python
baca = baca.drop(["linha"], axis=1)
baca.head()
```

Agar tidak error jika kolom `linha` tidak tersedia, dapat menggunakan:

```python
if "linha" in baca.columns:
    baca = baca.drop(["linha"], axis=1)

baca.head()
```

---

### 5. Menentukan Variabel yang Akan Diklustering

Variabel yang digunakan dalam clustering adalah `distance` dan `speed`.

```python
baca_x = baca[["distance", "speed"]]
baca_x.head()
```

Variabel tersebut dipilih karena dapat menunjukkan pola perjalanan berdasarkan jarak dan kecepatan.

---

### 6. Visualisasi Persebaran Data

Visualisasi awal dilakukan untuk melihat sebaran data.

```python
plt.scatter(baca.distance, baca.speed, s=10, c="red", marker="o", alpha=0.5)
plt.xlabel("Distance")
plt.ylabel("Speed")
plt.title("Persebaran Data Distance vs Speed")
plt.show()
```

---

### 7. Mengubah Data Frame Menjadi Array

Data diubah menjadi array agar dapat diproses oleh model K-Means.

```python
x_array = np.array(baca_x)
print(x_array)
```

---

### 8. Normalisasi Data

Normalisasi dilakukan menggunakan metode **Min-Max Scaling**.

```python
scaler = MinMaxScaler()
x_scaled = scaler.fit_transform(x_array)
x_scaled
```

Normalisasi penting dilakukan agar perbedaan skala antar fitur tidak terlalu memengaruhi hasil clustering.

---

### 9. Membuat Model K-Means Clustering

Model K-Means dibuat dengan jumlah cluster sebanyak 3.

```python
kmeans = KMeans(n_clusters=3, random_state=42, n_init=10)
kmeans.fit(x_scaled)
```

Catatan penting:

```python
kmeans.fit(x_scaled)
```

lebih disarankan dibandingkan:

```python
kmeans.fit(baca)
```

karena model sebaiknya dilatih menggunakan fitur yang sudah dipilih dan dinormalisasi.

---

### 10. Menampilkan Label Cluster

Label cluster dapat ditampilkan dengan:

```python
print(kmeans.labels_)
```

Kemudian label cluster ditambahkan ke dataframe.

```python
baca["kluster"] = kmeans.labels_
baca.head()
```

---

### 11. Membuat Report Hasil Clustering

Karena K-Means adalah metode **unsupervised learning**, maka metrik seperti accuracy, precision, recall, dan F1-score tidak digunakan secara langsung.

Evaluasi yang digunakan:

```python
from sklearn.metrics import silhouette_score

sil_score = silhouette_score(x_scaled, kmeans.labels_)
print(f"Silhouette Score : {sil_score:.4f}")
print(f"Inertia          : {kmeans.inertia_:.4f}")
```

Keterangan:

| Metrik | Keterangan |
|---|---|
| `Silhouette Score` | Mengukur seberapa baik data berada dalam cluster yang tepat |
| `Inertia` | Mengukur total jarak data terhadap centroid cluster |

---

### 12. Visualisasi Hasil Clustering

Visualisasi hasil clustering dilakukan menggunakan scatter plot.

```python
centroids = scaler.inverse_transform(kmeans.cluster_centers_)

plt.figure(figsize=(8, 6))

plt.scatter(
    baca["distance"],
    baca["speed"],
    c=baca["kluster"],
    cmap="viridis"
)

plt.scatter(
    centroids[:, 0],
    centroids[:, 1],
    s=200,
    c="red",
    marker="X",
    label="Centroid"
)

plt.xlabel("Distance")
plt.ylabel("Speed")
plt.title("K-Means Clustering")
plt.legend()
plt.show()
```

---

## Catatan Error yang Sering Terjadi

### FileNotFoundError

Error:

```text
FileNotFoundError: [Errno 2] No such file or directory: 'go_track_tracks.csv'
```

Penyebab:

- File `go_track_tracks.csv` belum di-upload.
- File berada di lokasi yang berbeda.
- Nama file salah.
- Path file pada `pd.read_csv()` belum sesuai.

Solusi:

```python
import os

for root, dirs, files in os.walk("/"):
    if "go_track_tracks.csv" in files:
        print(os.path.join(root, "go_track_tracks.csv"))
```

Setelah lokasi file ditemukan, gunakan path tersebut pada `pd.read_csv()`.

Contoh:

```python
baca = pd.read_csv("/content/go_track_tracks.csv")
```

---

## Kesimpulan

Berdasarkan percobaan ini, algoritma **K-Means Clustering** dapat digunakan untuk mengelompokkan data perjalanan berdasarkan fitur tertentu, seperti `distance` dan `speed`.

Tahapan utama yang dilakukan adalah load data, preprocessing, normalisasi, pembuatan model K-Means, evaluasi clustering, dan visualisasi hasil cluster.

Karena K-Means termasuk metode **unsupervised learning**, maka hasil cluster bukan merupakan label kelas asli, melainkan hasil pengelompokan otomatis berdasarkan kemiripan pola data.
