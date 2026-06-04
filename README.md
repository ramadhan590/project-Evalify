# 📊 Dashboard Karir: Analisis Data Karir & Pasar Kerja
> **Capstone Project · Coding Camp 2026**

[![Streamlit App](https://static.streamlit.io/badges/streamlit_badge_black_white.svg)](https://project-evalify-cv3xhzpwkah6dan39hsju9.streamlit.app/)

Aplikasi Dashboard Interaktif berbasis **Streamlit** untuk menyajikan hasil analisis data lowongan pekerjaan, kebutuhan industri, kompetensi/skill yang dibutuhkan, serta tren peluang karir dan kondisi riil pasar kerja di Indonesia.

Link Aplikasi Live: **[project-evalify-cv3xhzpwkah6dan39hsju9.streamlit.app](https://project-evalify-cv3xhzpwkah6dan39hsju9.streamlit.app/)**

---

## 🚀 Fitur Utama Dashboard

Aplikasi ini terbagi menjadi 4 halaman utama dengan fokus analisis masing-masing:

### 1. 🌐 Rekrutmen & Industri
Menganalisis tren dari **123.000+ lowongan LinkedIn (2023–2024)**:
*   Identifikasi industri paling aktif merekrut.
*   Daftar skill yang paling banyak diminta di berbagai industri.
*   Sebaran tingkat senioritas/level karir yang dibutuhkan.
*   Analisis tipe kontrak kerja yang sering ditawarkan.

### 2. 🧬 Tren & Pola Pekerjaan
Menganalisis pola dari **167.000+ deskripsi pekerjaan**:
*   Top 15–30 posisi pekerjaan terbanyak.
*   Skill khas dan spesifik tiap bidang pekerjaan (skill generik seperti *communication* dikecualikan).
*   Visualisasi tangga karir: rata-rata jumlah skill dan pengalaman kerja yang dibutuhkan dari level Magang hingga Eksekutif.
*   Eksplorasi domain spesialisasi.

### 3. 🔍 Kesenjangan Keahlian (Skill Gap)
Menganalisis kecocokan antara **kandidat** dan **industri**:
*   Perbandingan langsung skill yang dicari oleh industri vs skill yang dimiliki oleh pelamar.
*   Menemukan skill yang paling langka di pasar (*undersupply*) dan skill yang sudah jenuh (*oversupply*).
*   Analisis gap sertifikasi profesi.

### 4. 📊 Pasar Kerja Indonesia
Menyajikan kondisi riil ketenagakerjaan di Indonesia:
*   Peta interaktif sebaran lowongan pekerjaan per kota/kabupaten.
*   Peta visualisasi Upah Minimum Provinsi (UMP) Indonesia (2002–2026).
*   Grafik data historis pengangguran BPS berdasarkan tingkat pendidikan terakhir (1986–2024).
*   Estimasi kisaran gaji aktual per bidang pekerjaan.

---

## 🛠️ Tech Stack & Library

Dashboard ini dibangun dengan beberapa teknologi utama:
*   **Core Logic & UI**: [Streamlit](https://streamlit.io/) (Framework Web Python)
*   **Data Processing**: [Pandas](https://pandas.pydata.org/) & [NumPy](https://numpy.org/)
*   **Visualizations**: [Plotly Express](https://plotly.com/python/) & [Plotly Graph Objects](https://plotly.com/python/graph-objects/) (Interaktif), [Matplotlib](https://matplotlib.org/) & [WordCloud](https://github.com/amueller/word_cloud)
*   **Data Fetching**: Requests (untuk mengambil GeoJSON peta Indonesia)

---

## 📦 Sumber Data (Dataset)

Data yang dianalisis pada dashboard ini bersumber dari beberapa dataset berikut:
1.  **LinkedIn Job Postings (2023–2024)** (~123rb lowongan) beserta data industri, skill, dan gaji.
2.  **Job Role Descriptions** (~167.000+ deskripsi pekerjaan yang distrukturisasi menggunakan AI).
3.  **Entity Recognition in Resumes** (data resume kandidat untuk analisis kesenjangan keahlian).
4.  **Job Salary Indonesia** (~34.700 lowongan lokal).
5.  **BPS (Badan Pusat Statistik) Indonesia**:
    *   Data Pengangguran Nasional berdasarkan Pendidikan Terakhir (1986–2024).
    *   Data Tingkat Pengangguran Terbuka (TPT) per Provinsi (hingga Februari 2026).
    *   Data Upah Minimum Provinsi (UMP) per Provinsi (hingga 2026).

---

## 💻 Cara Menjalankan Aplikasi Secara Lokal

### Prasyarat
Pastikan komputer Anda sudah terinstal **Python 3.8 ke atas** dan **Git**.

### Langkah-langkah:

1.  **Clone Repository**
    ```bash
    git clone https://github.com/ramadhan590/project-Evalify.git
    cd project-Evalify
    ```

2.  **Buat & Aktifkan Virtual Environment**
    *   **Windows**:
        ```bash
        python -m venv .venv
        .venv\Scripts\activate
        ```
    *   **macOS / Linux**:
        ```bash
        python3 -m venv .venv
        source .venv/bin/activate
        ```

3.  **Instal Dependensi**
    ```bash
    pip install -r requirements.txt
    ```

4.  **Jalankan Aplikasi Streamlit**
    ```bash
    streamlit run app.py
    ```

Aplikasi secara otomatis akan terbuka di browser lokal Anda pada alamat: **`http://localhost:8501`**

---
Developed as a Capstone Project for **Coding Camp 2026**.
