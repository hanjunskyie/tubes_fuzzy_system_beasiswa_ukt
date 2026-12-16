TUGAS BESAR REASONING - FUZZY SYSTEMS
Kasus 2: Seleksi Beasiswa UKT
Mata Kuliah Kecerdasan Buatan - S1 Data Sains - Semester Ganjil 2026/2027
======================================================================

Kelompok :  8 

Kelas    : DS-05-02

Anggota  :
  1. Andeshyta Sugiharto          - 108102500046
  2. Nadya Rahmawati              - 108102530009
  3. Reshanny Hanjun Anggraeni    - 108102530012

# Sistem Seleksi Beasiswa UKT — Metode Fuzzy Mamdani

Implementasi sistem pendukung keputusan seleksi penerima beasiswa UKT menggunakan **Logika Fuzzy Mamdani** berbasis Python (`Tubes_AI_Kelompok.ipynb`). Seluruh proses inti—*fuzzification*, *inference* (AND = `min`, agregasi = `max`), dan *defuzzification* (metode *centroid*)—diimplementasikan secara mandiri tanpa pustaka fuzzy eksternal.

## Variabel & Aturan Fuzzy

### Input
1. **IPK** (semesta `[0.0, 4.0]`):
   - `Rendah`: trapesium `(0.0, 0.0, 2.75, 3.30)`
   - `Cukup`: segitiga `(2.75, 3.30, 3.85)`
   - `Tinggi`: trapesium `(3.30, 3.85, 4.0, 4.0)`
2. **Penghasilan Orang Tua** (juta Rp/bulan, semesta `[0.0, 25.0]`):
   - `Rendah`: trapesium `(0.0, 0.0, 2.0, 5.0)`
   - `Menengah`: segitiga `(2.0, 5.0, 9.0)`
   - `Tinggi`: segitiga `(5.0, 9.0, 13.0)`
   - `SangatTinggi`: trapesium `(9.0, 13.0, 25.0, 25.0)`

### Output
- **Skor Kelayakan** (semesta `[0, 100]`, semakin besar semakin layak):
  - `Rendah`: trapesium `(0, 0, 10, 30)`
  - `Sedang`: segitiga `(10, 35, 60)`
  - `Tinggi`: segitiga `(40, 65, 90)`
  - `SangatTinggi`: trapesium `(70, 90, 100, 100)`

### Kriteria Perangkingan
Data diurutkan berdasarkan:
1. **Skor defuzzification** tertinggi (toleransi selisih `< 1e-6` dianggap sama)
2. **Penghasilan orang tua** terendah (`ascending=True`)
3. **IPK** tertinggi (`ascending=False`)

## Cara Menjalankan

### Di Google Colab
1. Buka `Tubes_AI_Kelompok_8.ipynb` di Google Colab.
2. Jalankan sel dan unggah file `beasiswa_ukt.xlsx` saat diminta.
3. Hasil top penerima akan ditampilkan dan disimpan ke `peringkat.xlsx`, disertai grafik fungsi keanggotaan, contoh *centroid*, dan grafik *top* penerima.

### Di Lokal (Jupyter / VS Code)
Pastikan dependensi terpasang:
```bash
pip install pandas numpy matplotlib openpyxl
```
*(Catatan: jika dijalankan di luar Colab, hapus atau beri komentar pada bagian `from google.colab import files; files.upload()` agar tidak error).*

## Visualisasi yang Dihasilkan
- Kurva fungsi keanggotaan **IPK** (`mf_ipk.png`)
- Kurva fungsi keanggotaan **Penghasilan Orang Tua** (`mf_penghasilan.png`)
- Kurva fungsi keanggotaan **Kelayakan** (`mf_kelayakan.png`)
- Ilustrasi agregasi & titik *centroid* $z^*$ (`centroid_m03.png`)
- Grafik batang penerima terbaik (`top_10_beasiswa.png`)
