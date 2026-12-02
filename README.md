# Tech With Ima — Laboratorium Struktur Data

Aplikasi belajar interaktif berbahasa Indonesia untuk memahami enam struktur data: Array, Linked List, Stack, Queue, Tree, dan Graph. Jelajahi visualisasi, ubah data melalui simulasi, pelajari kompleksitas Big O, dan bandingkan karakteristiknya.

## Menjalankan aplikasi

Aplikasi ini menggunakan HTML, CSS, dan JavaScript murni, tanpa instalasi paket atau proses build.

1. Unduh atau clone repositori.
2. Buka `index.html` di browser modern.

Untuk server lokal, jalankan `python -m http.server 8000` dari folder proyek lalu buka `http://localhost:8000`.

## Mempublikasikan lewat GitHub Pages

1. Buat repositori GitHub dan unggah semua berkas di folder ini.
2. Buka **Settings → Pages**.
3. Di bagian **Build and deployment**, pilih **Deploy from a branch**, pilih branch `main` dan folder `/ (root)`, lalu simpan.
4. Buka alamat situs yang ditampilkan GitHub Pages setelah proses publikasi selesai.

## Isi pembelajaran

- Fungsi utama, alasan penggunaan, cara kerja, dan karakteristik setiap struktur.
- Simulasi operasi yang dapat dicoba dan di-reset.
- Notasi kompleksitas waktu untuk operasi umum.
- Ringkasan kelebihan, keterbatasan, penggunaan, dan cara kerja dalam pseudocode.
- Tabel perbandingan head-to-head.
- Desain responsif untuk desktop dan layar kecil.

## Catatan kompleksitas

Notasi Big O merangkum laju pertumbuhan operasi, bukan waktu dalam detik. `n` adalah jumlah elemen; `V` adalah jumlah vertex dan `E` jumlah edge. Tanda `*` berarti hasil bergantung pada asumsi implementasi—misalnya kapasitas dinamis/circular buffer, tail pointer, atau tree yang seimbang. BST biasa dapat turun menjadi O(n) jika miring.

Simulator Tree mendemonstrasikan binary search tree (BST), sementara simulator Graph menggunakan graf tak berarah. Implementasi pembelajaran ini dibuat sederhana agar perubahan strukturnya tampak jelas.

## Berkas proyek

- `index.html` — struktur halaman dan konten.
- `styles.css` dan `pastel.css` — tata letak responsif, visualisasi, dan palet pastel.
- `app.js` — materi, simulasi struktur, dan tabel perbandingan.
- `.nojekyll` — meminta GitHub Pages menyajikan berkas statis tanpa pemrosesan Jekyll.

## Lisensi

Gunakan dan ubah untuk keperluan belajar. Tambahkan lisensi pilihanmu bila ingin menetapkan syarat penggunaan ulang secara resmi.
