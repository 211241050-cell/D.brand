# SuaraBrand: Dashboard Analisis Sentimen Brand

![Logo SuaraBrand](img/logo-suarabrand.svg)

*Dengar suara pelanggan, ambil keputusan tepat.*

Dashboard interaktif untuk membandingkan sentimen komentar media sosial pada empat brand: **Photomatics, Haus, Mixue, KFC**. Tugas kelompok mata kuliah Strategy Brand Communication, Universitas Dian Nusantara.

| Anggota | NIM | Brand |
|---|---|---|
| Muhammad Bainal Ikhwan | 211241049 | Photomatics |
| Fransisco | 211241050 | Haus |
| Wafii Fitzarthur Athadzar | 211241052 | Mixue |
| Natalia Thabelita | 211241188 | KFC |

> **Penting:** `data.csv` di repositori ini awalnya adalah **data dummy** (1.000 komentar buatan untuk tiap brand, total 4.000, bukan hasil penelitian). Ganti dengan data scraping asli sebelum dikumpulkan, lalu ubah `DATA_DUMMY` menjadi `false` (lihat bagian 5).

## 1. Isi repositori

```
index.html   satu file berisi HTML, CSS, JavaScript (Chart.js dan PapaParse dari CDN)
data.csv     komentar yang sudah dirapikan dan dianonimkan (awalnya dummy: 1.000 komentar per brand)
README.md    petunjuk ini
img/         logo-suarabrand.svg (logo dashboard) dan logo brand yang dianalisis: photomatics.png, haus.jpg, mixue.jpg, kfc.jpg
```

`index.html`, `data.csv`, `README.md`, dan folder `img` harus berada di **folder paling luar** repositori, bukan di dalam folder pembungkus. Jangan lupa mengunggah folder `img`, kalau tidak logo tidak tampil (dashboard tetap jalan). Kalau `index.html` ada di dalam folder, Vercel menampilkan 404.

## 2. Format data.csv

Kolom wajib, urutan bebas, nama kolom huruf kecil. Modul PPT memakai lima kolom (tanggal, platform, teks, likes, url_video) untuk satu brand. Karena dashboard ini membandingkan empat brand, ditambah satu kolom `brand`:

| Kolom | Isi | Contoh |
|---|---|---|
| brand | Photomatics, Haus, Mixue, atau KFC (huruf besar/kecil bebas) | Haus |
| tanggal | `YYYY-MM-DD` (format `DD/MM/YYYY` juga dikenali) | 2026-10-14 |
| platform | TikTok, YouTube, Instagram, dst. | TikTok |
| teks | Isi komentar. Beri tanda kutip bila ada koma | "enak banget, murah" |
| likes | Angka | 25 |
| url_video | Tautan `http://` atau `https://` | https://www.tiktok.com/... |

**Nama kolom yang dikenali.** Dashboard menyamakan nama kolom dari Apify/Sheets: `comment`, `komentar`, atau `text` dibaca sebagai `teks`; `url video` atau `url` sebagai `url_video`; `date` sebagai `tanggal`; huruf besar/kecil diabaikan.

**File satu brand tanpa kolom `brand`** (misalnya file masing-masing anggota) boleh langsung diunggah. Dashboard mengambil nama brand dari nama file (`haus_indonesia.csv` dibaca sebagai Haus). Bila nama file tidak menyebut brand, dashboard menanyakan brand-nya. Mengunggah file satu brand hanya mengganti data brand itu, data brand lain tetap. Untuk file gabungan, pakai kolom `brand`.

Duplikat persis (brand, tanggal, teks, dan URL sama) dibuang otomatis dan jumlahnya ditampilkan.

**Jangan ikut menyimpan nama pengguna, foto profil, atau ID akun komentator** (UU PDP No. 27/2022). Kolom di luar daftar di atas tidak dipakai, dan dashboard memberi peringatan bila mendeteksi kolom identitas pada file yang diunggah. Hapus kolom itu dari file sebelum di-commit ke GitHub.

Baris dengan brand tidak dikenal, tanggal salah, atau teks kosong dilewati. Jumlahnya ditampilkan di dashboard. Simpan file sebagai **UTF-8**.

