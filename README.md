# ADS_4_RB_2026
Tugas Besar ADS Kelompok 4 Kelas RB 2026

# Identifikasi Komponen Evaluasi Determinan Nilai Akhir Mahasiswa ADS

Tugas Besar Analisis Data Statistika (ADS): analisis korelasi Pearson dan pemodelan Regresi Linear Berganda menggunakan bahasa R untuk mengidentifikasi komponen penilaian yang paling berpengaruh terhadap Nilai Akhir mahasiswa pada studi kasus $n = 125$ mahasiswa.

---

## Latar Belakang

Nilai akhir mahasiswa pada mata kuliah Analisis Data Statistika (ADS) merupakan akumulasi dari delapan komponen evaluasi yang mengukur aspek kognitif, psikomotorik, dan kolaborasi:
1. Observasi (Praktik)
2. Unjuk Kerja (Presentasi)
3. Tes Lisan (Tugas Kelompok)
4. Tugas Individu
5. Tes Tulis (UTS)
6. Tes Tulis (UAS)
7. Partisipasi (Quiz)
8. Laporan Hasil Proyek

**Rumusan Masalah:**
- Komponen evaluasi manakah yang menjadi determinan utama tinggi-rendahnya Nilai Akhir mahasiswa?
- Bagaimana persamaan Regresi Linear Berganda yang terbentuk dan seberapa besar variasi Nilai Akhir ($R^2$) yang dapat dijelaskan?
- Apakah seluruh komponen penilaian (termasuk Laporan Hasil Proyek) telah terintegrasi secara efektif dalam pembobotan nilai?
- Pola anomali performa akademik apa yang terdeteksi melalui analisis diagnostik residual?

---

## Tujuan

- Mengidentifikasi komponen evaluasi yang paling dominan dalam menentukan Nilai Akhir mahasiswa ADS.
- Menganalisis arah dan kekuatan hubungan linear (korelasi Pearson) setiap komponen penilaian terhadap Nilai Akhir.
- Membentuk model Regresi Linear Berganda untuk memprediksi Nilai Akhir sekaligus mengevaluasi diagnostik error model.

---

## Dataset

Dataset yang digunakan adalah `Dataset Tugas Besar ADS - Nilai ADS Lengkap.csv` yang memuat catatan penilaian untuk **125 mahasiswa** ($n = 125$).

| Nama File | Keterangan |
| :--- | :--- |
| `Dataset Tugas Besar ADS - Nilai ADS Lengkap.csv` | Dataset utama berisi nilai 8 komponen evaluasi dan Nilai Akhir ($n = 125$) |
| `Dataset Tugas Besar ADS.xlsx` | File spreadsheet rincian data nilai mahasiswa |

**Struktur Variabel Analisis (9 Variabel Numerik):**

| Variabel | Keterangan Komponen Penilaian |
| :--- | :--- |
| `Praktik` | Observasi (Praktik) |
| `Presentasi` | Unjuk Kerja (Presentasi) |
| `Tes_Lisan` | Tes Lisan (Tugas Kelompok) |
| `Tugas_Individu` | Tugas Individu |
| `UTS` | Tes Tulis (UTS) |
| `UAS` | Tes Tulis (UAS) |
| `Quiz` | Partisipasi (Quiz) |
| `Laporan_Proyek` | Laporan Hasil Proyek |
| `Nilai_Akhir` | Nilai Akhir Mahasiswa ADS (Target $Y$) |

*(Catatan: Kolom identitas `NIM` dan `Nama` dihapus pada tahap data cleaning karena proses anonimisasi/100% missing value pada kolom Nama).*

---

## Metodologi

1. **Data Cleaning & Auditing:** Memeriksa *missing value* menggunakan paket `naniar`, menghapus kolom identitas (`NIM`, `Nama`), serta menyeragamkan penamaan variabel.
2. **Statistika Deskriptif:** Menghitung ukuran pemusatan dan penyebaran data ($n$, rata-rata/mean, dan simpangan baku/SD).
3. **Analisis Korelasi Pearson ($r$) & Seleksi Prediktor:** Mengukur kekuatan hubungan linear bivariat antara setiap komponen penilaian ($X$) dengan Nilai Akhir ($Y$):
   $$r = \frac{\sum_{i=1}^{n}(X_i - \bar{X})(Y_i - \bar{Y})}{\sqrt{\sum_{i=1}^{n}(X_i - \bar{X})^2 \sum_{i=1}^{n}(Y_i - \bar{Y})^2}}$$
   Empat variabel dengan korelasi tertinggi (**UAS**, **Praktik**, **Tes Lisan**, dan **UTS**) dipilih sebagai prediktor untuk mencegah *exact linear combination*.
4. **Pemodelan Regresi Linear Berganda (OLS):**
   $$\hat{Y} = \beta_0 + \beta_1(\text{UAS}) + \beta_2(\text{Praktik}) + \beta_3(\text{Tes Lisan}) + \beta_4(\text{UTS})$$
5. **Evaluasi & Diagnostik Model:** Uji simultan ($F$-test), uji parsial ($t$-test), koefisien determinasi ($R^2$), uji multikolinearitas (VIF), serta visualisasi 4 grafik diagnostik (`ggplot2`).

---

## Hasil Utama

### 1. Peringkat Korelasi Pearson ($r$) terhadap Nilai Akhir

