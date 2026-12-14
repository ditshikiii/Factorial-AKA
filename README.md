# Faktorial Iteratif vs Rekursif: Susunan Formasi Pemain Sepak Bola

Tugas Besar **Analisis Kompleksitas Algoritma** (CII2C2), Semester Ganjil 2026/2027
Program Studi S1 Informatika, Telkom University Surabaya

Menghitung **banyaknya kemungkinan susunan formasi**: 11 posisi di lapangan diisi dari **N pemain yang tersedia**, dengan skala N bersumber dari dataset FIFA17. Perhitungan memakai algoritma faktorial **iteratif** dan **rekursif**, lalu running time keduanya dibandingkan dengan analisis kompleksitas teoretisnya.

| | |
|---|---|
| **Topik** | Faktorial |
| **Domain studi kasus** | Olahraga (sepak bola) |
| **Persoalan** | P(N, 11) = N! / (N − 11)! |
| **Bahasa algoritma** | C++ (dikompilasi ke WebAssembly dan sebagai program konsol) |
| **Antarmuka** | Web satu halaman (HTML, CSS, JavaScript) |
| **Dataset** | [FIFA Player Stats Database (Kaggle)](https://www.kaggle.com/datasets/bryanb/fifa-player-stats-database), berkas `FIFA17_official_data.csv` |
| **Dosen pengampu** | Affifah Mutiara Pertiwi, S.Kom., M.Cs. |

## Anggota kelompok

Kelas IF-05-04

| No. | Nama | NIM |
|---|---|---|
| 1 | Moreno Maheswara Anggoro | 108072500044 |
| 2 | Auzan Aditya F | 108072500004 |
| 3 | Arian Zakky Choiruli | 108072500051 |

## Studi kasus

Pelatih memiliki N pemain dan harus memilih 11 orang untuk 11 posisi formasi. Posisi pertama dapat diisi N pemain, posisi kedua N − 1 pemain, dan seterusnya sampai posisi ke-11:

```
P(N, 11) = N × (N − 1) × … × (N − 10) = N! / (N − 11)!
```

- Bentuk formasi (4-3-3, 4-4-2, 3-5-2) tidak mengubah hasil, karena semuanya memiliki 11 posisi berbeda.
- Contoh: N = 11 → 11! = 39.916.800. N = 28 (median ukuran skuad) → 857.180.548.224.000.
- Dataset FIFA17 (17.560 pemain, 632 klub, 18–33 pemain per klub) dipakai sebagai sumber skala N: satu tim, satu skuad, sampai seluruh pemain.
- Asumsi: setiap pemain dapat mengisi posisi mana saja, dan satu pemain hanya menempati satu posisi.

Cara menghitung (sama untuk kedua algoritma, hanya alurnya berbeda): hitung N! lalu bagi dengan (N − 11)! (membagi berturut-turut dengan 2, 3, …, N − 11). Karena hasil antara sangat besar (40.000! punya 166.714 digit), bilangan disimpan sebagai larik berbasis 10⁹ yang setiap elemennya menyimpan 9 digit.

## Algoritma

**Iteratif**

```
FUNCTION faktorialIteratif(N)
    hasil ← 1
    FOR i ← 2 TO N DO
        hasil ← hasil × i
    RETURN hasil

FUNCTION susunanIteratif(N)
    hasil ← faktorialIteratif(N)       // N!
    FOR i ← 2 TO N − 11 DO
        hasil ← hasil ÷ i              // dibagi (N − 11)!
    RETURN hasil
```

**Rekursif**

```
FUNCTION faktorialRekursif(N)
    IF N ≤ 1 THEN RETURN 1
    RETURN N × faktorialRekursif(N − 1)

FUNCTION bagiFaktorialRekursif(hasil, m)     // hasil ÷ m!
    IF m ≤ 1 THEN RETURN hasil
    RETURN bagiFaktorialRekursif(hasil, m − 1) ÷ m

FUNCTION susunanRekursif(N)
    RETURN bagiFaktorialRekursif(faktorialRekursif(N), N − 11)
```

Kode lengkap ada di [`3_Kode_Sumber/src/faktorial.cpp`](3_Kode_Sumber/src/faktorial.cpp). Perkalian dan pembagian bilangan besar memakai fungsi yang sama untuk kedua algoritma, sehingga perbandingannya adil.

## Analisis kompleksitas

- **Ukuran masukan:** N (jumlah pemain tersedia; jumlah posisi tetap 11)
- **Operasi dasar:** perkalian dan pembagian di dalam perulangan atau rekursi
- **Best / average / worst case:** sama, karena tidak ada kondisi berhenti lebih awal

| | Iteratif | Rekursif | Cara langsung (pembanding) |
|---|---|---|---|
| Jumlah operasi dasar | 2N − 13 ∈ Θ(N) | 2N − 13 ∈ Θ(N) | 10 ∈ Θ(1) |
| Operasi digit | Θ(N² log N) | Θ(N² log N) | Θ(1) |
| Ruang tambahan | O(1) | O(N) (call stack) | O(1) |

Relasi rekurensi rekursif: F(N) = F(N − 1) + 1 dengan F(1) = 0, diselesaikan dengan substitusi mundur sehingga F(N) = N − 1. Sama untuk tahap pembagian, sehingga C(N) = (N − 1) + (N − 12) = 2N − 13.

Model Θ(N) menganggap tiap perkalian berbiaya tetap. Kenyataannya panjang bilangan hasil ikut membesar, sehingga waktu nyata mengikuti model operasi digit Θ(N² log N).

## Fitur aplikasi

- **Hitung formasi:** isi satu atau beberapa nilai N (11 sampai 40.000) atau pilih dari dataset, pilih formasi untuk tampilan lapangan, lalu lihat banyak susunan, rincian pilihan per posisi, waktu tiap algoritma, dan contoh susunan dengan nama pemain dataset.
- Pilihan algoritma: iteratif, rekursif, atau keduanya.
- Preset ukuran input: dari dataset FIFA17, standar tugas, dan uji batas memori.
- Tabel perbandingan running time, bisa disalin sebagai CSV.
- Grafik running time (skala log-log dan linear).
- Uji batas memori: menunjukkan titik ketika rekursif gagal karena stack overflow.
- Papan skor yang menampilkan skor akhir setelah 3 putaran pengujian.
- Panduan dan penjelasan istilah untuk pengguna awam.

## Ringkasan hasil pengujian

Diukur di Chromium 158 (Intel Xeon 2,30 GHz, 2 vCPU, 7,8 GB RAM, Ubuntu 24.04). Setiap N dijalankan minimal 300 ms per algoritma dengan pemanasan 200 ms, 3 putaran, lalu diambil median. Data lengkap ada di [`4_Data_Pengujian/`](4_Data_Pengujian/).

| N | Iteratif (ms) | Rekursif (ms) | Cara langsung (ms) |
|---|---|---|---|
| 11 | 0,000200 | 0,000218 | 0,000230 |
| 28 | 0,000564 | 0,000581 | 0,000210 |
| 100 | 0,005473 | 0,005198 | 0,000198 |
| 1.000 | 1,318860 | 1,358371 | 0,000259 |
| 10.000 | 191,6 | 193,05 | 0,000233 |
| 17.560 (seluruh dataset) | 656,8 | 643,5 | 0,000223 |
| 25.000 | 1.347,2 | stack overflow | 0,000233 |
| 40.000 | 3.590,5 | stack overflow | 0,000225 |

Temuan utama:

1. **Kelas kompleksitas sama.** Kurva iteratif dan rekursif hampir berimpit. Saat N naik dari 1.000 ke 10.000, waktu iteratif naik ×145,3 dan rekursif ×142,1, mendekati prediksi Θ(N² log N) (×138,3) dan jauh dari Θ(N) (×10). Kemiringan kurva log-log iteratif pada N = 100 sampai 10.000 adalah 2,27.
2. **Selisih waktu tidak bermakna.** Rasio rekursif terhadap iteratif berkisar 0,86–1,09 untuk N kecil dan 0,98–1,02 untuk N besar, masih dalam derau pengukuran.
3. **Perbedaan nyata ada di memori.** Di peramban, rekursif gagal mulai N = 25.000 (N terbesar yang berhasil ± 24.964), sedangkan iteratif tetap berhasil sampai 40.000. Pada program konsol dengan stack 256 KB, rekursif sudah gagal di N = 17.560, dan dengan 128 KB gagal mulai N = 10.000 ([`batas_stack_rekursif.csv`](4_Data_Pengujian/batas_stack_rekursif.csv)).
4. **Pemilihan algoritma lebih berpengaruh daripada iteratif vs rekursif.** Menghitung P(N, 11) langsung dengan 11 suku tetap ± 0,00022 ms untuk semua N, sedangkan lewat faktorial penuh mencapai 656,8 ms pada N = 17.560 (± 2.941.000 kali lebih lambat).

**Kesimpulan:** algoritma iteratif lebih sesuai untuk studi kasus ini. Alasannya bukan karena rekursif lebih lambat, melainkan karena iteratif tidak bergantung pada ukuran call stack.

## Struktur repositori

```
.
├── 1_Laporan/
│   ├── Laporan_Tugas_Besar_AKA_Faktorial_Formasi_Pemain.docx
│   └── Laporan_Tugas_Besar_AKA_Faktorial_Formasi_Pemain.pdf
├── 2_Aplikasi/
│   └── Aplikasi_Hitung_Formasi.html     # aplikasi versi satu berkas, buka langsung di peramban
├── 3_Kode_Sumber/
│   ├── index.html                       # halaman aplikasi
│   ├── css/style.css                    # tampilan
│   ├── js/app.js                        # antarmuka, pengukuran waktu, tabel, grafik
│   ├── js/data-pemain.js                # nama pemain FIFA17 (hasil olah_dataset.py)
│   ├── js/faktorial-wasm.js             # C++ dalam bentuk WebAssembly (hasil build.sh)
│   ├── src/faktorial.cpp                # ALGORITMA: faktorial iteratif dan rekursif (C++)
│   ├── wasm/faktorial.wasm              # hasil kompilasi C++ ke WebAssembly
│   ├── scripts/olah_dataset.py          # pengolah dataset FIFA17
│   ├── build.sh                         # kompilasi C++ ke WebAssembly
│   └── README.md                        # petunjuk khusus kode sumber
├── 4_Data_Pengujian/
│   ├── hasil_peramban_3_putaran.csv     # hasil di peramban (3 putaran, median)
│   ├── hasil_program_konsol_median.csv  # hasil program konsol C++
│   ├── batas_stack_rekursif.csv         # batas stack rekursif pada berbagai ukuran stack
│   ├── info_peramban.txt                # spesifikasi dan metode pengukuran
│   ├── grafik_running_time.png
│   └── grafik_pembanding_cara_langsung.png
└── README.md
```

## Cara menjalankan

**Aplikasi web.** Buka `2_Aplikasi/Aplikasi_Hitung_Formasi.html` (satu berkas, tanpa instalasi dan tanpa koneksi internet), atau buka `3_Kode_Sumber/index.html` dengan Chrome, Edge, atau Firefox.

**Program konsol C++.** File C++ yang sama dapat dikompilasi sebagai program biasa:

```bash
cd 3_Kode_Sumber
g++ -O2 -std=c++17 src/faktorial.cpp -o faktorial
./faktorial                  # ukuran input bawaan
./faktorial 11 33 1000       # nilai N sendiri (minimal 11)
```

Hasil dicetak sebagai tabel CSV dengan pemisah titik koma.

**Kompilasi ulang ke WebAssembly** (butuh `clang++` dan `wasm-ld`, yaitu paket `clang` dan `lld`):

```bash
cd 3_Kode_Sumber
./build.sh
```

**Mengolah ulang dataset** (butuh `pandas`; berkas CSV diunduh dari Kaggle):

```bash
cd 3_Kode_Sumber
python scripts/olah_dataset.py path/ke/FIFA17_official_data.csv
```

## Deploy (opsional)

Aplikasi berupa berkas statis. Dengan GitHub Pages (Settings → Pages → Deploy from a branch → `main`, folder `/ (root)`), aplikasi dapat dibuka di `https://<username>.github.io/<nama-repo>/3_Kode_Sumber/` setelah beberapa menit.

## Keterbatasan

- Batas kedalaman rekursi ditentukan oleh peramban dan perangkat, jadi N terbesar yang berhasil bisa berbeda di tempat lain.
- Seluruh pengukuran dilakukan di satu mesin cloud, sehingga angka mutlaknya akan berbeda di perangkat lain. Yang konsisten adalah pola pertumbuhan dan perbandingan antar algoritma.
- Untuk N kecil (11 sampai 33), waktu didominasi biaya tetap pemanggilan fungsi C++ dari JavaScript (± 0,0002 ms), sehingga selisih kedua algoritma tidak terukur andal.
- Ukuran N seperti 17.560 tidak terjadi di lapangan, dan dipakai sebagai uji skalabilitas.

## Referensi

- Levitin, A. *Introduction to the Design and Analysis of Algorithms*. Pearson.
- Rosen, K. H. *Discrete Mathematics and Its Applications*. McGraw-Hill, 2019.
- Cormen, T. H., dkk. *Introduction to Algorithms*. MIT Press, 2022.
- FIFA Player Stats Database, Kaggle: https://www.kaggle.com/datasets/bryanb/fifa-player-stats-database
- WebAssembly Core Specification: https://webassembly.github.io/spec/core/
- Materi kuliah CII2C2 Analisis Kompleksitas Algoritma, Telkom University.