## 3. Cara kerja analisis sentimen (untuk presentasi)

Metode: **berbasis kamus kata**.

1. Teks diubah ke huruf kecil, tanda baca dibuang, lalu dipecah per kata. "worth it" disatukan menjadi `worthit`.
2. Tiap kata dicek di kamus: kata positif bernilai +1, kata negatif bernilai -1 (kamus: 75 kata positif, 68 kata negatif, termasuk slang seperti *mantul, zonk, worth it, nagih, ampas, kemahalan*).
3. **Negasi** (`tidak, tak, gak, ga, nggak, ngga, enggak, bukan, belum, jangan, kurang`) membalik nilai kata sentimen di 1 sampai 2 kata sesudahnya. Contoh: "gak enak" menjadi negatif, "tidak mahal" menjadi positif. Pembalikan berhenti bila bertemu kata sentimen lain.
4. Skor dijumlahkan. **Skor > 0 positif, < 0 negatif, = 0 netral** (tidak ada kata kamus, atau positif dan negatif seimbang).
5. **Net sentiment score** = (positif − negatif) ÷ total × 100.

Kelemahan yang perlu ditulis di laporan: kata di luar kamus dianggap netral, sarkasme tidak terdeteksi ("lama banget, mantap sekali"), kalimat campuran seperti "mahal tapi worth it" menjadi netral, dan kata ambigu (misalnya "cepat" di "gak enak, cepat cair") dapat salah arah.

Gunakan kotak **Uji kalimat** di dashboard untuk mendemonstrasikan negasi saat presentasi.

### Uji ketepatan (sesuai modul)
Di dashboard ada bagian **Uji ketepatan sentimen**: klik **Ambil komentar acak** (30, 50, atau 100 komentar dari brand terpilih), beri label manusia di tiap baris, dan dashboard menghitung akurasi = label sama ÷ jumlah komentar. Modul meminta 30 komentar dan akurasi minimal 70%; rubrik dosen meminta 50 sampai 100 komentar. Di bawah 70%, tambahkan slang ke kamus lalu uji lagi. Catat hasilnya di laporan.

## 4. Menjalankan secara lokal

Browser sering memblokir pembacaan `data.csv` bila `index.html` dibuka dengan klik ganda (`file://`). Pilih salah satu:

- **VS Code:** pasang ekstensi *Live Server*, klik kanan `index.html`, pilih *Open with Live Server*.
- **Python:** buka terminal di folder proyek, jalankan `python -m http.server 8000`, lalu buka `http://localhost:8000`.
- **Tanpa server:** buka `index.html` langsung, lalu klik **Unggah CSV** dan pilih `data.csv`.

Koneksi internet diperlukan untuk memuat Chart.js, PapaParse, dan font dari CDN.

## 5. Mengganti data dummy dengan data asli

1. Gabungkan data keempat anggota ke satu `data.csv` (satu kolom `brand` membedakan datanya).
2. Bersihkan: buang spam, duplikat, komentar kosong, dan komentar di luar topik. **Catat jumlah yang dibuang** untuk laporan.
3. Samarkan data pribadi (nomor telepon, alamat). Jangan menaruh token API atau password di file apa pun.
4. Di `index.html`, cari `const DATA_DUMMY = true;` dan ubah menjadi `false`. Banner "Data dummy" akan hilang.

Rubrik meminta minimal 150 komentar relevan per dataset, kamus minimal 60 kata positif dan 60 kata negatif, serta pemeriksaan manual 50 sampai 100 komentar.

Menambah kata kamus: di `index.html`, buka bagian `// ===== 2. KAMUS SENTIMEN`, lalu tambahkan kata (huruf kecil, dipisah spasi) di dalam teks `POS` atau `NEG`.

## 6. Deploy ke GitHub

1. Buat repositori baru di github.com (mis. `dashboard-sentimen-brand`), tanpa README awal.
2. Di terminal, dari folder proyek:

