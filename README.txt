TUGAS BESAR REASONING - FUZZY SYSTEMS
Kasus 2: Seleksi Beasiswa UKT
Mata Kuliah Kecerdasan Buatan - S1 Data Sains - Semester Ganjil 2026/2027
======================================================================

Kelompok : [isi nomor kelompok]
Kelas    : [isi kelas]
Anggota  :
  1. Andeshyta Sugiharto          - 108102500046
  2. Nadya Rahmawati              - 108102530009
  3. Reshanny Hanjun Anggraeni    - 108102530012

----------------------------------------------------------------------
1. ISI FOLDER
----------------------------------------------------------------------
  fuzzy_beasiswa.py   Program utama (baca data, fuzzification, inferensi,
                      defuzzification, simpan output)
  beasiswa_ukt.xlsx   Data input: 50 pendaftar (ID, IPK, Penghasilan
                      orang tua dalam juta rupiah/bulan)
  peringkat.xlsx      Output: 10 pendaftar terbaik (dibuat otomatis
                      setiap program dijalankan)
  Readme.txt          Petunjuk ini

----------------------------------------------------------------------
2. KEBUTUHAN
----------------------------------------------------------------------
  - Python 3.8 atau lebih baru
  - Library: pandas dan openpyxl (hanya untuk membaca/menulis file Excel)

  Instalasi library:
      pip install pandas openpyxl

  Catatan: program TIDAK memakai library fuzzy (scikit-fuzzy, simpful,
  dsb). Fuzzification, inferensi, dan defuzzification ditulis sendiri.

----------------------------------------------------------------------
3. CARA MENJALANKAN
----------------------------------------------------------------------
  1. Letakkan fuzzy_beasiswa.py dan beasiswa_ukt.xlsx pada folder yang
     sama.
  2. Buka terminal / Command Prompt pada folder tersebut.
  3. Jalankan perintah:
         python fuzzy_beasiswa.py
  4. Program menampilkan 10 data terbaik di layar dan menyimpannya ke
     peringkat.xlsx pada folder yang sama.

  Menjalankan di Google Colab:
  1. Unggah beasiswa_ukt.xlsx ke Colab (ikon folder di panel kiri, atau
     jalankan: from google.colab import files; files.upload()).
  2. Salin seluruh isi fuzzy_beasiswa.py ke satu sel kode, lalu jalankan.
  3. Unduh hasil dengan: files.download("peringkat.xlsx")

----------------------------------------------------------------------
4. RINGKASAN METODE
----------------------------------------------------------------------
  Model            : Mamdani
  Input            : IPK dan Penghasilan orang tua (juta rupiah/bulan)
  Output           : Skor kelayakan 0-100 (makin besar makin layak)
  Nilai linguistik : IPK            -> Rendah, Cukup, Tinggi
                     Penghasilan    -> Rendah, Menengah, Tinggi,
                                       SangatTinggi
                     Kelayakan      -> Rendah, Sedang, Tinggi, SangatTinggi
  Fungsi anggota   : Segitiga dan trapesium
  Rule             : 12 aturan IF-THEN (semua kombinasi IPK x Penghasilan)
  Operator AND     : min
  Agregasi rule    : max
  Defuzzification  : Centroid (integrasi numerik, langkah 0,05 pada
                     semesta 0-100)

----------------------------------------------------------------------
5. FUNGSI PADA PROGRAM
----------------------------------------------------------------------
  baca_data()        Membaca data dari file Excel
  fuzzifikasi()      Mengubah nilai crisp menjadi derajat keanggotaan
  inferensi()        Menghitung kekuatan tiap aturan (Mamdani)
  defuzzifikasi()    Menghitung skor dengan metode centroid
  simpan_output()    Menyimpan 10 data terbaik ke peringkat.xlsx
  Fungsi bantu       trapesium(), segitiga(), derajat(), hitung_skor(),
                     urutkan(), main()

----------------------------------------------------------------------
6. ATURAN PENGURUTAN
----------------------------------------------------------------------
  Data diurutkan dari skor terbesar. Jika skor sama (selisih < 0,000001):
    1) penghasilan orang tua yang lebih kecil didahulukan,
    2) kemudian IPK yang lebih tinggi.

----------------------------------------------------------------------
7. FORMAT OUTPUT (peringkat.xlsx)
----------------------------------------------------------------------
  Peringkat | ID | IPK | Penghasilan orang tua (juta rupiah/bulan) |
  Skor (hasil defuzzification)