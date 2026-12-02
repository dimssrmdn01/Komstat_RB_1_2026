<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0b1220,50:0d9488,100:6366f1&height=130&section=header" width="100%" alt="" />
</div>

<div align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Inter&weight=700&size=26&pause=1200&color=2DD4BF&center=true&vCenter=true&width=760&lines=Tiga+Metode.+Satu+Distribusi.;Inverse-Transform%2C+Acceptance-Rejection%2C+Box-Muller;Simulasi+Data+Penumpang+Udara+Bandar+Lampung;Dikerjakan+dengan+R+dan+R+Markdown" alt="Typing SVG" />
</div>

<div align="center">
  <img src="assets/banner.png" alt="Banner Komparasi Metode Simulasi Bilangan Acak" width="100%">
</div>

<div align="center">

![R](https://img.shields.io/badge/R-4.0%2B-0f172a?style=for-the-badge&logo=r&logoColor=2DD4BF)
![RStudio](https://img.shields.io/badge/RStudio-R_Markdown-0f172a?style=for-the-badge&logo=rstudioide&logoColor=2DD4BF)
![GitHub](https://img.shields.io/badge/GitHub-Repository-0f172a?style=for-the-badge&logo=github&logoColor=2DD4BF)
![Data](https://img.shields.io/badge/Data-BPS_Lampung-0f172a?style=for-the-badge&logoColor=2DD4BF)
![Mata Kuliah](https://img.shields.io/badge/Komputasi_Statistik-ITERA_2026-0f172a?style=for-the-badge&logoColor=2DD4BF)

![Inverse-Transform](https://img.shields.io/badge/Inverse--Transform-38bdf8?style=flat-square)
![Acceptance-Rejection](https://img.shields.io/badge/Acceptance--Rejection-fbbf24?style=flat-square)
![Box-Muller](https://img.shields.io/badge/Box--Muller-f472b6?style=flat-square)
![Last Commit](https://img.shields.io/github/last-commit/dimssrmdn01/Komstat_RB_1_2026?style=flat-square&color=2dd4bf&labelColor=0f172a)
![Repo Size](https://img.shields.io/github/repo-size/dimssrmdn01/Komstat_RB_1_2026?style=flat-square&color=2dd4bf&labelColor=0f172a)

</div>

<h1 align="center">Komparasi Metode Inverse-Transform, Acceptance-Rejection, dan Transformation (Box-Muller) dalam Simulasi Data Penumpang Angkutan Udara Bandar Lampung</h1>

<p align="center">
  Tugas Besar Mata Kuliah Komputasi Statistik<br>
  Program Studi Sains Data, Fakultas Sains, Institut Teknologi Sumatera<br>
  Kelompok 1, Kelas RB, Semester 2026/27 Ganjil
</p>

<p align="center">
  <a href="#ringkasan">Ringkasan</a> |
  <a href="#data">Data</a> |
  <a href="#metode">Metode</a> |
  <a href="#alur-penelitian">Alur</a> |
  <a href="#hasil">Hasil</a> |
  <a href="#kesimpulan">Kesimpulan</a> |
  <a href="#cara-menjalankan">Cara Menjalankan</a> |
  <a href="#anggota-kelompok">Tim</a>
</p>

<table align="center">
  <tr>
    <td align="center"><h2>60</h2>bulan data</td>
    <td align="center"><h2>3</h2>metode pembangkit</td>
    <td align="center"><h2>100</h2>replikasi per skenario</td>
    <td align="center"><h2>10.000</h2>ukuran sampel maksimum</td>
    <td align="center"><h2>34%</h2>kandidat ditolak<br>(Acceptance-Rejection)</td>
  </tr>
</table>

<div align="center">
  <img src="Result/Poster_1_RB.PNG" alt="Poster penelitian" width="70%">
</div>

## Ringkasan

Simulasi stokastik memerlukan pembangkit bilangan acak yang akurat dan efisien. Penelitian ini membandingkan tiga metode pembangkit bilangan acak Normal pada data jumlah penumpang angkutan udara Bandar Lampung periode Januari 2021 sampai Desember 2025 (60 pengamatan bulanan):

1. Inverse-Transform
2. Acceptance-Rejection dengan proposal Cauchy
3. Transformation Method (Box-Muller)

Data dimodelkan dengan distribusi Normal (parameter hasil estimasi Maximum Likelihood), kemudian ketiga metode dibandingkan berdasarkan kesesuaian distribusi (uji Kolmogorov-Smirnov), akurasi parameter (bias mean dan bias simpangan baku), dan efisiensi komputasi (acceptance rate dan waktu komputasi). Seluruh analisis dikerjakan dengan bahasa R.

> [!IMPORTANT]
> Ketiga metode valid secara statistik dan memiliki akurasi parameter yang setara. Perbedaan utama ada pada efisiensi: Acceptance-Rejection menolak sekitar 34% kandidat dan paling lambat, sehingga Inverse-Transform dan Box-Muller lebih direkomendasikan untuk membangkitkan data Normal.

## Rumusan Masalah

1. Bagaimana karakteristik dan distribusi data jumlah penumpang angkutan udara di Bandar Lampung periode 2021 sampai 2025, serta berapa estimasi parameternya?
2. Bagaimana implementasi ketiga algoritma pembangkitan bilangan acak di R untuk mensimulasikan data tersebut?
3. Bagaimana perbandingan ketiga metode berdasarkan kesesuaian distribusi, akurasi parameter, dan efisiensi komputasi?

## Data

| Keterangan | Isi |
|---|---|
| Sumber | Badan Pusat Statistik (BPS) Provinsi Lampung, sumber asli Bandar Udara Radin Inten II |
| Periode | Januari 2021 sampai Desember 2025 |
| Jumlah pengamatan | 60 (bulanan) |
| Berkas | `Data/PenumpangUdara_BandarLampung_2021_2025.csv` |

Kolom pada berkas data:

| Kolom | Deskripsi | Satuan |
|---|---|---|
| `Tahun` | Tahun pencatatan | Tahun |
| `Bulan` | Bulan pencatatan (1 sampai 12) | Bulan |
| `Total_Keberangkatan` | Jumlah penumpang berangkat dalam satu bulan | Orang per bulan |
| `Total_Kedatangan` | Jumlah penumpang tiba dalam satu bulan | Orang per bulan |
| `Total_Penumpang` | Keberangkatan ditambah kedatangan, menjadi variabel utama simulasi | Orang per bulan |

<div align="center">
  <img src="assets/tren_penumpang.png" alt="Grafik tren total penumpang bulanan" width="100%">
</div>

Statistik deskriptif `Total_Penumpang`:

| Statistik | Nilai |
|---|---|
| Minimum | 8.846 (Agustus 2021) |
| Rata-rata | 71.023 |
| Maksimum | 125.295 (Desember 2025) |
| Simpangan baku (estimasi MLE) | 28.034 |
| Uji Shapiro-Wilk | W = 0,966; p = 0,095 (normalitas tidak ditolak) |

> [!NOTE]
> Dua nilai Total Keberangkatan pada tahun 2024 (Mei dan November) jauh lebih kecil dari pola bulan lain. Nilai tersebut dipertahankan sesuai sumber, dan pengaruhnya diuji melalui analisis sensitivitas (Subbab 4.2 laporan). Hasilnya tidak mengubah kesimpulan.

## Metode

Seluruh metode berangkat dari bilangan seragam `runif`, menghasilkan Z yang berdistribusi Normal standar, lalu diskalakan menjadi X = μ + σZ dengan μ = 71.022,53 dan σ = 28.034,27.

| Metode | Prinsip | Catatan implementasi |
|---|---|---|
| Inverse-Transform | X = μ + σ Φ⁻¹(U), dengan U ~ Uniform(0,1) | Φ⁻¹ dihitung dengan `qnorm` |
| Acceptance-Rejection | Kandidat Y dari Cauchy diterima jika U ≤ f(Y) / (c · g(Y)) | c = 1,53 (nilai maksimum f/g adalah 1,5203); acceptance rate teoretis 1/c ≈ 0,654 |
| Box-Muller | Z₁ = √(−2 ln U₁) cos(2πU₂), Z₂ = √(−2 ln U₁) sin(2πU₂) | Tidak ada penolakan; satu pasangan U menghasilkan dua bilangan Normal |

<details>
<summary><b>Lihat implementasi ketiga fungsi di R</b></summary>

<br>

**Inverse-Transform**

```r
inverse_transform <- function(n, mu, sigma) {
  u <- runif(n)          # 1. bangkitkan u ~ U(0,1)
  z <- qnorm(u)          # 2. hitung invers CDF Normal
  mu + sigma * z         # 3. skalakan ke data penumpang
}
```

**Acceptance-Rejection (proposal Cauchy)**

```r
acceptance_rejection <- function(n, mu, sigma, c = 1.53) {
  z <- numeric(n)
  k <- 0                          # k = jumlah yang diterima
  j <- 0                          # j = jumlah iterasi
  while (k < n) {
    y <- rcauchy(1)               # 1. kandidat dari Cauchy
    u <- runif(1)                 # 2. bangkitkan u ~ U(0,1)
    j <- j + 1
    if (u <= dnorm(y) / (c * dcauchy(y))) {   # 3. terima atau tolak
      k <- k + 1
      z[k] <- y
    }
  }
  iterasi_terakhir <<- j          # untuk menghitung acceptance rate
  mu + sigma * z
}
```

```mermaid
flowchart LR
    A["Bangkitkan Y dari Cauchy<br/>dan U dari Uniform(0,1)"] --> B{"U ≤ f(Y) / (c · g(Y))?"}
    B -->|Ya| C["Terima Y sebagai Z"]
    B -->|Tidak| D["Tolak dan ulangi"]
    D --> A
    classDef n fill:#0f172a,stroke:#fbbf24,color:#e2e8f0;
    class A,B,C,D n;
```

**Box-Muller**

```r
box_muller <- function(n, mu, sigma) {
  m  <- ceiling(n / 2)                 # tiap pasangan menghasilkan 2 bilangan
  u1 <- runif(m)
  u2 <- runif(m)
  R     <- sqrt(-2 * log(u1))
  theta <- 2 * pi * u2
  z <- c(R * cos(theta), R * sin(theta))[1:n]
  mu + sigma * z
}
```

</details>

## Alur Penelitian

```mermaid
flowchart LR
    A["Data BPS<br/>60 bulan"] --> B["Pra-pemrosesan<br/>dan eksplorasi"]
    B --> C["Uji<br/>Shapiro-Wilk"]
    C --> D["Estimasi<br/>MLE"]
    D --> E["Simulasi<br/>3 metode"]
    E --> F["Validasi KS,<br/>bias, waktu"]
    F --> G["Kesimpulan"]
    classDef n fill:#0f172a,stroke:#2dd4bf,color:#e2e8f0;
    class A,B,C,D,E,F,G n;
```

## Rancangan Simulasi

| Komponen | Pengaturan |
|---|---|
| Ukuran sampel | n = 100, 1.000, dan 10.000 |
| Simulasi tunggal | `set.seed(123)` |
| Replikasi | B = 100 untuk setiap kombinasi metode dan ukuran sampel, `set.seed(2026)` |
| Validasi distribusi | Uji Kolmogorov-Smirnov dua sampel terhadap data asli (α = 0,05) |
| Akurasi | Bias Mean = abs(rata-rata simulasi − μ̂), Bias SD = abs(SD simulasi − σ̂) |
| Acuan galat acak | Rata-rata abs(galat mean) = √(2/π) · σ / √n, rata-rata abs(galat SD) = √(2/π) · σ / √(2n) |
| Efisiensi | Acceptance rate dan waktu komputasi untuk 100 kali pembangkitan |

## Hasil

### Simulasi berjalan

<div align="center">
  <img src="assets/simulasi.gif" alt="Animasi histogram simulasi tiga metode yang mendekati kurva Normal" width="100%">
</div>

<p align="center"><sub>Animasi ini ilustrasi untuk visualisasi, dibangkitkan ulang dengan algoritma yang sama (bukan keluaran langsung kode R). Hasil resmi penelitian ada pada tabel di bawah dan pada laporan.</sub></p>

### Validasi distribusi (n = 10.000, simulasi tunggal)

| Metode | p-value KS | Keputusan |
|---|---|---|
| Inverse-Transform | 0,6608 | H₀ gagal ditolak |
| Acceptance-Rejection | 0,7619 | H₀ gagal ditolak |
| Box-Muller | 0,6920 | H₀ gagal ditolak |

Pada 100 replikasi, uji KS menolak H₀ pada 0% kombinasi, kecuali Inverse-Transform dengan n = 100 yang menolak pada 1% replikasi.

### Akurasi parameter (rata-rata dari 100 replikasi)

<div align="center">
  <img src="assets/bias_vs_n.png" alt="Grafik bias mean dan bias SD terhadap ukuran sampel" width="100%">
</div>

Bias ketiga metode berada di sekitar nilai acuan galat acak pada semua ukuran sampel dan menurun sebanding dengan 1/√n. Tidak ada metode yang konsisten lebih akurat.

<details>
<summary><b>Lihat tabel lengkap hasil replikasi</b></summary>

<br>

| Metode | n | Bias Mean | Bias SD | KS menolak (%) |
|---|---|---|---|---|
| Inverse-Transform | 100 | 2.125,7 | 1.509,0 | 1 |
| Inverse-Transform | 1.000 | 641,6 | 465,3 | 0 |
| Inverse-Transform | 10.000 | 256,8 | 149,2 | 0 |
| Acceptance-Rejection | 100 | 2.126,9 | 1.473,6 | 0 |
| Acceptance-Rejection | 1.000 | 815,0 | 502,8 | 0 |
| Acceptance-Rejection | 10.000 | 197,7 | 153,5 | 0 |
| Box-Muller | 100 | 2.288,2 | 1.557,4 | 0 |
| Box-Muller | 1.000 | 741,1 | 465,3 | 0 |
| Box-Muller | 10.000 | 240,8 | 153,9 | 0 |

Acuan galat acak yang diharapkan secara teori:

| n | Acuan Mean | Acuan SD |
|---|---|---|
| 100 | 2.236,8 | 1.581,7 |
| 1.000 | 707,3 | 500,2 |
| 10.000 | 223,7 | 158,2 |

</details>

### Efisiensi komputasi

<div align="center">
  <img src="assets/waktu_komputasi.png" alt="Grafik waktu komputasi tiga metode" width="100%">
</div>

Waktu untuk 100 kali pembangkitan (detik):

| Metode | n = 100 | n = 1.000 | n = 10.000 |
|---|---|---|---|
| Inverse-Transform | 0,00 | 0,00 | 0,09 |
| Acceptance-Rejection | 0,11 | 0,83 | 7,97 |
| Box-Muller | 0,00 | 0,02 | 0,15 |

Pada n = 10.000, acceptance rate hasil simulasi adalah 0,656, dekat dengan nilai teoretis 0,654. Artinya sekitar 34% kandidat Cauchy ditolak.

> [!NOTE]
> Selisih waktu juga dipengaruhi implementasi. Acceptance-Rejection memakai perulangan `while` satu kandidat per iterasi, sedangkan dua metode lainnya divektorisasi, sehingga besarnya selisih tidak sepenuhnya sifat algoritma.

## Kesimpulan

1. Data total penumpang memiliki tren naik yang kuat dengan rata-rata 71.023 dan simpangan baku 28.034 penumpang per bulan. Normalitas tidak ditolak (p = 0,095), dengan catatan kesimpulan ini tipis.
2. Ketiga metode berhasil diimplementasikan di R dan valid secara statistik.
3. Akurasi parameter ketiga metode setara; perbedaan yang tampak pada satu kali simulasi hanyalah galat acak.
4. Perbedaan utama ada pada efisiensi. Inverse-Transform dan Box-Muller lebih direkomendasikan untuk membangkitkan data Normal.

## Keterbatasan dan Saran

**Keterbatasan**

1. Data memiliki tren naik dan tidak bebas antarbulan, sedangkan model Normal tunggal mengabaikan ketergantungan tersebut.
2. Hanya terdapat 60 pengamatan dan parameter diestimasi dari data yang sama, sehingga daya uji KS rendah.
3. Distribusi Normal memberi peluang sekitar 0,56% untuk nilai negatif yang tidak bermakna bagi jumlah penumpang.
4. Dua nilai Total Keberangkatan tahun 2024 perlu diverifikasi kepada penyedia data.

**Saran pengembangan:** memodelkan tren dan musiman terlebih dahulu, mencoba distribusi Gamma, Weibull, atau Log-Normal, serta memvektorisasi Acceptance-Rejection untuk perbandingan waktu yang lebih adil.

## Struktur Repositori

```
.
├── assets/
│   ├── banner.png
│   ├── tren_penumpang.png
│   ├── bias_vs_n.png
│   ├── waktu_komputasi.png
│   └── simulasi.gif
├── Code/
│   └── codeR_1_RB.Rmd
├── Data/
│   └── PenumpangUdara_BandarLampung_2021_2025.csv
├── Laporan/
│   ├── Laporan_1_RB.docx
│   └── Laporan_1_RB.pdf
├── Presentasi/
│   └── PPT_1_RB.pdf
├── Result/
│   ├── Poster_1_RB.PNG
│   └── Video_1_RB.MOV
└── README.md
```

## Cara Menjalankan

> [!TIP]
> Kode hanya memakai fungsi bawaan R. Selain R dan RStudio, tidak ada paket tambahan yang perlu diinstal.

**Prasyarat:** R (disarankan versi 4.0 atau lebih baru) dan RStudio. Paket `rmarkdown` sudah tersedia di RStudio.

1. Clone repositori:

   ```bash
   git clone https://github.com/dimssrmdn01/Komstat_RB_1_2026.git
   ```

2. Buka `Code/codeR_1_RB.Rmd` di RStudio.
3. Pastikan data dibaca dengan path relatif pada Langkah 1:

   ```r
   data <- read.csv("../Data/PenumpangUdara_BandarLampung_2021_2025.csv")
   ```

   Saat melakukan Knit atau menjalankan chunk dari RStudio, direktori kerja otomatis berada di folder `Code`, sehingga path relatif di atas berlaku.
4. Jalankan seluruh chunk, atau klik **Knit** untuk menghasilkan laporan HTML.

Hasil bersifat reproducible karena memakai `set.seed(123)` untuk simulasi tunggal dan `set.seed(2026)` untuk replikasi. Waktu komputasi pada Langkah 7 akan berbeda di setiap perangkat, dan bagian replikasi berjalan lebih lama dibanding bagian lain karena perulangan Acceptance-Rejection tidak divektorisasi.

<details>
<summary><b>Alur kode per langkah</b></summary>

<br>

| Langkah | Isi |
|---|---|
| 1 | Membaca data dan menghitung statistik ringkas |
| 2 | Eksplorasi data (plot runtun waktu dan histogram) |
| 3 | Uji Shapiro-Wilk, Q-Q plot, dan estimasi parameter MLE |
| 4 | Implementasi tiga fungsi pembangkit: `inverse_transform`, `acceptance_rejection`, `box_muller` |
| 5 | Simulasi tunggal untuk n = 100, 1.000, 10.000, serta acceptance rate |
| 6 | Validasi dengan overlay histogram dan uji Kolmogorov-Smirnov |
| 7 | Replikasi 100 kali, perbandingan dengan acuan galat acak, dan waktu komputasi |

</details>

## Anggota Kelompok

| Nama | NIM |
|---|---|
| Michrom Muhammad Kallam | 124450030 |
| Salsabila Nazwa Putri | 124450002 |
| Dimas Arya Ramadhan | 124450118 |
| Talitha Justine | 124450076 |

## Dosen Pengampu

1. Mika Alvionita S, S.Si., M.Si.
2. Linda Rassiyanti, S.Si., M.Si.
3. Yustida Bellini, M.Kom.
4. Yoga Aji Sukma, S.Mat., M.Stat.

## Dokumen Terkait

| Dokumen | Lokasi |
|---|---|
| Laporan lengkap | [`Laporan/Laporan_1_RB.pdf`](Laporan/Laporan_1_RB.pdf) |
| Slide presentasi | [`Presentasi/PPT_1_RB.pdf`](Presentasi/PPT_1_RB.pdf) |
| Poster | [`Result/Poster_1_RB.PNG`](Result/Poster_1_RB.PNG) |
| Video | [`Result/Video_1_RB.MOV`](Result/Video_1_RB.MOV) |

## Referensi Utama

1. A. M. Law, *Simulation Modeling and Analysis*, 5th ed. New York: McGraw-Hill Education, 2015.
2. G. E. P. Box and M. E. Muller, "A note on the generation of random normal deviates," *The Annals of Mathematical Statistics*, vol. 29, no. 2, pp. 610 sampai 611, 1958.
3. C. P. Robert and G. Casella, *Monte Carlo Statistical Methods*, 2nd ed. New York: Springer, 2004.
4. S. S. Shapiro and M. B. Wilk, "An analysis of variance test for normality (complete samples)," *Biometrika*, vol. 52, no. 3 dan 4, pp. 591 sampai 611, 1965.
5. Badan Pusat Statistik Provinsi Lampung, "Jumlah Penumpang Pesawat Menurut Bulan."

Daftar pustaka lengkap tersedia pada laporan.

<div align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Inter&weight=600&size=18&pause=1500&color=94A3B8&center=true&vCenter=true&width=600&lines=Terima+kasih+telah+berkunjung;Kelompok+1+Kelas+RB+%7C+Sains+Data+ITERA" alt="Footer typing" />
</div>

<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:6366f1,50:0d9488,100:0b1220&height=110&section=footer" width="100%" alt="" />
</div>