```bash
git init
git add index.html data.csv README.md
git commit -m "Dashboard analisis sentimen brand"
git branch -M main
git remote add origin https://github.com/USERNAME/dashboard-sentimen-brand.git
git push -u origin main
```

Tanpa terminal: buka repositori di GitHub, klik **Add file → Upload files**, seret ketiga file, lalu **Commit changes**.

## 7. Deploy ke Vercel

1. Masuk ke vercel.com dengan akun GitHub.
2. Klik **Add New → Project**, pilih repositori tadi, klik **Import**.
3. *Framework Preset*: **Other**. Kosongkan *Build Command* dan *Output Directory*, lalu klik **Deploy**.
4. Setelah selesai, Vercel memberi tautan seperti `https://dashboard-sentimen-brand.vercel.app`. Setiap `git push` berikutnya otomatis memperbarui situs.

Kumpulkan ke dosen: **tautan repositori GitHub** dan **tautan situs Vercel**.

## 8. Kata kunci dan scraping (sebelum data masuk dashboard)

Alur modul: kata kunci, uji, Apify, rapikan di Google Sheets, dashboard. Usulan awal kata kunci (cek ulang di TikTok sebelum dipakai):

| Brand | Kata kunci | Jebakan yang perlu dicek |
|---|---|---|
| Photomatics | "photomatics", "photomatics photobox" | nama sejenis atau penulisan berbeda |
| Haus | "haus indonesia", "es kopi haus", "haus boba" | "haus" sendirian berarti kehausan, jangan dipakai sendiri |
| Mixue | "mixue", "es krim mixue" | resep tiruan, review yang menyebut brand lain |
| KFC | "kfc", "kfc delivery", "kfc crispy" | resep "ayam ala kfc" menyebut merek, bukan opini |

**Uji 10 menit per kata kunci:** cari di TikTok (mode penyamaran), periksa 20 video teratas, hitung berapa yang benar-benar membicarakan brand. Minimal 15 dari 20: pakai; kurang dari itu: perbaiki kata kunci. Simpan hasil uji ini, karena termasuk bahan yang dikumpulkan.

Saat scraping di Apify, isi batas hasil (sekitar 20 video dan 50 komentar per video) dan hanya unduh kolom: teks, waktu, jumlah like, URL video. Tempel hasil keempat brand ke satu sheet, tambahkan kolom `brand`, seragamkan tanggal ke `YYYY-MM-DD`, hapus duplikat, spam, dan komentar kosong, lalu unduh sebagai `data.csv`.

## 9. Fitur

- Dropdown brand (Semua Brand, Photomatics, Haus, Mixue, KFC); klik kartu brand juga memfilter.
- Kotak angka: total komentar, positif, netral, negatif (jumlah dan persen), net sentiment score.
- Grafik: donat proporsi sentimen, batang perbandingan antar brand, tren (harian/mingguan/bulanan), 10 kata terbanyak.
- Tabel perbandingan per platform.
- Narasi otomatis dengan pola modul (temuan, dugaan, rekomendasi, keterbatasan) dan narasi per bulan.
- Uji ketepatan sentimen (label manusia lawan label mesin).
- Tabel komentar dengan kotak cari dan filter sentimen.
- Unggah CSV (tombol selalu tersedia, juga jalan bila `data.csv` gagal dimuat).
- Uji kalimat untuk memeriksa kamus dan negasi.

## 10. Branding

Logo keempat brand yang dianalisis (Photomatics, Haus, Mixue, KFC) milik masing-masing pemilik merek dan dipakai di kartu brand dan tabel hanya untuk keperluan akademik. Identitas dashboard sendiri tetap SuaraBrand di bawah ini.

- **Nama:** SuaraBrand
- **Tagline:** "Dengar suara pelanggan, ambil keputusan tepat." (6 kata)
- **Logo:** gelembung komentar berisi tiga batang: hijau (positif), abu-abu (netral), merah (negatif), di atas kotak biru. Logo dibuat sendiri sebagai SVG di header `index.html`. Gelembung menandakan komentar pelanggan, tiga batang menandakan tiga kategori sentimen, dan warnanya sama dengan warna grafik dashboard.

Tambahkan penjelasan alasan bentuk dan warna ini ke laporan Anda.

