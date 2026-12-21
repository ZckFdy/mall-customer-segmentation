# Segmentasi pelanggan mal dengan K-Means

[Notebook analisis pelanggan](Mall_customer.ipynb)

Dua pelanggan dengan pendapatan serupa bisa memiliki pola belanja yang berbeda. Proyek ini memetakan pelanggan berdasarkan pendapatan tahunan dan skor belanja untuk melihat kelompok yang terbentuk.

## Cara membaca hasil

| Elemen grafik | Arti |
| --- | --- |
| Sumbu horizontal | Pendapatan tahunan dalam ribuan dolar |
| Sumbu vertikal | Skor belanja pada skala 1–100 |
| Warna titik | Kelompok pelanggan hasil K-Means |
| Tanda X merah | Pusat setiap kelompok |

Notebook mengeksplorasi usia, jenis kelamin dan pendapatan. Model akhir memakai dua fitur, yaitu `Annual Income (k$)` dan `Spending Score (1-100)`, dengan **empat kelompok** dan `random_state=0`.

## Menjalankan analisis

Buka notebook di Jupyter atau Colab dengan koneksi internet. Sel pemuatan data membaca CSV dari repositori Dicoding. Jalankan sel secara berurutan untuk melihat distribusi pelanggan, grafik *elbow*, posisi pusat kelompok dan ringkasan tiap kelompok.

Nomor kelompok hanya berfungsi sebagai identitas. Bandingkan posisi pusat kelompok untuk menemukan pelanggan dengan pendapatan serupa tetapi skor belanja berbeda. Data ini belum menjelaskan alasan di balik perbedaan tersebut.
