# DompetKu — Aplikasi Pencatatan Keuangan Pribadi

**DompetKu** adalah aplikasi web pencatatan keuangan pribadi yang dibangun menggunakan **Vue 3 (Composition API)** dan **Vite**. Aplikasi ini dirancang dengan arsitektur modular yang memisahkan *state management* ke dalam *composables* tanpa bergantung pada pustaka UI eksternal, serta menggunakan `localStorage` untuk penyimpanan data lokal di browser.

---

## Fitur Utama

* **Manajemen Transaksi (CRUD):** Tambah, lihat, edit, dan hapus data transaksi pemasukan maupun pengeluaran melalui `TransactionForm.vue` dan `TransactionList.vue`.
* **Ringkasan Keuangan (`SummaryCard.vue`):** Menampilkan total pemasukan, total pengeluaran, dan saldo akhir secara *real-time*.
* **Filter & Pencarian (`FilterBar.vue`):** Memudahkan penyaringan daftar transaksi sesuai kebutuhan.
* **Laporan per Kategori (`CategoryReport.vue`):** Rekapitulasi dan rincian pengeluaran/pemasukan berdasarkan kategori transaksi.
* **Notifikasi Interaktif (`ToastNotification.vue`):** Umpan balik visual ringan (*toast*) yang dikelola melalui `useToast.js` setiap kali pengguna melakukan aksi.
* **Format Mata Uang Rupiah (`formatRupiah.js`):** Utilitas otomatis untuk menampilkan nominal dalam format Rupiah (`Rp`).
* **Persistensi Data Lokal:** Seluruh data transaksi disimpan secara otomatis di browser menggunakan `localStorage` melalui `useTransactions.js`.

---

## Teknologi yang Digunakan

* **Framework:** Vue 3 (Composition API)
* **Build Tool:** Vite
* **Bahasa:** JavaScript (ES Modules), HTML5, CSS3
* **Penyimpanan:** Web Storage API (`localStorage`)

---


## Struktur Direktori

```text
11S24025_Tugas1_dompetku-main/
├── public/
│   ├── favicon.svg
│   └── icons.svg
├── src/
│   ├── assets/
│   │   ├── hero.png
│   │   ├── vite.svg
│   │   └── vue.svg
│   ├── components/
│   │   ├── CategoryReport.vue       # Laporan transaksi berdasarkan kategori
│   │   ├── FilterBar.vue            # Komponen filter transaksi
│   │   ├── SummaryCard.vue          # Ringkasan pemasukan, pengeluaran, dan saldo
│   │   ├── ToastNotification.vue    # Komponen notifikasi toast
│   │   ├── TransactionForm.vue      # Form tambah & edit transaksi
│   │   └── TransactionList.vue      # Daftar riwayat transaksi
│   ├── composables/
│   │   ├── useToast.js              # State management untuk notifikasi toast
│   │   └── useTransactions.js       # State management & logika localStorage transaksi
│   ├── utils/
│   │   └── formatRupiah.js          # Helper pemformatan mata uang Rupiah
│   ├── App.vue                      # Komponen utama aplikasi
│   ├── main.js                      # Entry point aplikasi Vue
│   └── style.css                    # Styling global
├── index.html
├── package.json
└── vite.config.js
