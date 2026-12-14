# Susunan Pemain n! — Analisis Kompleksitas Faktorial (Iteratif vs Rekursif)

Tugas Besar **Analisis Kompleksitas Algoritma (CII2C2)**, Semester Ganjil 2026/2027.

Aplikasi web interaktif yang menghitung banyaknya kemungkinan susunan pemain sepak bola menggunakan **faktorial**, lalu membandingkan **running time** algoritma **iteratif** dan **rekursif** secara langsung di browser.

| | |
|---|---|
| **Topik** | Faktorial |
| **Domain studi kasus** | Olahraga (sepak bola) |
| **Kompleksitas teoritis** | O(n) |
| **Dataset konteks** | [FIFA Player Stats Database (Kaggle)](https://www.kaggle.com/datasets/bryanb/fifa-player-stats-database) |
| **Teknologi** | HTML, CSS, JavaScript (BigInt), GSAP 3.12.5 + ScrollTrigger |

> Kelompok: **[isi nama anggota dan NIM]**

---

## 1. Studi kasus

Seorang pelatih memiliki **n pemain** dan **n posisi**. Setiap cara menempatkan pemain ke posisi dihitung sebagai satu susunan.

- Posisi pertama dapat diisi n pemain, posisi kedua n−1 pemain, dan seterusnya sampai posisi terakhir tinggal 1 pilihan.
- Banyaknya susunan = **n × (n−1) × … × 1 = n!**
- Contoh: 11 pemain → 11! = **39.916.800** susunan.

Dataset FIFA dipakai sebagai konteks (jumlah pemain per skuad atau per posisi sebagai ukuran n). Versi saat ini **belum memuat berkas dataset** ke dalam aplikasi. Ukuran input diisi langsung oleh pengguna.

## 2. Algoritma

**Iteratif**

```
function faktorialIteratif(n):
    hasil ← 1
    for i ← 2 to n do
        hasil ← hasil * i
    return hasil
```

**Rekursif**

```
function faktorialRekursif(n):
    if n = 0 return 1
    else return faktorialRekursif(n-1) * n
```

Alasan pemilihan:

- **Faktorial** sesuai untuk menghitung permutasi susunan pemain.
- **Iteratif**: sederhana, memori konstan, aman untuk n besar.
- **Rekursif**: definisinya mengikuti rumus n! = n × (n−1)!, sehingga mudah dibaca dan dijelaskan, tetapi memakai stack.

## 3. Analisis kompleksitas

- **Ukuran input:** n
- **Operasi dasar:** perkalian

| | Iteratif | Rekursif |
|---|---|---|
| Relasi / jumlah | C(n) = Σ(i=2..n) 1 | C(0) = 0, C(n) = C(n−1) + 1 |
| Jumlah perkalian | n − 1 | n |
| Kompleksitas waktu | **O(n)** | **O(n)** |
| Kompleksitas memori | O(1) | O(n) (frame stack) |
| Kasus terbaik / rata-rata / terburuk | O(n) semuanya: jumlah operasi hanya bergantung pada n, bukan isi data | O(n) semuanya |

Catatan teori vs hasil ukur: jumlah perkalian memang linear, tetapi hasil faktorial memanjang sampai puluhan ribu digit (10.000! memiliki 35.660 digit). Akibatnya biaya satu perkalian ikut naik, dan kurva running time hasil ukur melengkung di atas garis linear untuk n besar.

## 4. Fitur aplikasi

Memenuhi 5 fitur minimal pada deskripsi tugas:

1. **Antarmuka utama** — halaman tunggal dengan animasi scroll (GSAP + ScrollTrigger).
2. **Pilihan algoritma** — Iteratif, Rekursif, atau Bandingkan keduanya.
3. **Input size** — ketik ukuran n sendiri (0–20000, maksimal 20 nilai), atau pakai tombol pilihan cepat.
4. **Tabel perbandingan** — running time iteratif vs rekursif, jumlah perkalian, dan jumlah digit n!.
5. **Grafik running time** — dua kurva, skala linear atau log.

Fitur tambahan:

- Walkthrough n = 5 yang berjalan mengikuti scroll (loop iteratif vs tumpukan stack rekursif).
- Simulasi susunan pemain (slider 1–11) dan formasi 4-3-3 animasi di hero.
- Teks "temuan otomatis" yang menghitung rasio pertumbuhan waktu dari hasil ukur.
- Ekspor untuk laporan: salin tabel, unduh CSV, unduh grafik PNG, salin teks analisis.
- Responsif untuk ponsel, tablet, dan desktop; tema terang dan gelap; mendukung `prefers-reduced-motion`.

## 5. Cara pengukuran

- Waktu diukur dengan `performance.now()`, dalam mikrodetik.
- Setiap ukuran n dijalankan berulang (jumlah pengulangan menyesuaikan agar total waktu cukup panjang), diambil rata-rata per pemanggilan, lalu dipilih **yang terbaik dari 3 percobaan**.
- Ada pemanasan satu kali sebelum pengukuran.
- Jika rekursif melebihi batas stack browser (`RangeError`), tabel menampilkan "stack overflow" dan dijelaskan di teks temuan otomatis.

Contoh hasil (Chromium, satu kali uji di lingkungan pengembangan; angkanya bergantung pada perangkat):

| n | Iteratif | Rekursif |
|---|---|---|
| 100 | ± 3 µs | ± 4 µs |
| 1.000 | ± 98 µs | ± 119 µs |
| 10.000 | ± 10,6 ms | ± 12,8 ms |

Ambil data laporan dari perangkat kalian sendiri, bukan dari tabel di atas.

## 6. Menjalankan

Tidak perlu instalasi atau build. Cukup buka `index.html` di browser modern (Chrome, Edge, Firefox, Safari) dengan koneksi internet, karena GSAP dan font dimuat dari CDN:

- GSAP dan ScrollTrigger 3.12.5 dari `cdnjs.cloudflare.com`
- Font Space Grotesk dan JetBrains Mono dari Google Fonts

Atau jalankan server lokal:

```bash
python3 -m http.server 8000
# lalu buka http://localhost:8000
```

### Deploy ke GitHub Pages

1. Unggah `index.html` dan `README.md` ke repositori.
2. Buka **Settings → Pages**.
3. Pada **Build and deployment**, pilih **Deploy from a branch**, branch `main`, folder `/ (root)`.
4. Simpan dan tunggu beberapa menit sampai tautan situs muncul.

## 7. Struktur repositori

```
.
├── index.html   # seluruh aplikasi (HTML, CSS, JavaScript dalam satu berkas)
└── README.md
```

## 8. Keterbatasan

- Batas kedalaman rekursi berbeda di tiap browser dan perangkat. Rekursif sampai n = 10.000 sudah diuji di Chromium; Safari atau Firefox dapat menunjukkan batas yang lebih rendah.
- Hasil running time dipengaruhi beban perangkat dan resolusi timer browser, terutama untuk n yang sangat kecil.
- Dataset FIFA belum dimuat ke dalam aplikasi.

## 9. Referensi

- Levitin, A. *The Design and Analysis of Algorithms*. Pearson Education, 2003.
- Materi kuliah CII2C2 Analisis Kompleksitas Algoritma (Time Complexity, Asymptotic Notation, Mathematical Analysis of Iterative dan Recursive Algorithms), Telkom University.
- FIFA Player Stats Database, Kaggle: https://www.kaggle.com/datasets/bryanb/fifa-player-stats-database
- GSAP: https://gsap.com
