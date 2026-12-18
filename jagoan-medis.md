# Kebijakan Privasi — Jagoan Medis: Teka-Teki Silang

**Terakhir diperbarui:** 18 Desember 2026

flugel100 studio ("kami") mengoperasikan aplikasi Android **Jagoan Medis: Teka-Teki Silang** ("Aplikasi"). Versi web untuk CrazyGames disiapkan di kode tetapi **belum dirilis**. Halaman ini menjelaskan bagaimana kami menangani informasi saat Anda menggunakan Aplikasi.

---

## Ringkasan Singkat

Jagoan Medis: Teka-Teki Silang adalah game edukasi teka-teki silang bertema medis. Aplikasi ini **tidak meminta akun, login, atau data pribadi apapun**.

Sejak 27 Agustus 2026, Aplikasi **tidak lagi mengumpulkan data analitik** dan **tidak membaca ID pengiklanan (Advertising ID)** perangkat Anda. Firebase Analytics sudah dicabut sepenuhnya dari Aplikasi, beserta izin `AD_ID` yang menyertainya.

Progres permainan disimpan di perangkat Anda sendiri. Versi web untuk CrazyGames belum dirilis; bila nanti dirilis di sana, progres juga akan dicadangkan lewat Modul Data CrazyGames — lihat bagian 1c. Bagian itu belum berlaku untuk versi Android yang beredar sekarang.

---

## 1. Informasi yang Kami Kumpulkan

### a. Data yang Disimpan Secara Lokal di Perangkat Anda

Aplikasi menyimpan data berikut **di perangkat Anda**:

- Progres jawaban teka-teki silang
- Status puzzle yang sudah diselesaikan
- XP, level, dan runtutan harian
- Pengaturan (bahasa, suara, getaran, tema)
- Penanda bahwa paket Spesialis sudah dibeli

Data ini akan terhapus jika Anda meng-uninstall Aplikasi.

### b. Konten Puzzle

Sebanyak 600 soal puzzle (Umum 300 dan Spesialis 300, masing-masing 150 bahasa Indonesia dan 150 bahasa Inggris) **ikut dibundel di dalam Aplikasi** dan dibaca langsung dari perangkat Anda. Aplikasi tidak perlu terhubung ke internet untuk dimainkan.

Sebagai cadangan — kalau berkas bundel gagal dibaca — Aplikasi dapat mengambil soal dari database Firestore kami. Ini murni pengambilan data satu arah: Aplikasi tidak mengirim data apapun tentang Anda ke database ini.

### c. Cadangan Progres di CrazyGames (bila nanti dirilis di versi web)

Versi web Aplikasi untuk CrazyGames disiapkan di kode tetapi **belum dirilis**. Bila nanti dirilis di sana, progres permainan Anda akan dicadangkan lewat **Modul Data CrazyGames**, supaya tidak hilang saat berganti perangkat atau membersihkan peramban. Yang disimpan hanya progres permainan (puzzle yang selesai, XP, pengaturan) — tidak ada identitas Anda di dalamnya.

