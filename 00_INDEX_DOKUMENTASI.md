# Dokumentasi Lengkap dan Panduan Presentasi Proyek: Sistem Pengurutan Data Pelanggan Serial dan Paralel

Dokumen ini merupakan indeks utama dari rangkaian dokumentasi teknis, analisis arsitektur, bedah kode, panduan operasional, serta skenario demonstrasi untuk proyek **Kelompok 4 — Mata Kuliah Komputasi Paralel** (Program Studi Teknik Informatika, Sekolah Tinggi Teknologi Wastukancana Purwakarta, 2026).

Seluruh analisis dalam dokumentasi ini disusun berdasarkan pemeriksaan langsung terhadap kode sumber aktual pada direktori [`proyek_sorting_kerja/`](file:///home/maulln/Documents/KELOMPOK%204/proyek_sorting_kerja) serta perbandingannya dengan dokumen akademik [`MAKALAH KPT KEL 4.docx`](file:///home/maulln/Documents/KELOMPOK%204/MAKALAH%20KPT%20KEL%204.docx).

---

## 1. Peta Dokumentasi (Urutan Membaca yang Disarankan)

Agar Anda tidak sekadar hafal langkah demo melainkan benar-benar menguasai fondasi teori, keputusan desain, detail implementasi, dan pertahanan argumen di hadapan dosen penguji, pelajari dokumen secara berurutan berikut ini:

| No | Berkas Dokumentasi | Fokus Pembahasan | Manfaat untuk Presentasi |
| :--- | :--- | :--- | :--- |
| 0 | [00_INDEX_DOKUMENTASI.md](file:///home/maulln/Documents/KELOMPOK%204/dokumentasi_presentasi/00_INDEX_DOKUMENTASI.md) | Ringkasan eksekutif, struktur proyek, dataset, dan pemetaan evolusi dari makalah ke kode final. | Memberikan gambaran utuh (*big picture*) dan mengantisipasi pertanyaan mengenai perbedaan makalah vs program. |
| 1 | [01_ARSITEKTUR_DAN_DESAIN_SISTEM.md](file:///home/maulln/Documents/KELOMPOK%204/dokumentasi_presentasi/01_ARSITEKTUR_DAN_DESAIN_SISTEM.md) | Arsitektur berlapis, diagram alur data, teknik *memory-mapped offset indexing*, strategi menembus GIL Python, manajemen konkurensi GUI, dan proteksi sumber daya. | Menjawab pertanyaan konseptual: "Mengapa dirancang seperti ini?" dan "Bagaimana sistem menangani 10 juta data tanpa kehabisan RAM?". |
| 2 | [02_BEDAH_KODE_DAN_ALGORITMA.md](file:///home/maulln/Documents/KELOMPOK%204/dokumentasi_presentasi/02_BEDAH_KODE_DAN_ALGORITMA.md) | Bedah lengkap seluruh 8 berkas Python per fungsi dan alur logika, analisis kompleksitas algoritma, rumus metrik *speedup* dan efisiensi. | Menjawab pertanyaan teknis mendetail saat dosen meminta Anda membuka dan menjelaskan potongan kode tertentu. |
| 3 | [03_FITUR_INSTALASI_DAN_PENGOPERASIAN.md](file:///home/maulln/Documents/KELOMPOK%204/dokumentasi_presentasi/03_FITUR_INSTALASI_DAN_PENGOPERASIAN.md) | Katalog fitur lengkap, dependensi, instalasi, perintah menjalankan GUI & CLI, verifikasi hasil, dan pemecahan masalah (*troubleshooting*). | Memastikan program berjalan mulus saat demo dan Anda siap menangani kendala teknis di tempat. |
| 4 | [04_PANDUAN_DEMONSTRASI_DAN_TANYA_JAWAB_DOSEN.md](file:///home/maulln/Documents/KELOMPOK%204/dokumentasi_presentasi/04_PANDUAN_DEMONSTRASI_DAN_TANYA_JAWAB_DOSEN.md) | Skenario demonstrasi langkah demi langkah, narasi presentasi, dan bank 20+ pertanyaan kritis dosen beserta jawaban komprehensif. | Melatih alur demo yang meyakinkan serta kesiapan menjawab pertanyaan kritis dari dosen penguji. |
| 5 | [05_HASIL_PENGUJIAN_EMPIRIS_DAN_BENCHMARK_NYATA.md](file:///home/maulln/Documents/KELOMPOK%204/dokumentasi_presentasi/05_HASIL_PENGUJIAN_EMPIRIS_DAN_BENCHMARK_NYATA.md) | Hasil eksekusi nyata pada mesin uji (AMD Ryzen 5 PRO 4650U): benchmark 9 kombinasi (20K), Quick Sort 1 juta & 10 juta record, audit SHA-256 10 juta record, dan analisis Hukum Amdahl. | Membekali Anda dengan data empiris terverifikasi 100% nyata untuk menjawab pertanyaan "Berapa speedup aslinya pada 10 juta data?". |
| 6 | [06_ANALISIS_AKAR_SISTEM_DAN_PENGEMBANGAN_LANJUTAN_10_JUTA.md](file:///home/maulln/Documents/KELOMPOK%204/dokumentasi_presentasi/06_ANALISIS_AKAR_SISTEM_DAN_PENGEMBANGAN_LANJUTAN_10_JUTA.md) | Bedah *low-level* hingga level CPU cache, OS `mmap`, LLVM Numba `nogil`, identifikasi 4 bottleneck riil, serta roadmap pengembangan lanjutan skala 10 juta hingga 1 miliar record. | Menunjukkan penguasaan teknis tingkat lanjut (*deep engineering mastery*) jika dosen menguji batas sistem dan rencana pengembangan ke depan. |

---

## 2. Identitas dan Konteks Akademik Proyek

- **Judul Makalah**: *Implementasi dan Analisis Perbandingan Algoritma Sorting Serial dan Paralel Multi-Core pada Data Pelanggan Menggunakan Python*
- **Mata Kuliah**: Komputasi Paralel
- **Dosen Pengampu**: Imay Kurniawan, M.Kom.
- **Institusi**: Program Studi Teknik Informatika, Sekolah Tinggi Teknologi Wastukancana Purwakarta (2026)
- **Tim Penyusun (Kelompok 4)**:
  1. Dava Haikal Dawwas (241351104)
  2. Abdul Somad Mulyana (241351076)
  3. Purwa Putra Pamungkas (241351114)
  4. Dewinta P.M Hutasoit (241351067)
  5. Latif Mimbar Robani (241351045)
  6. Dimas Rivaldi (241351098)
  7. Fajar Ruhyana (241351039)

---

## 3. Ringkasan Eksekutif Sistem Aktual (`proyek_sorting_kerja`)

Aplikasi yang ada pada direktori [`proyek_sorting_kerja/`](file:///home/maulln/Documents/KELOMPOK%204/proyek_sorting_kerja) adalah **sistem pengurutan dan benchmarking data pelanggan berskala besar (hingga 10 juta record)** berbasis desktop GUI (`CustomTkinter`) dan mesin komputasi performa tinggi (`NumPy` + `Numba`).

Secara garis besar, sistem ini menyelesaikan masalah klasik pada Python saat mengurutkan data berukuran ratusan megabyte hingga jutaan baris:

1. **Masalah Konsumsi Memori (RAM)**: Memuat 10 juta baris CSV sebagai `list of dict` di Python akan menghabiskan beberapa gigabyte RAM dan memicu *Out-Of-Memory* (OOM). Proyek ini menyelesaikannya dengan teknik **Indeksasi Berbasis Offset Biner (`np.memmap`)**: program hanya mengekstrak dua array biner berukuran tetap di disk yang dipetakan ke memori, yaitu nilai kunci (`float64`, 8 byte/record) dan posisi byte baris pada file CSV asli (`int64`, 8 byte/record). Total ukuran kerja hanya sekitar **160 MB** untuk 10 juta record.
2. **Masalah Kecepatan Interpreter Python & GIL**: Kode loop Python murni sangat lambat untuk pengurutan jutaan elemen, dan *Global Interpreter Lock* (GIL) menghalangi *multithreading* pada tugas CPU-bound. Proyek ini mengompilasi ketiga algoritma sorting (**Bubble Sort**, **Selection Sort**, dan **Quick Sort**) ke kode mesin native menggunakan **Numba JIT** dengan opsi `@njit(nogil=True, cache=True)`. Pelepasan GIL memungkinkan perbandingan objektif antara tiga mode eksekusi:
   - **Serial** (1 alur eksekusi),
   - **Paralel Multi-Thread** (`ThreadPoolExecutor` memanfaatkan *logical processor*),
   - **Paralel Multi-Core** (`ProcessPoolExecutor` dengan konteks `spawn` memanfaatkan *core fisik*).
3. **Masalah Penggabungan & Integritas Data**: Setelah setiap potongan (*chunk*) diurutkan oleh para *worker*, seluruh hasil divalidasi secara independen lalu digabungkan menggunakan **K-Way Merge** berbasis struktur data *min-heap* (`heapq`).
4. **Masalah Kompatibilitas Ekspor (Excel) & Auditabilitas**: Microsoft Excel memiliki batas keras 1.048.576 baris per lembar kerja (1 header + 1.048.575 record). Sistem menyediakan fitur ekspor otomatis yang memecah hasil menjadi beberapa file CSV (default 1.000.000 record/file), disertai `manifest_hasil.json` berisi checksum kriptografis **SHA-256** per berkas yang dapat diaudit ulang dengan skrip `verifikasi_ekspor.py`.

---

## 4. Peta Direktori dan Inventaris Berkas Proyek

```text
/home/maulln/Documents/KELOMPOK 4/
├── MAKALAH KPT KEL 4.docx              # Dokumen makalah akademik (Word)
├── MAKALAH KPT KEL 4.pdf               # Dokumen makalah akademik (PDF)
├── Refrensi-2/                         # 30 jurnal/artikel referensi (01..30)
├── dokumentasi_presentasi/             # Dokumentasi teknis & panduan presentasi ini
└── proyek_sorting_kerja/               # Direktori kode sumber aplikasi aktual
    ├── requirements.txt                # Daftar pustaka Python (customtkinter, psutil, numpy, numba)
    ├── .venv/                          # Virtual environment Python 3.14.10 siap pakai
    ├── antarmuka_utama.py              # (541 baris) Aplikasi GUI desktop (CustomTkinter)
    ├── mesin_pengurut.py               # (279 baris) Mesin orkestrasi pipeline sorting & ekspor CSV
    ├── algoritma_urut.py               # (106 baris) Kernel sorting Numba JIT (Bubble, Selection, Quick)
    ├── pantau_sumber_daya.py           # (95 baris)  Deteksi topologi CPU, batas worker, guard RAM/CPU
    ├── benchmark.py                    # (74 baris)  Mesin benchmark otomatis 3 algoritma x 3 mode
    ├── generator_data.py               # (56 baris)  Generator dataset sintetis CSV deterministik (seed)
    ├── verifikasi_ekspor.py            # (44 baris)  Auditor integritas SHA-256 & jumlah record ekspor
    ├── uji_integritas.py               # (72 baris)  Suite unit test otomatis (unittest)
    ├── pelanggan2.csv                  # Dataset sampel kecil: 20.000 record (1,4 MB)
    ├── pelanggan3.csv                  # Dataset sampel menengah: 1.000.000 record (68 MB)
    ├── hasil_sorting/                  # File indeks biner hasil eksekusi dari root folder
    └── data/
        ├── pelanggan_10_juta.csv       # Dataset skala besar: 10.000.000 record (689 MB)
        ├── hasil_terurut_001.csv..010  # 10 file hasil ekspor (masing-masing 1.000.000 record)
        ├── manifest_hasil.json         # Manifest audit SHA-256 untuk 10 file hasil ekspor
        └── hasil_sorting/              # File indeks biner (.bin) hasil pengurutan
```

---

## 5. Catatan Penting: Evolusi dari Makalah ke Implementasi Kode Aktual

Bagian ini **sangat krusial** untuk Anda pahami sebelum maju presentasi. Terdapat perbedaan signifikan antara rancangan versi awal yang tertulis di `MAKALAH KPT KEL 4` dengan implementasi versi final yang berada di `proyek_sorting_kerja/`.

| Aspek | Versi yang Tertulis di Makalah | Versi Implementasi Aktual (`proyek_sorting_kerja`) |
| :--- | :--- | :--- |
| **Skala Dataset** | 2.000 record (`pelanggan.csv`). | Hingga **10.000.000 record** (`pelanggan_10_juta.csv`, 689 MB), plus sampel 20 ribu (`pelanggan2.csv`) dan 1 juta (`pelanggan3.csv`). |
| **Representasi Data** | `list of dict` di memori utama (RAM). | *Memory-mapped binary array* (`np.memmap`) berisi pasangan `kunci (float64)` dan `offset byte (int64)`. |
| **Kompilasi Algoritma** | Python murni. | Dikompilasi ke kode mesin native dengan **Numba `@njit(nogil=True, cache=True)`**. |
| **Mode Eksekusi** | 2 mode utama: Serial Lokal dan Paralel Multi-Core (`multiprocessing.Pool`). | **3 mode**: Serial, Paralel Multi-Thread (`ThreadPoolExecutor`), dan Paralel Multi-Core (`ProcessPoolExecutor` dengan `spawn`). |
| **Fitur Filtering & Top-K** | Ada filter kota, gender, kategori, umur, serta tabel Top-K di GUI. | Ditiadakan demi skalabilitas 10 juta record. GUI fokus pada pemrosesan menyeluruh tanpa memuat jutaan baris ke tabel, dan hasil lengkap diekspor ke berkas CSV terpecah + manifest SHA-256. |
| **Fitur Beta TCP/IP** | Disebutkan fitur Beta Master-Worker berbasis TCP/IP. | Tidak lagi disertakan pada kode final; pengembangan difokuskan pada arsitektur paralel lokal skala besar yang stabil, aman terhadap RAM/CPU, dan terverifikasi integritasnya. |
| **Proteksi Hardware** | Pembatasan jumlah proses dasar. | Modul khusus `pantau_sumber_daya.py`: deteksi topologi core fisik Linux (`/sys/devices/system/cpu`), CPU affinity, guard RAM pra-eksekusi (< 2 GB) dan *live* (< 1 GB), serta pembatalan kooperatif lintas proses (`batal.bin`). |

**Cara menjelaskan hal ini secara profesional kepada dosen jika ditanyakan:**
> "Versi yang didokumentasikan pada makalah adalah prototipe awal pada skala 2.000 data dengan pendekatan `list of dict`. Dalam pengembangan lebih lanjut pada kode yang kami demokan hari ini (`proyek_sorting_kerja`), kami meningkatkan arsitekturnya secara signifikan agar mampu membuktikan perilaku komputasi paralel pada beban kerja nyata berskala hingga 10 juta record menggunakan `NumPy memmap` dan `Numba nogil`, sekaligus menambahkan perbandingan mode Multi-Thread dan Multi-Core serta mekanisme verifikasi SHA-256."
