# 📊 Tugas Besar Komputasi Statistika

**Tema · Visualisasi Data**  
**Judul · Visualisasi Klaster Kabupaten dan Kota di Provinsi Lampung Berdasarkan Tingkat Pengangguran Terbuka dan Kemiskinan Tahun 2025**

## 👥 Tim Penulis

**Kelompok 6 · Kelas RC · Program Studi Sains Data, Institut Teknologi Sumatera (ITERA)**

- Favian Arkaanda (124450021)
- Cika Adelia Br Marbun (124450107)
- Layina Ropiqo (124450016)
- Muhammad Rafka Fatih Al Ghathfaan (124450089)

---

## 📌 Deskripsi Proyek

Apakah kabupaten atau kota dengan tingkat pengangguran terbuka tertinggi juga memiliki persentase penduduk miskin tertinggi? Kami menggunakan data **BPS Provinsi Lampung tahun 2025** untuk membandingkan kedua indikator di 15 kabupaten dan kota. Data kemiskinan merujuk pada Maret 2025 dan data pengangguran merujuk pada Agustus 2025.

1. **Menyiapkan data.** Kami menyelaraskan nama wilayah pada dua tabel BPS, termasuk variasi *Tulangbawang* dan *Tulang Bawang*. Angka provinsi disimpan terpisah sebagai pembanding. Tabel gabungan memuat satu baris per kabupaten atau kota.
2. **Membaca pola awal.** Histogram menunjukkan rentang nilai yang paling sering muncul. Diagram pencar memperlihatkan pasangan nilai TPT dan kemiskinan setiap wilayah pada satu bidang.
3. **Membandingkan profil wilayah.** Kami menstandardisasi kedua indikator dengan `scale()`, lalu menjalankan K-Means dengan tiga klaster dan `set.seed(123)`. Pada diagram pencar, posisi titik menunjukkan persentase asli dan warnanya menunjukkan keanggotaan klaster.
4. **Membaca lokasi.** Peta tematik menunjukkan letak anggota setiap klaster. Pembaca dapat melihat wilayah mana yang memiliki profil serupa meskipun letaknya berjauhan.

## 📂 Struktur Repo

```text
TUGAS-BESAR-KOMSTAT-RC-KELOMPOK-6/
├── README.md
└── tugas-besar-komputasi-statistika/
    ├── Dataset/
    │   ├── (dua CSV mentah dari BPS)
    │   └── output/
    │       ├── data_lampung_gabungan.csv
    │       ├── data_lampung_berlabel.csv
    │       ├── pembanding_provinsi.csv
    │       ├── Grafik/
    │       └── Interaktif/
    ├── Code_01_pembersihan_dataset_6_RC.Rmd
    ├── Code_02_kmeans_visualisasi_6_RC.Rmd
    ├── Laporan_6_RC.pdf
    ├── PPT_Tubes_Kelompok_6_RC.pptx
    ├── Poster_Infografis_6_RC.png
    └── Video_6_RC.mp4
```

## 🎥 Video

Video dokumentasi kelompok menampilkan proses pengerjaan kode, penyusunan laporan, pembuatan slide presentasi, dan penyajian hasil dalam poster.

**Tautan video kelompok** : *https://drive.google.com/file/d/1j8DBrGbb_Fvq_5LdI3wzL7fbpz52Xj8B/view?usp=sharing*

## 📈 Hasil Utama

- **Nilai tertinggi terjadi di dua wilayah berbeda.** Bandar Lampung memiliki TPT tertinggi (7,53%), sedangkan Lampung Utara memiliki persentase penduduk miskin tertinggi (15,78%).
- **Delapan dari 15 wilayah memiliki TPT antara 3% dan kurang dari 4%.** Pola ini terlihat pada histogram dengan lebar interval satu poin persentase.
- **Pengelompokan merangkum tiga profil.** Lima wilayah masuk klaster Rentan, sembilan masuk klaster Maju, dan Bandar Lampung menjadi satu-satunya anggota klaster Perkotaan. Nama klaster merupakan label deskriptif berdasarkan kedua indikator tahun 2025.

## 🛠️ Tools dan Teknologi

- **R, RStudio, dan R Markdown** untuk pengolahan data, analisis, dan dokumentasi.
- **dplyr** dan **tidyr** untuk menyiapkan data. **ggplot2**, **ggrepel**, dan **patchwork** untuk membuat dan menyusun grafik.
- **sf** untuk peta wilayah dan **plotly** untuk grafik interaktif.

### Menjalankan kode

1. Unduh repositori, jadikan folder `tugas-besar-komputasi-statistika/` sebagai direktori kerja RStudio, lalu buka `Code_01_pembersihan_dataset_6_RC.Rmd` di RStudio. Pilih **Run → Run All**, lalu pilih CSV TPT dan CSV kemiskinan dari `Dataset/` sesuai urutan permintaan.
2. Buka `Code_02_kmeans_visualisasi_6_RC.Rmd` dan pilih **Run → Run All**. Gunakan direktori kerja yang sama agar hasil pembersihan terbaca otomatis.
3. CSV hasil eksekusi tersimpan di direktori kerja dan grafik di `04_outputs/`. Untuk melihat grafik interaktif yang sudah disertakan, unduh seluruh folder `Dataset/output/Interaktif/`, lalu buka file HTML di browser.

## 🧹 Hasil Dataset

Di dalam `Dataset/output/`, file `data_lampung_gabungan.csv` berisi nama wilayah, TPT, dan persentase penduduk miskin. File `data_lampung_berlabel.csv` menambahkan klaster untuk 15 wilayah yang sama. Angka pembanding tingkat provinsi tersedia di `pembanding_provinsi.csv`.

**Tautan dataset kelompok** : *https://drive.google.com/drive/folders/1j8DBrGbb_Fvq_5LdI3wzL7fbpz52Xj8B?usp=sharing*

## 📄 Dokumen Tugas Besar

Laporan memuat metode dan pembahasan hasil. Slide presentasi dan poster infografis merangkum hasil analisis untuk dipresentasikan.

**Tautan folder tugas kelompok** : *https://drive.google.com/file/d/1Ip_f4351PnJwcPQLv9quBi72zEjwKd-E/view?usp=sharing*

## 📚 Referensi

- BPS Provinsi Lampung (2025). *Tingkat Pengangguran Terbuka (TPT) dan Tingkat Partisipasi Angkatan Kerja (TPAK) Menurut Kabupaten/Kota di Provinsi Lampung*. *Tambahkan tautan tabel BPS.*
- BPS Provinsi Lampung (2025). *Jumlah dan Persentase Penduduk Miskin Menurut Kabupaten/Kota di Provinsi Lampung*. *Tambahkan tautan tabel BPS.*
- Cleveland dan McGill (1984). *Graphical Perception: Theory, Experimentation, and Application to the Development of Graphical Methods*.
- Wickham (2010). *A Layered Grammar of Graphics*.
- Weissgerber dkk. (2015). *Beyond Bar and Line Graphs: Time for a New Data Presentation Paradigm*.
- Tennekes (2018). *tmap: Thematic Maps in R*.

**Tautan kumpulan referensi** : *https://drive.google.com/drive/folders/13cCk8trI4r8IVofTLhNBYf6kdU53Fp3H?usp=sharing*

---

**Tautan Keseluruhan** : *https://drive.google.com/drive/folders/1RWdLNBuK178pmoWbVyuh4vqcZAzMxryd?usp=sharing*

---

Repositori ini disusun untuk tugas besar mata kuliah **Komputasi Statistika** di Program Studi Sains Data, ITERA, tahun akademik **2026/2027**.
