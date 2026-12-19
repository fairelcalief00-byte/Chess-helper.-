<div align="center">

# Chess Helper

**Panel analisis catur untuk chess.com dan lichess.org**
Stockfish berjalan di perangkatmu sendiri. Hint, panah, ulasan game, dan buku pembukaan dalam satu panel.

![Versi](https://img.shields.io/badge/versi-11.9-3fb950)
![Lisensi](https://img.shields.io/badge/lisensi-MIT-blue)
![Platform](https://img.shields.io/badge/platform-Tampermonkey-informational)
![Bahasa](https://img.shields.io/badge/bahasa-ID%20%7C%20EN-lightgrey)

[Bahasa Indonesia](README.md) · [English](README.en.md)

<img src="screenshot-analisis-gelap.png" width="250" alt="Tab Analisis, tema gelap">
<img src="screenshot-analisis-terang.png" width="250" alt="Tab Analisis, tema terang">
<img src="screenshot-setelan-gelap.png" width="250" alt="Tab Setelan">

<sub>Screenshot memakai data contoh.</sub>

</div>

---

## Daftar isi

1. [Tentang](#tentang)
2. [Fitur](#fitur)
3. [Pemasangan](#pemasangan)
4. [Di mana panel aktif](#di-mana-panel-aktif)
5. [Panduan penggunaan](#panduan-penggunaan)
6. [Referensi setelan](#referensi-setelan)
7. [Mesin analisis](#mesin-analisis)
8. [Gaya bermain](#gaya-bermain)
9. [Ulasan game](#ulasan-game)
10. [Privasi dan data](#privasi-dan-data)
11. [Fair play](#fair-play)
12. [Pemecahan masalah](#pemecahan-masalah)
13. [Batasan yang diketahui](#batasan-yang-diketahui)
14. [Riwayat versi](#riwayat-versi)
15. [Catatan untuk pengembang](#catatan-untuk-pengembang)
16. [Kredit](#kredit)
17. [Lisensi](#lisensi)

---

## Tentang

Chess Helper adalah userscript yang menambahkan panel analisis ke chess.com dan lichess.org. Panel ini membaca posisi di papan, menghitungnya dengan Stockfish di browsermu, lalu menampilkan langkah terbaik sebagai panah dan daftar. Hasil analisis tidak dikirim ke server mana pun.

Tujuannya latihan dan belajar: menganalisis posisi, memeriksa game yang sudah selesai, dan bermain melawan komputer dengan bantuan. Panel **sengaja terkunci** di game online lawan manusia (lihat [Fair play](#fair-play)).

## Fitur

**Analisis**
- Hint dengan panah dan sorotan kotak di papan, hingga tiga langkah teratas.
- Skor evaluasi, bar peluang menang, dan variasi lanjutan (PV) lengkap dengan depth dan jumlah nodes.
- Nama pembukaan otomatis dan pemindai celah taktis (bidak menggantung, garpu, ancaman lawan).
- Auto-hint: hint muncul sendiri setiap posisi berubah.
- Tombol "Jalan" dan Main otomatis untuk game lawan komputer di chess.com.

**Mesin**
- Tiga pilihan: Stockfish 10, Stockfish WASM (experimental), dan mesin bawaan yang ringan.
- Enam level kekuatan, dari sekitar 0,25 detik sampai 10 detik per langkah.
- Batas waktu otomatis yang menyesuaikan kecepatan perangkat.
- Kode Stockfish disimpan di cache browser, jadi pemuatan berikutnya cepat.

**Gaya dan buku pembukaan**
- Enam gaya bermain yang memilih di antara langkah bernilai hampir sama, ditambah opsi Skak Terus.
- 24 pembukaan siap pakai (gambit dan klasik, untuk Putih dan Hitam).

**Ulasan game**
- Penilaian setiap langkah: Terbaik, Brilian, Bagus, Ketidaktelitian, Kesalahan, Blunder.
- Akurasi per pemain dan grafik evaluasi yang bisa diketuk.
- Papan mini dengan panah langkah yang dimainkan dan langkah terbaik mesin.
- Ringkasan pembukaan yang dipakai.

**Kenyamanan**
- Tema gelap dan terang, lima warna aksen, Indonesia dan English.
- Panel bisa digeser, diubah ukurannya, dan menempel ke sudut layar (aman untuk layar berponi).
- Preset setelan, cadangan dan pemulihan lewat JSON, serta tombol salin info diagnostik.
- Tur singkat untuk pengguna baru dan pintasan keyboard.

## Pemasangan

### Syarat
- Browser dengan ekstensi **Tampermonkey** (Chrome, Edge, Firefox, Brave, dan browser lain yang mendukungnya, termasuk di Android).
- Koneksi internet saat pertama kali, untuk mengunduh `chess.js` dan Stockfish.

### Langkah
1. Pasang Tampermonkey dari toko ekstensi browsermu.
2. Buka alamat berikut. Tampermonkey akan menampilkan halaman pemasangan:

   ```
   https://github.com/fairelcalief00-byte/chess-helper/releases/latest/download/chess-helper.user.js
   ```
3. Tekan **Install**.
4. Buka chess.com atau lichess.org. Panel **Chess Helper** muncul di pojok layar.

### Update
Tampermonkey mengecek update otomatis dari alamat di atas. Update ditawarkan kalau nomor `@version` di Release terbaru lebih tinggi dari yang terpasang. Kamu juga bisa memaksa pengecekan dari dashboard Tampermonkey.

## Di mana panel aktif

| Situs | Halaman | Status |
|---|---|---|
| chess.com | `/play/computer` (lawan komputer) | Aktif, termasuk Jalan dan Main otomatis |
| chess.com | `/analysis`, `/practice`, `/learn` | Aktif |
| chess.com | Game online lawan orang | **Terkunci** |
| lichess.org | `/analysis`, `/editor`, `/study` | Aktif |
| lichess.org | Game lawan komputer (Stockfish) | Aktif untuk Hint dan panah |
| lichess.org | Game online lawan orang | **Terkunci** |

Di lichess, game lawan komputer dikenali dari nama lawan yang diawali "Stockfish". Tombol Jalan dan Main otomatis hanya tersedia di chess.com.

## Panduan penggunaan

Panel punya lima tab.

**Analisis.** Tekan **Hint** untuk menganalisis posisi saat ini. Hasilnya berupa panah di papan dan daftar langkah dengan skor. Nyalakan **Auto-hint** agar hint muncul sendiri. **Jalan** memainkan langkah terbaik (khusus chess.com lawan komputer). Kalau analisis terasa lama, tekan **Hentikan & pakai hasil sementara**.

**Gaya.** Pilih gaya bermain dan opsi Skak Terus.

**Buku.** Pilih pembukaan. Buku dipakai selama posisi masih sesuai urutan, lalu mesin mengambil alih kalau lawan keluar jalur.

**Ulasan.** Tempel PGN, atau biarkan kosong agar game diambil dari halaman. Pilih ketelitian Cepat atau Dalam, lalu tekan **Mulai ulasan**.

**Setelan.** Semua pengaturan dikelompokkan dalam bagian yang bisa dilipat. Lihat [Referensi setelan](#referensi-setelan).

**Memindahkan panel.** Tahan dan geser judul panel. Ketuk sekali untuk membuka atau menutup. Dekatkan ke sudut layar agar panel menempel. Ubah ukuran dengan pegangan di sudut bawah panel.

**Pintasan keyboard**

| Pintasan | Fungsi |
|---|---|
| `Alt` + `H` | Hint |
| `Alt` + `C` | Buka atau tutup panel |

## Referensi setelan

| Bagian | Pengaturan | Keterangan |
|---|---|---|
| Mesin & kekuatan | Profil cepat | Santai (Seimbang, Lv 2), Standar (Seimbang, Lv 4), Kejar mat (Sekakmat, Lv 5, Skak Terus) |
| | Kekuatan mesin | Level 1 sampai 6 |
| | Mesin | Stockfish, Stockfish WASM (experimental), Bawaan (ringan) |
| Tampilan hasil | Panah di papan | Langkah terbaik dan alternatif |
| | Sorot kotak | Menandai kotak asal dan tujuan |
| | Bar peluang menang | Peluang pihak yang jalan |
| | Celah taktis | Bidak menggantung, garpu, ancaman |
| | Jumlah langkah teratas | 1, 2, atau 3 |
| Lainnya | Batas waktu otomatis | Menyesuaikan waktu mikir dengan kecepatan perangkat |
| | Getar saat hint selesai | Hanya untuk tombol Hint |
| | Mode ringkas | Menyembunyikan ringkasan dan info debug |
| Panel & bahasa | Bahasa | Indonesia atau English |
| | Tema | Gelap atau Terang |
| | Warna aksen | Hijau, biru, ungu, oranye, pink |
| | Posisi panel | Empat sudut atau bebas |
| | Transparansi | 50% sampai 100% |
| | Ukuran panel | Tarik pegangan, atau kembali ke ukuran standar |
| Cadangan & preset | Preset | Dua preset bawaan ("Cepat di HP", "Analisis dalam") dan hingga 10 preset buatanmu |
| | Cadangan (JSON) | Ekspor, unduh, dan impor setelan |
| | Info diagnostik | Menyalin ringkasan teknis untuk laporan bug |

## Mesin analisis

| Mesin | Kelebihan | Catatan |
|---|---|---|
| **Stockfish** (versi 10) | Stabil dan teruji, dimuat sekali lalu disimpan di cache | Pilihan bawaan |
| **Stockfish WASM** (experimental) | Stockfish 19 versi lite, lebih kuat dan lebih cepat | Kalau gagal dimuat, otomatis kembali ke Stockfish 10 dan menampilkan notifikasi |
| **Bawaan (ringan)** | Tidak butuh unduhan, jalan di mana saja | Dibatasi sampai depth 3 |

Kalau mesin utama gagal atau tidak merespons, panel tidak menggantung: analisis dilanjutkan dengan mesin bawaan.

**Level kekuatan**

| Level | Nama | Waktu per langkah |
|---|---|---|
| 1 | Mudah | sekitar 0,25 detik |
| 2 | Sedang | sekitar 0,6 detik |
| 3 | Kuat | sekitar 1,2 detik |
| 4 | Sangat kuat | sekitar 2,5 detik |
| 5 | Maksimal | sekitar 5 detik |
| 6 | Brutal | sekitar 10 detik |

Waktu sebenarnya bisa lebih singkat (langkah wajib, pilihan sedikit, atau mat yang sudah terbukti) atau lebih lama di posisi taktis, dan dibatasi oleh Batas waktu otomatis.

## Gaya bermain

Gaya hanya memilih di antara langkah yang nilainya hampir sama. Langkah yang jelas buruk tidak akan dipilih.

| Gaya | Kecenderungan |
|---|---|
| Seimbang | Langkah dengan nilai terbaik, tanpa bias |
| Agresif | Menekan raja lawan, rela menukar pion demi serangan |
| Gambit | Mengorbankan pion demi inisiatif |
| Bertahan | Rokade cepat, mengutamakan keamanan raja |
| Posisional | Menguasai pusat, struktur rapi, sabar |
| Sekakmat | Saat unggul, mengejar sekakmat secepat mungkin |

## Ulasan game

Setiap langkah dibandingkan dengan langkah terbaik mesin, lalu dinilai dari seberapa besar peluang menang yang hilang.

| Label | Arti |
|---|---|
| Brilian | Pengorbanan bidak yang tepat: mesin tetap menilainya langkah terbaik dan posisimu tidak jadi kalah |
| Terbaik | Sama dengan pilihan mesin |
| Bagus | Kehilangan peluang menang di bawah 10% |
| Ketidaktelitian | 10% sampai di bawah 20% |
| Kesalahan | 20% sampai di bawah 30% |
| Blunder | 30% atau lebih |

- Ulasan membaca PGN yang kamu tempel, atau mengambilnya dari halaman. Panjang maksimal 160 langkah (ply).
- **Cepat** menganalisis tiap posisi sekitar 0,3 detik, **Dalam** sekitar 1 detik.
- Akurasi dihitung per pemain dari peluang menang yang hilang di tiap langkah. Angkanya perkiraan, bukan angka resmi chess.com atau lichess.
- Kriteria "Brilian" adalah heuristik buatan sendiri, jadi bisa berbeda dari penilaian situs lain.

## Privasi dan data

- Posisi dan hasil analisis diproses di perangkatmu. **Tidak ada data permainan yang dikirim ke server.**
- Script mengunduh pustaka dan font dari pihak ketiga: `chess.js` (cdnjs), Stockfish (cdnjs, jsDelivr, unpkg), dan font Inter (Google Fonts). Penyedia CDN tersebut bisa melihat alamat IP-mu seperti pada situs web biasa.
- Setelan disimpan di `localStorage` browser (kunci `chess_helper_v10`). Kode Stockfish disimpan di Cache Storage browser (`chh-sf-v1`).
- Tidak ada akun, pelacakan, atau iklan.

## Fair play

Chess Helper dibuat untuk berlatih dan menganalisis. Di game online lawan manusia, panel terkunci dan tidak bisa dibuka. Memakai bantuan mesin di game melawan orang melanggar aturan chess.com dan lichess, dan script ini tidak dimaksudkan untuk itu.

Jangan mencoba menghilangkan kunci tersebut. Isu atau permintaan yang bertujuan menghindarinya tidak akan diterima.

## Pemecahan masalah

**Panel tidak muncul.** Pastikan Tampermonkey aktif dan script menyala di dashboard-nya. Muat ulang halaman. Script hanya berjalan di `www.chess.com` dan `lichess.org`.

**Panel menampilkan "Terkunci".** Halaman yang dibuka dianggap game lawan manusia atau halaman yang tidak didukung. Lihat tabel [Di mana panel aktif](#di-mana-panel-aktif).

**Lichess lawan komputer masih terkunci.** Deteksi bergantung pada nama lawan "Stockfish" di halaman game. Salin info diagnostik dan laporkan.

**Stockfish gagal dimuat.** Periksa koneksi internet dan pemblokir iklan atau konten yang mungkin memblokir CDN. Tekan **Coba lagi** di panel. Tanpa Stockfish, panel tetap jalan dengan mesin bawaan.

**Stockfish WASM gagal.** Ini wajar karena masih experimental. Panel otomatis kembali ke Stockfish 10.

**Panah tidak muncul.** Cek Setelan → Tampilan hasil, pastikan "Panah di papan" menyala. Panah hilang kalau posisi di papan sudah berubah.

**Posisi terasa salah di lichess.** Lihat [Batasan yang diketahui](#batasan-yang-diketahui).

**Update tidak datang.** Pastikan `@version` di Release terbaru lebih tinggi dan file di Release bernama persis `chess-helper.user.js`. Di Tampermonkey, buka dashboard lalu pilih cek pembaruan.

**Melapor bug.** Buka Setelan → Cadangan & preset → **Salin info diagnostik**, lalu tempel hasilnya di [Issues](https://github.com/fairelcalief00-byte/chess-helper/issues) beserta langkah untuk mengulangi masalahnya.

## Batasan yang diketahui

- Dibuat dan dipakai di browser Android dengan Tampermonkey. Di desktop seharusnya berjalan sama, tetapi belum diuji seluas itu.
- Struktur halaman chess.com dan lichess bisa berubah sewaktu-waktu dan memutus deteksi papan.
- Di game lichess, posisi disusun dari bidak di papan. Hak rokade ditebak dari posisi raja dan benteng, dan en passant tidak terbaca, jadi dua hal itu bisa membuat saran sesekali keliru.
- Tombol Jalan dan Main otomatis hanya untuk chess.com lawan komputer.
- Stockfish WASM masih experimental.
- Peringkat langkah di ulasan adalah perkiraan berbasis analisis singkat, bukan analisis server.

## Riwayat versi

| Versi | Perubahan utama |
|---|---|
| 11.9 | Alamat update dan unduh dipindah ke GitHub Releases |
| 11.8 | Metadata siap rilis (lisensi, alamat dukungan) |
| 11.7 | Keterangan di bawah judul, perbaikan tema terang, penanda tab |
| 11.6 | Perbaikan kontras tema terang |
| 11.5 | Label Terbaik dan Brilian, ringkasan pembukaan, tema gelap dan terang, menu lebih besar |
| 11.4 | Mesin Stockfish WASM (experimental) |
| 11.3 | Panah dan sorotan tetap muncul saat Jalan dan Main otomatis |
| 11.2 | Perbaikan tombol panah di header |
| 11.1 | Polesan tampilan |
| 11.0 | Dukungan game lawan komputer di lichess, margin layar berponi |
| 10.0 | Ulasan game, PV, preset dan cadangan, migrasi setelan, bahasa, warna aksen, ukuran panel, tur |

Riwayat lengkap ada di bagian **Tentang** pada panel.

## Catatan untuk pengembang

- Seluruh script ada dalam satu file: `chess-helper.user.js`.
- Setelan divalidasi lewat fungsi `norm()` dan dimigrasi berjenjang lewat `MIGR` dan `SCHEMA`. Naikkan `SCHEMA` dan tambahkan fungsi migrasi kalau struktur setelan berubah.
- Setiap rilis wajib menaikkan `@version` di header dan `VER` di kode, serta menambah catatan di daftar `CHG`.
- Cara rilis: buat Release baru dengan tag versi (misalnya `v11.9`) dan lampirkan `chess-helper.user.js` dengan nama persis itu. Alamat update memakai `releases/latest/download/`, jadi hanya Release terbaru (bukan draft atau pre-release) yang dibaca Tampermonkey.
- Cek sintaks sebelum rilis: `node --check chess-helper.user.js`.
- Pull request dan laporan bug dipersilakan. Sertakan info diagnostik untuk bug.

## Kredit

Dibuat oleh **Fairel Atharizz Calief** ([TikTok @xrizx2nd](https://www.tiktok.com/@xrizx2nd)).

Memakai:
- [chess.js](https://github.com/jhlywa/chess.js) untuk aturan dan notasi catur.
- [Stockfish](https://stockfishchess.org/) lewat [stockfish.js](https://github.com/nmrugg/stockfish.js), berlisensi GPL-3.0. Dimuat dari CDN saat dijalankan dan tidak disertakan dalam repo ini.

Chess Helper tidak berafiliasi dengan chess.com atau lichess.org.

## Lisensi

[MIT](LICENSE) © 2026 Fairel Atharizz Calief