| Peringkat | Komponen Evaluasi | Koefisien Korelasi ($r$) | Kontribusi Parsial ($r^2$) | Interpretasi |
| :---: | :--- | :---: | :---: | :--- |
| 1 | Tes Tulis (UAS) | 0,693 | 48,0% | Kuat (Determinan Utama) |
| 2 | Observasi (Praktik) | 0,511 | 26,1% | Sedang – Kuat |
| 3 | Tes Lisan (Kelompok) | 0,499 | 24,9% | Sedang |
| 4 | Tes Tulis (UTS) | 0,495 | 24,5% | Sedang |
| 5 | Partisipasi (Quiz) | 0,483 | 23,3% | Sedang |
| 6 | Tugas Individu | 0,461 | 21,3% | Sedang |
| 7 | Unjuk Kerja (Presentasi) | 0,430 | 18,5% | Sedang |
| 8 | Laporan Hasil Proyek | 0,064 | 0,4% | Sangat Lemah (Tidak Signifikan) |

### 2. Hasil Estimasi Regresi Linear Berganda

Persamaan regresi yang terbentuk:
$$\hat{Y} = 0,382 + 0,162(\text{UAS}) + 0,446(\text{Praktik}) + 0,205(\text{Tes Lisan}) + 0,132(\text{UTS})$$

| Variabel Prediktor | Koefisien ($\beta$) | Standard Error | $t_{\text{hitung}}$ | $p\text{-value}$ | Signifikansi ($\alpha = 0,05$) |
| :--- | :---: | :---: | :---: | :---: | :---: |
| Konstanta ($\beta_0$) | 0,3817 | 3,384 | 0,113 | 0,910 | Tidak Signifikan |
| Tes Tulis (UAS) | 0,1624 | 0,012 | 13,034 | < 0,0001 | Signifikan |
| Observasi (Praktik) | 0,4464 | 0,036 | 12,410 | < 0,0001 | Signifikan |
| Tes Lisan (Kelompok) | 0,2050 | 0,017 | 12,298 | < 0,0001 | Signifikan |
| Tes Tulis (UTS) | 0,1318 | 0,026 | 5,024 | < 0,0001 | Signifikan |

- **Uji Simultan ($F$-test):** $F_{\text{hitung}} = 188,59$ ($p\text{-value} = 9,36 \times 10^{-51} < 0,05$) — keempat variabel berpengaruh signifikan secara bersama-sama.
- **Koefisien Determinasi ($R^2$):** **$0,863$** — sebesar **86,3%** variasi Nilai Akhir mahasiswa dapat dijelaskan oleh keempat komponen utama tersebut.

---

## Kesimpulan & Rekomendasi

- **Determinan Utama:** Tes Tulis (UAS) ($r = 0,693$) dan Observasi (Praktik) ($r = 0,511$) menjadi penentu paling dominan. Sebanyak 26 mahasiswa yang memperoleh nilai UAS = 0 seluruhnya gagal mencapai batas nilai 60, sedangkan 85,9% (85 dari 99 mahasiswa) dengan nilai UAS > 0 berhasil mencapai nilai $\ge 60$.
- **Audit Rubrik Penilaian:** Laporan Hasil Proyek memiliki korelasi sangat lemah ($r = 0,064$) karena belum terintegrasi dalam bobot kalkulasi Nilai Akhir.
- **Deteksi Anomali Residual:** Ditemukan sekitar 10 titik anomali dengan residual negatif tajam (hingga $-14,12$ poin) pada mahasiswa yang memiliki nilai praktik/kelompok tinggi namun mendapat nilai 0 pada Tugas Individu atau Quiz.
- **Rekomendasi:** Penguatan asistensi menjelang UAS, pemantauan kedisiplinan pengumpulan tugas individu, serta sinkronisasi bobot rubrik Laporan Hasil Proyek.

---

## 📁 Struktur Repositori

```text
.
├── README.md
├── codeR_4_RB.Rmd
├── Dataset Tugas Besar ADS - Nilai ADS Lengkap.csv
├── Poster_ADS_4_RB_2026.png
└── Tubes ADS.pdf

```

---

## 🚀 Cara Menjalankan

### Prasyarat

* [R](https://cran.r-project.org/) ($\ge 4.0$)
* [RStudio](https://posit.co/download/rstudio-desktop/) (disarankan)
* Instal paket R yang diperlukan:

```r
install.packages(c("tidyverse", "car", "naniar", "rmarkdown"))

```

### Langkah Menjalankan

1. Clone repositori ini:
```bash
git clone [https://github.com/](https://github.com/)<username>/ADS_Kelompok4_RB_2026.git
cd ADS_Kelompok4_RB_2026

```


2. Buka file `codeR_4_RB.Rmd` di RStudio.
3. Pastikan path file dataset di dalam skrip (`read.csv(...)`) sudah sesuai dengan lokasi file CSV pada direktori kerja (*working directory*).
4. Klik tombol **Knit** di RStudio atau jalankan perintah berikut di R Console:
```r
rmarkdown::render("codeR_4_RB.Rmd")

```



---

## Teknologi

* **R & R Markdown**
* **tidyverse** (`dplyr`, `ggplot2`) — manipulasi data & visualisasi
* **car** — pengujian multikolinearitas (`vif`)
* **naniar** — identifikasi dan visualisasi *missing value*

---

## 👥 Anggota Kelompok 4 (Kelas RB)

| Nama | NIM |
| --- | --- |
| Anindya Chesta Vania | 125450003 |
| Astrit Aisya Rahmi | 125450036 |
| Kezia Ausylla Tartilla | 125450051 |
| Maria Raphita Hutauruk | 125450057 |
| Rahmad Bayu Ridho | 125450093 |
| Nadia Callysta Putri | 125450111 |
| Resti Amanda Ritonga | 125450126 |
| Yunika Br. Malau | 125450129 |

**Dosen Pengampu:**

* Mika Alvionita, S.Si., M.Si.
* Febri Dwi Irawati, M.Si.
* Dewi Indra Setiawan, S.Si., M.Si.

**Mata Kuliah:** Analisis Data Statistika (ADS) — Institut Teknologi Sumatera (ITERA)
