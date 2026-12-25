# Dashboard Analisis Keselamatan Penumpang Titanic (Streamlit)

Proyek ini mengolah dataset penumpang Titanic (`train.csv`) melalui pipeline pembersihan dan analisis data, lalu menampilkannya dalam dashboard interaktif berbasis Streamlit dan Plotly.

## Struktur Proyek

```text
dashboard_titanic/
├── .streamlit/
│   └── config.toml                 # Tema & konfigurasi Streamlit
├── Fille csv/
│   ├── data_tanpa_duplikat.csv     # Output tahap 1 (hapus duplikat)
│   ├── data_standarisasi.csv       # Output tahap 2 (standarisasi & fitur baru)
│   └── data_bersih_final.csv       # Output tahap 3 (siap pakai untuk dashboard)
├── catatan/
│   └── Laporan_Studi_Kasus_Dashboard_Titanic.md
├── hasil_analisis/
│   ├── kpi_kelas.csv
│   ├── tren_usia.csv
│   ├── group_kategori_keselamatan.csv
│   └── group_pelabuhan.csv
├── .gitignore
├── train.csv                       # Dataset mentah
├── hapus duplikat.py               # Tahap 1: pembersihan duplikat
├── standarisasi.py                 # Tahap 2: standarisasi kolom & kategori
├── Nilai hilang.py                 # Tahap 3: penanganan missing value
├── analisis.py                     # Tahap 4: agregasi tabel analisis
├── app.py                          # Aplikasi utama Streamlit
├── requirements.txt
└── README.md
```

## Cara Menjalankan di Komputer Lokal

1. **Install dependensi**
   ```bash
   pip install -r requirements.txt
   ```

2. **(Opsional) Jalankan ulang pipeline pembersihan & analisis**
   Semua file hasil di folder `Fille csv/` dan `hasil_analisis/` sudah tersedia. Jika ingin mengulang dari awal:
   ```bash
   python "hapus duplikat.py"
   python standarisasi.py
   python "Nilai hilang.py"
   python analisis.py
   ```

3. **Jalankan dashboard Streamlit**
   ```bash
   streamlit run app.py
   ```

## Fitur Dashboard
- Filter interaktif di sidebar: kelas penumpang, jenis kelamin, pelabuhan keberangkatan, status keselamatan, dan rentang usia.
- 5 kartu KPI dinamis: total penumpang, jumlah selamat, tingkat keselamatan, rata-rata usia, dan rata-rata tarif.
- 4 tab analisis: Ringkasan & KPI, Usia & Demografi, Tarif & Pelabuhan, serta Tabel Data & Unduh CSV.