## 11. Yang dikumpulkan

Modul P14 (slide 23) dan rubrik dosen menyebut hal yang sedikit berbeda. Siapkan gabungannya:

1. Tautan situs Vercel (`.vercel.app`) yang bisa dibuka.
2. Tautan repositori GitHub (tanpa token, data anonim).
3. Daftar kata kunci beserta hasil uji 20 video.
4. Hasil uji akurasi (30 sampai 100 komentar acak).
5. Laporan: modul menyebut 2 halaman (temuan, dugaan, rekomendasi, keterbatasan), sedangkan rubrik menyebut 3 sampai 5 halaman (sumber data, cara membersihkan, kelemahan kamus, alasan desain logo). Tanyakan ke dosen mana yang dipakai. Menyusun satu laporan yang memuat semuanya aman untuk keduanya.
6. Demo sekitar 10 menit. Setiap anggota harus bisa menjelaskan satu fungsi di kode, misalnya `analisis()` dan `adaNegasi()`, karena kode ini dibuat dengan bantuan AI (vibe coding) dan rubrik menilai pemahaman Anda.

## 12. Bila ada masalah

| Gejala | Penyebab paling mungkin | Jalan keluar |
|---|---|---|
| Vercel menampilkan 404 | `index.html` ada di dalam folder | Pindahkan ke folder paling luar repo |
| Dashboard kosong, muncul pesan merah | `data.csv` tidak terbaca | Pakai Live Server, atau klik Unggah CSV |
| Grafik tren kosong | Format tanggal tidak seragam | Seragamkan `YYYY-MM-DD` |
| Dashboard tidak berubah setelah upload | Belum di-commit | Cek tab Deployments di Vercel |
| Angka total berbeda dengan jumlah baris di Sheets | Baris dilewati (brand/tanggal/teks tidak valid) | Lihat pesan hijau di atas dashboard |

## 13. Fitur tambahan dan kesesuaian dengan rubrik

| Rubrik | Yang tersedia di dashboard |
|---|---|
| A. Data | Pembersihan otomatis dan tercatat: duplikat, komentar tanpa huruf (hanya emoji/angka), spam tautan, baris tidak valid. Nomor telepon dan email disamarkan. Tabel **Catatan data** merangkum semuanya per file. Isi `DATA_INFO` di kode untuk sumber dan tanggal pengambilan. |
| B. Sentimen | Kamus 75 positif dan 68 negatif, negasi, kotak **Uji kalimat**, **Uji ketepatan** 30/50/100 komentar. Kata yang sering salah ditawarkan untuk ditambah ke kamus (tombol + positif / + negatif), lalu semua komentar dihitung ulang. |
| C. Fungsi | Kotak angka, tren, donat, 10 kata, tabel dengan cari dan filter, dropdown dan tombol brand, narasi per periode (mingguan, bulanan, tahunan), unggah CSV. Tombol **Unduh hasil** mengunduh komentar beserta label sentimen. |
| D. Tampilan | Responsif di HP, tema berbeda untuk tiap brand, animasi (angka naik, kartu muncul, latar bergerak). Animasi otomatis mati bila perangkat memilih "kurangi gerakan". |
| E. Kode | Satu `index.html`, komentar berbahasa Indonesia, teks komentar dipasang dengan `textContent`, hanya tautan http/https yang bisa diklik. |
| F. Narasi | Temuan (dengan contoh komentar), dugaan, rekomendasi, keterbatasan, dan perbandingan antar platform bila ada lebih dari satu platform. |
| H. Branding | `img/logo-suarabrand.svg`, nama SuaraBrand, tagline di header dan README. |

Catatan: komentar yang berisi tautan dianggap spam dan dibuang. Bila Anda ingin mempertahankannya, hapus baris `spam` di fungsi `muatBaris`.

## 14. Animasi

Di dasar header ada adegan hidup berisi orang-orang yang bergerak. Adegan berganti sesuai brand yang dipilih dan menggantikan animasi latar header yang lama:

- **Photomatics:** orang memotret diri berlatar kota Jakarta (Monas, gedung-gedung, bus Transjakarta). Ada yang swafoto sendiri, berdua, satu keluarga dengan kamera tripod, dan satu rombongan besar. Tiap kelompok masuk, berpose, hitung mundur 3-2-1, kilat, melompat dan bersorak, melihat hasil foto, lalu pergi. Di layar lebar ada photobox Photomatics yang mencetak strip foto. Di HP, empat jenis foto tampil bergantian.
- **KFC:** koki menggoreng ayam, kasir dan pengemas melayani, pelanggan antre lalu makan di tempat atau membawa pulang.
- **Mixue:** salju turun, anak-anak sampai orang dewasa berjalan dan berlari sambil menikmati es krim cone, antre di kios, dan duduk di bangku.
- **Haus:** pesta minuman dengan DJ, dari pagi sampai malam. Saat hujan ada yang berpayung dan ada yang berlari ke tenda teduh.
- **Semua Brand:** pejalan kaki di Jakarta membawa gelas Haus, es krim Mixue, ayam KFC, dan foto Photomatics.

Judul bergerak huruf demi huruf, kartu brand terpilih dikelilingi cincin yang berputar, dan transisi antar brand memakai tirai berisi logo. Logo tidak dianimasikan dan tidak ada efek yang mengikuti kursor. Semua animasi otomatis mati bila perangkat memilih "kurangi gerakan".

## 15. Unggah CSV per brand (perilaku terbaru)

- Mengunggah file satu brand (misalnya `haus_indonesia_csv.csv`) **hanya mengganti data brand itu**. Data brand lain tidak dihapus, dan dashboard otomatis pindah ke brand yang diunggah.
- Brand diambil dari kolom `brand`, atau dari nama file bila kolom itu tidak ada. Bila nama file tidak menyebut brand, dashboard menanyakan brand-nya.
- Banner kuning menyebut brand mana yang masih memakai data dummy dan mana yang sudah data asli. Bila semua brand sudah data asli, banner hilang.
- Kolom cari dan filter sentimen pada tabel direset setiap ganti brand.
- Tabel **Catatan data** mencatat sumber file, jenis data (Dummy/Asli), dan jumlah yang dibuang untuk tiap brand.

## 16. Catatan kompatibilitas

Dashboard diuji di Chromium pada 10 ukuran layar (HP 320 sampai 414 px, HP landscape, tablet, laptop 1280 dan 1440, monitor 1920): tanpa geser samping, tanpa teks terpotong, grafik tidak kosong, dan tetap normal setelah layar diputar atau ukuran jendela berubah. Tabel komentar di HP berbentuk kartu ringkas dan menampilkan 40 komentar per tahap lewat tombol "Tampilkan komentar lagi".

## 17. Tagline brand dan panggung animasi

Saat satu brand dipilih, tagline brand tampil di bawah judul header:

| Brand | Tagline | Keterangan |
|---|---|---|
| Photomatics | "Jepret sendiri, kenangan sendiri." | Tagline kreatif untuk dashboard ini. Slogan resmi tidak ditemukan. |
| Haus | "Semua berhak minum enak" | Tagline resmi brand. |
| Mixue | "I love you, you love me, Mixue Ice Cream & Tea" | Slogan resmi brand. |
| KFC | "Jagonya Ayam!" | Tagline KFC Indonesia. |

Ubah atau perbaiki tagline di bagian `BRANDS` pada `index.html` (properti `tagline` dan `resmi`).

Adegan orang di dasar header (bagian 14) menampilkan:

- **KFC:** koki menggoreng ayam (keranjang naik-turun, minyak bergelembung), kasir dan pengemas menyerahkan pesanan, pelanggan antre lalu makan di tempat atau membawa pulang.
- **Mixue:** salju turun, orang berbagai usia berjalan dan berlari sambil menikmati es krim cone.
- **Haus:** pesta minuman dengan siklus pagi, siang, sore, malam. Saat hujan, sebagian orang berpayung dan sebagian berlari ke tenda teduh.

Semua gambar orang dibuat dari bentuk sederhana lewat kode, tanpa file gambar tambahan.