Modul Data dikelola oleh CrazyGames sesuai [kebijakan privasi mereka](https://www.crazygames.com/privacy).

Di versi Android (Google Play), fitur ini tidak ada. Progres hanya ada di perangkat Anda.

### d. Pembelian di Dalam Aplikasi

Aplikasi menawarkan satu pembelian sekali-bayar untuk membuka kategori **Spesialis**. Pembayaran diproses sepenuhnya oleh **Google Play Billing**.

**Kami tidak pernah menerima, melihat, atau menyimpan nomor kartu, data rekening, maupun detail pembayaran Anda.** Yang disimpan Aplikasi hanyalah satu penanda di perangkat Anda bahwa pembelian sudah berhasil.

Transaksi dikelola Google sesuai [kebijakan privasi Google](https://policies.google.com/privacy).

### e. Font Tampilan (Google Fonts)

Aplikasi memakai font tampilan Baloo 2 dan Nunito yang tidak ikut dibundel. Saat pertama kali Aplikasi terhubung ke internet, font tersebut diambil dari layanan **Google Fonts** (Google), lalu disimpan di perangkat Anda untuk pemakaian berikutnya. Permintaan font ini tidak mengirimkan data pribadi, progres permainan, atau identitas Anda. Bila perangkat tidak terhubung ke internet, Aplikasi memakai font bawaan perangkat dan tetap bisa dimainkan.

---

## 2. Yang TIDAK Kami Kumpulkan

Dinyatakan secara tegas, karena ketiadaan pengumpulan data juga informasi yang berhak Anda ketahui:

- **Tidak ada analitik.** Tidak ada Firebase Analytics, Google Analytics, atau layanan pengukuran pemakaian apapun.
- **Tidak ada Advertising ID.** Aplikasi tidak membaca ID pengiklanan perangkat, dan izin `AD_ID` tidak lagi ada di Aplikasi.
- **Tidak ada iklan.** Tidak ada jaringan iklan yang terpasang di Aplikasi saat ini.
- **Tidak ada akun.** Tidak ada nama, email, nomor telepon, atau kata sandi yang diminta.
- **Tidak ada lokasi, kontak, foto, mikrofon, atau kamera.**
- **Tidak ada data kesehatan.** Aplikasi tidak menanyakan dan tidak menyimpan informasi kesehatan apapun tentang Anda.

Kami juga **tidak menjual data apapun ke pihak ketiga**.

---

## 3. Pihak Ketiga

| Layanan | Tujuan | Status | Kebijakan Privasi |
|---|---|---|---|
| Google Play Billing | Memproses pembelian paket Spesialis | **Aktif** (Android) | [policies.google.com/privacy](https://policies.google.com/privacy) |
| Google Firebase (Firestore) | Cadangan pengambilan konten puzzle (baca-saja) | Aktif | [policies.google.com/privacy](https://policies.google.com/privacy) |
| CrazyGames Data Module | Mencadangkan progres permainan | **Belum aktif, versi web belum dirilis** | [crazygames.com/privacy](https://www.crazygames.com/privacy) |
| Google Fonts | Mengambil font tampilan saat pertama online | Aktif (Android) | [policies.google.com/privacy](https://policies.google.com/privacy) |
| Google Firebase Analytics | — | **Dicabut 27 Agustus 2026** | — |

Kalau suatu saat kami menambahkan iklan atau layanan lain, halaman ini akan diperbarui **sebelum** layanan tersebut aktif.

---

## 4. Izin Aplikasi (Android)

Aplikasi meminta izin sesedikit mungkin:

| Izin | Untuk apa |
|---|---|
| `INTERNET`, `ACCESS_NETWORK_STATE` | Cadangan pengambilan konten puzzle dan pengambilan font tampilan |
| `VIBRATE` | Getaran halus saat jawaban benar/salah |
| `com.android.vending.BILLING` | Pembelian paket Spesialis |

Tidak ada izin lokasi, kontak, penyimpanan, kamera, mikrofon, maupun `AD_ID`.

---

## 5. Hak Anda

Anda dapat menghapus seluruh data lokal dengan meng-uninstall Aplikasi kapan saja. Karena Aplikasi tidak meminta akun dan tidak mengirim data pribadi ke kami, tidak ada data Anda di sisi kami yang perlu dihapus.

Untuk pembelian, permintaan pengembalian dana mengikuti kebijakan Google Play.

---

## 6. Keamanan Data

Data permainan disimpan secara lokal di perangkat Anda, bukan di server kami, dan Aplikasi tidak meminta akun — jadi tidak ada basis data terpusat berisi informasi pengguna yang bisa bocor. Konten puzzle di Firestore bersifat baca-saja bagi Aplikasi.

---

## 7. Usia Pengguna

Aplikasi ini game edukasi umum, ditujukan untuk pelajar dan tenaga kesehatan. Aplikasi ini bukan aplikasi yang secara khusus ditujukan untuk anak-anak di bawah 13 tahun, dan kami tidak secara sengaja mengumpulkan data dari anak di bawah usia tersebut.

---

## 8. Bukan Nasihat Medis

Jagoan Medis adalah permainan edukasi. Aplikasi ini **bukan alat diagnosis dan bukan sumber nasihat medis**. Jangan gunakan isinya sebagai dasar keputusan klinis.

---

## 9. Perubahan Kebijakan

Kami dapat memperbarui Kebijakan Privasi ini dari waktu ke waktu. Perubahan akan dipublikasikan di halaman ini dengan tanggal pembaruan terbaru.

**Riwayat perubahan:**

- **18 Desember 2026** — Jumlah soal dikoreksi menjadi 600 puzzle (Umum 300 dan Spesialis 300, masing-masing 150 bahasa Indonesia dan 150 bahasa Inggris). Status CrazyGames dikoreksi: versi web disiapkan di kode tetapi belum dirilis, cadangan progresnya belum aktif. Ditambahkan pengungkapan pengambilan font tampilan dari Google Fonts saat pertama online. Daftar izin Android diverifikasi terhadap manifest gabungan AAB rilis 1.0.3.

- **27 Agustus 2026** — Firebase Analytics dan pembacaan Advertising ID dicabut sepenuhnya. Ditambahkan bagian pembelian dalam aplikasi (Google Play Billing), cadangan progres CrazyGames, dan daftar izin Android.
- **18 Agustus 2026** — Versi pertama.

---

## 10. Kontak

Jika Anda memiliki pertanyaan mengenai Kebijakan Privasi ini, hubungi kami di:

**flugel100 studio**
Email: ali.torihin100@gmail.com

---

*Dokumen ini berlaku untuk aplikasi Jagoan Medis: Teka-Teki Silang yang dikembangkan oleh flugel100 studio, didistribusikan melalui Google Play Store. Versi web untuk CrazyGames belum dirilis.*
