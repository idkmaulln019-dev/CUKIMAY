# Analisis Akar Sistem (Low-Level) dan Roadmap Pengembangan Lanjutan Skala 10 Juta+ Record

Dokumen ini membedah sistem [`proyek_sorting_kerja/`](file:///home/maulln/Documents/KELOMPOK%204/proyek_sorting_kerja) hingga ke tingkat arsitektur perangkat keras, sistem operasi, kompilasi mesin, serta merancang peta jalan (*roadmap*) pengembangan lanjutan yang konkret untuk membawa sistem dari skala **10 juta record** menuju **100 juta hingga miliaran record** dengan kinerja kelas produksi.

---

## BAGIAN I: ANATOMI AKAR SISTEM PADA SKALA 10 JUTA RECORD

Untuk benar-benar memahami perilaku program pada $N = 10.000.000$ record, kita harus melihat apa yang terjadi di bawah lapisan Python: di dalam **CPU Cache**, **Virtual Memory OS**, **LLVM Machine Code (Numba)**, dan **Storage I/O**.

### 1. Hierarki Memori & CPU Cache pada Perangkat Uji (AMD Ryzen 5 PRO 4650U)

Berdasarkan inspeksi `lscpu` pada mesin pengujian ini:
- **Arsitektur**: AMD Ryzen 5 PRO 4650U (Zen 2, 6 Core Fisik / 12 Thread SMT, 1,4–4,0 GHz).
- **L1 Data Cache (L1d)**: `32 KiB` per core (total 192 KiB).
- **L2 Cache**: `512 KiB` per core (total 3 MiB).
- **L3 Cache**: `8 MiB` (terbagi dalam 2 CCX masing-masing `4 MiB`).
- **RAM**: `14 GiB` (NVMe SSD `/dev/nvme0n1p6`).

Sekarang hitung ukuran *working set* kita untuk $N = 10.000.000$ record:
- `kunci.bin` (`float64`, 8 byte/elemen) = $80.000.000\text{ byte} \approx 76,29\text{ MiB}$.
- `offset.bin` (`int64`, 8 byte/elemen) = $80.000.000\text{ byte} \approx 76,29\text{ MiB}$.
- **Total working set sorting** = **152,59 MiB** (hampir **20 kali lebih besar** dari total L3 Cache `8 MiB`).

**Implikasi Teknis (Mengapa Ini Penting di Hadapan Dosen Penguji):**
1. **Cache Line Utilization**: Satu *cache line* CPU x86-64 berukuran **64 byte**. Karena setiap elemen `kunci` berukuran 8 byte (`float64`), satu kali *fetch* dari RAM memuat **8 elemen kunci bersebelahan** ke L1d cache. Struktur *Structure of Arrays* (SoA: `kunci[]` terpisah dari `offset[]`) yang dipakai proyek ini jauh lebih *cache-friendly* saat pemindaian pivot pada Quick Sort dibanding *Array of Structures* (AoS), karena saat loop `while kunci[i] < pivot` berjalan, CPU tidak perlu memuat byte `offset` yang belum dibutuhkan hingga benar-benar terjadi pertukaran (`swap`).
2. **Efek Partisi terhadap Cache Locality**: Ketika 10 juta data dibagi ke $W = 6$ worker, setiap partisi hanya berukuran $\approx 1,67\text{ juta}$ record ($\approx 12,7\text{ MiB}$ per array). Saat Quick Sort membelah partisi secara iteratif hingga sub-array berukuran $\le 65.536$ elemen (`512 KiB`), seluruh sub-array masuk sepenuhnya ke dalam **L2 Cache privat tiap core** — menghasilkan lonjakan kecepatan eksekusi (*super-linear cache effect*).
3. **Memory Bandwidth Saturation**: Ketika 12 thread SMT bekerja serentak pada 6 core fisik, dua thread pada core yang sama berbagi L1d (`32 KiB`), L2 (`512 KiB`), dan jalur *memory controller* RAM. Oleh karena itu, peningkatan dari 6 worker (core fisik) ke 12 worker (SMT) pada algoritma *memory-intensive* seperti Quick Sort tidak pernah menghasilkan kecepatan 2 kali lipat — kenaikannya biasanya moderat (10%–30%) atau bahkan stagnan jika *memory bandwidth* sudah jenuh.

---

### 2. Mekanisme `np.memmap`, OS Virtual Memory, dan Zero-Copy Multiprocessing

Ketika [`mesin_pengurut.py`](file:///home/maulln/Documents/KELOMPOK%204/proyek_sorting_kerja/mesin_pengurut.py#L150-L151) memanggil:
```python
kunci = np.memmap(pk, dtype=np.float64, mode="r+")
```
Apa yang sebenarnya terjadi di tingkat kernel Linux?
1. **System Call `mmap()`**: OS tidak langsung menyalin seluruh 80 MB ke RAM. OS hanya memetakan rentang alamat virtual proses (*virtual address space*) ke berkas `kunci.bin` di dalam **Linux Page Cache**.
2. **Demand Paging & Page Fault**: Saat kode Numba pertama kali mengakses `kunci[i]`, terjadi *minor/major page fault*; kernel memuat halaman 4 KiB (atau *readahead* hingga 128 KiB) dari NVMe ke RAM. Karena file `kunci.bin` baru saja ditulis pada tahap `_baca_indeks_csv`, sebagian besar halamannya **sudah hangat di Linux Page Cache**, sehingga akses sorting berjalan secepat RAM murni.
3. **Zero-Copy antar Proses (`ProcessPoolExecutor`)**: Di Python tradisional (`multiprocessing.Pool` dengan `list of dict`), mengirim data ke 6 worker memicu serialisasi `pickle` + penyalinan memori $6 \times$ melalui OS pipe. Di proyek ini, `_sortir_bagian` hanya menerima **path string file** (`str(pk)`, `str(po)`). Keenam proses anak memetakan *physical page frames* yang **sama persis** di Page Cache kernel Linux (shared mapping), lalu memodifikasi rentang indeks yang saling lepas. Tidak ada serialisasi data dan tidak ada duplikasi RAM!
4. **Atomic Commit (`os.replace`)**: Pada akhir `urutkan_berkas`, `os.replace(ph, hasil_final)` memindahkan `hasil_offset.bin` di dalam partisi disk yang sama. Operasi ini hanya mengubah entri *inode* direktori ($O(1)$, hitungan mikrodetik) tanpa menyalin ulang 80 MB data.

---

### 3. Di Balik Layar Numba `@njit(nogil=True, cache=True)`

Ketika fungsi `_quick` di [`algoritma_urut.py`](file:///home/maulln/Documents/KELOMPOK%204/proyek_sorting_kerja/algoritma_urut.py#L42-L71) dipanggil:
1. **Type Inference**: Numba menginspeksi tipe argumen (`Array(float64, 1d, C)`, `Array(int64, 1d, C)`, `int64`, `int64`, `bool`, `Array(int8, 1d, C)`).
2. **Kompilasi ke LLVM IR & Kode Mesin Native**: Loop `while` dan operasi indeks `kunci[i]` diterjemahkan langsung menjadi instruksi register x86-64 (`vcomisd`, `movsd`, `cmp`, `jg`) tanpa *reference counting* (`Py_INCREF`/`Py_DECREF`), tanpa *dynamic dispatch*, dan tanpa *boxing/unboxing* objek `PyFloatObject`. Ini membuat loop berjalan **50x hingga 200x lebih cepat** daripada bytecode CPython murni.
3. **Pelepasan GIL (`nogil=True`)**: Pada kode C pembungkus (*wrapper*) yang dihasilkan Numba, disisipkan makro CPython `Py_BEGIN_ALLOW_THREADS` sebelum melompat ke fungsi mesin native, dan `Py_END_ALLOW_THREADS` setelahnya. Inilah sebabnya `ThreadPoolExecutor` benar-benar mengeksekusi 6–12 thread secara simultan di hardware multi-core.
4. **Disk Caching (`cache=True`)**: Binary hasil kompilasi disimpan sebagai berkas `.nbc` dan `.nbi` di `__pycache__/`, memangkas waktu *startup* kompilasi (~1–2 detik) pada eksekusi berikutnya.

---

### 4. Identifikasi 4 Bottleneck Utama pada Skala 10 Juta Record

Meskipun arsitektur saat ini sudah sangat baik untuk skala 10 juta record, pembedahan *profiling* dan kode sumber memperlihatkan **4 titik bottleneck nyata** yang membatasi kinerja keseluruhan (*end-to-end*) saat ini:

| No | Tahap / Lokasi Kode | Bottleneck Saat Ini | Mengapa Menjadi Bottleneck pada 10 Juta Data? |
| :--- | :--- | :--- | :--- |
| 1 | **Tahap 1: `_baca_indeks_csv`** ([`mesin_pengurut.py:L37-L70`](file:///home/maulln/Documents/KELOMPOK%204/proyek_sorting_kerja/mesin_pengurut.py#L37-L70)) | Loop Python murni membaca 1 baris per iterasi, membuat `csv.reader([baris.decode(...)])` 10 juta kali, memanggil `np.float64(nilai).tobytes()` dan `fk.write()` 10 juta kali! | **Bottleneck terbesar pada waktu total**. Pembuatan objek `csv.reader` dan `np.float64` sebanyak $10^7$ kali adalah beban interpreter Python murni yang bersifat 100% serial. |
| 2 | **Tahap 4: `_gabung` (K-Way Merge)** ([`mesin_pengurut.py:L85-L114`](file:///home/maulln/Documents/KELOMPOK%204/proyek_sorting_kerja/mesin_pengurut.py#L85-L114)) | Loop `while tumpukan:` berjalan di interpreter Python murni dengan `heapq.heappop` / `heappush` sebanyak 10 juta kali, mengakses elemen `np.memmap` satu per satu (`float(kunci[...])`). | Pada Quick Sort 10 juta record, waktu K-Way Merge di Python justru **lebih lama daripada waktu sorting paralel di Numba itu sendiri**, sehingga menghancurkan *speedup* paralel! (Hukum Amdahl). |
| 3 | **Tahap 5: `ekspor_hasil`** ([`mesin_pengurut.py:L230-L279`](file:///home/maulln/Documents/KELOMPOK%204/proyek_sorting_kerja/mesin_pengurut.py#L230-L279)) | Melakukan `masukan.seek(int(indeks[posisi]))` + `readline()` sebanyak 10 juta kali secara acak (*random I/O*), lalu menulis & hashing satu per satu. | 10 juta *random seek* merusak *sequential prefetch* OS/disk. Di SSD NVMe masih tertolong page cache, tetapi di HDD mekanis bisa memakan waktu berpuluh menit. |
| 4 | **Stabilitas & Worst-Case Pivot** ([`algoritma_urut.py:L42-L71`](file:///home/maulln/Documents/KELOMPOK%204/proyek_sorting_kerja/algoritma_urut.py#L42-L71)) | Quick Sort tidak stabil (*unstable*), tidak memiliki *fallback* ke Heap Sort bila terjadi *worst-case* $O(n^2)$ (pola *median-of-3 killer*), dan tidak memakai *Insertion Sort* untuk sub-array kecil. | Pada distribusi data patologis atau banyak nilai duplikat (seperti kolom `Age` 18–65 pada 10 juta record), partisi dapat menjadi kurang optimal dan urutan relatif `Customer_ID` tidak terjaga. |

---

## BAGIAN II: ROADMAP PENGEMBANGAN LANJUTAN SKALA 10 JUTA HINGGA 1 MILIAR RECORD

Berikut adalah rancangan pengembangan lanjutan yang konkret, terukur, dan dapat dijadikan materi **Saran / Pengembangan Lanjutan** yang sangat impresif di hadapan dosen penguji.

### Pengembangan 1: Memindahkan K-Way Merge (`_gabung`) ke Numba `@njit` + Parallel Tree-Based Merge

**Masalah**: Saat ini `_gabung` memakan porsi terbesar dari `waktu_komputasi` pada Quick Sort 10 juta record karena menjalankan 10 juta operasi `heapq` di bytecode Python.

**Solusi Tahap 1A — Min-Heap K-Way Merge di Numba `@njit(nogil=True)`**:
- Alih-alih menggunakan `heapq` Python (yang membungkus setiap angka menjadi tuple Python di heap memori), kita mengimplementasikan *binary min-heap* primitif langsung dengan dua array NumPy kecil berukuran $k$: `heap_val = np.empty(k, dtype=np.float64)` dan `heap_part = np.empty(k, dtype=np.int64)`.
- Operasi `sift_down` pada array berukuran $k \le 12$ sepenuhnya berada di dalam **register CPU / L1d cache**.
- **Estimasi Dampak**: Memangkas waktu K-Way Merge 10 juta record dari kisaran **belasan detik (Python)** menjadi **< 0,5 detik (kode mesin native)** — percepatan **20x–40x**, yang secara langsung mendongkrak *Speedup* Quick Sort paralel dari di bawah 1x menjadi **3x–5x**!

**Solusi Tahap 1B — Parallel Multi-Way Merge (Merge Path / Binary Search Splitters)**:
- Untuk skala > 50 juta record dengan $p$ core, penggabungan serial tetap menjadi bottleneck Amdahl.
- Dengan algoritma **Parallel Merge Path** (atau *Parallel Sampled Splitters*): kita mengambil $p - 1$ nilai pemisah (*splitters*) secara kuantil, lalu menggunakan *binary search* ($O(k \log(N/k))$) untuk mencari titik potong di tiap partisi. Setiap core kemudian melakukan K-Way Merge secara **paralel penuh** untuk rentang nilai masing-masing langsung ke posisi akhir di `hasil_offset.bin`.

---

### Pengembangan 2: Akselerasi Pembacaan & Indeksasi CSV (Tahap 1)

**Masalah**: `_baca_indeks_csv` membuat `csv.reader` dan memanggil `fk.write()` 10 juta kali dalam 1 thread Python.

**Solusi Bertingkat**:
1. **Optimasi Tanpa Tambah Dependensi (Batch Buffering + `struct` / `split`)**:
   - Karena format CSV pelanggan standar tidak mengandung koma di dalam tanda kutip (*unquoted numeric & string fields*), membaca blok 64 MiB sekaligus, memisahkan baris dengan `b"\n"`, mengekstrak kolom ke-`posisi` langsung dalam `bytes` (tanpa `.decode("utf-8")` seluruh baris), dan menulis hasil ke `kunci.bin` / `offset.bin` per *batch* 100.000 record menggunakan array NumPy dapat mempercepat pembacaan **4x–8x**.
2. **Parallel Byte-Chunked CSV Parsing**:
   - File CSV 689 MB dibagi menjadi $W$ potongan byte (misal tiap 115 MB). Setiap worker melompat ke `chunk_start`, maju hingga karakter `\n` pertama agar sejajar dengan batas baris, lalu mem-parsing hingga `chunk_end` secara paralel di seluruh core!
3. **Migrasi Format Penyimpanan (Produksi Big Data)**:
   - Mengganti CSV teks dengan format biner kolumnar **Apache Parquet** atau **Apache Arrow IPC (Feather)**. Membaca 1 kolom numerik `Total_Spent` dari 10 juta baris pada format Parquet hanya membaca ~80 MB terkompresi tanpa *string-to-float parsing* (selesai dalam < 0,2 detik).

---

### Pengembangan 3: Algoritma Sorting Generasi Lanjut (Introsort & Radix Sort $O(n)$)

Untuk menjawab pertanyaan penguji *"Apakah Quick Sort sudah algoritma tercepat yang mungkin dibuat?"*:

1. **Introsort (Hybrid Quick Sort + Heap Sort + Insertion Sort)**:
   - Standar industri (dipakai di `std::sort` C++):
     - Gunakan Quick Sort dengan pivot **Median-of-Three** (atau Tukey's Ninther).
     - Jika ukuran sub-array $\le 32$ elemen, beralih ke **Insertion Sort** (overhead loop sangat kecil dan 100% di L1 cache).
     - Jika kedalaman partisi melebihi $2 \lfloor \log_2 n \rfloor$, otomatis beralih ke **Heap Sort** sehingga menjamin *worst-case* tetap **$O(n \log n)$** dan kebal terhadap serangan input patologis.
2. **LSD/MSD Radix Sort untuk `float64` — Kompleksitas Linear $O(n)$**:
   - Semua algoritma berbasis perbandingan (*comparison-based*: Quick, Merge, Heap, Timsort) memiliki batas bawah matematis $\Omega(n \log n)$.
   - Karena kunci pengurutan di proyek ini adalah `IEEE-754 float64` (64-bit), kita dapat menerapkan **Radix Sort non-perbandingan** berkecepatan **$O(8 \cdot n) = O(n)$** (8 pass × 8-bit / 256 bucket) menggunakan trik pemetaan bit IEEE-754 ke `uint64` yang mempertahankan urutan (*order-preserving bit-flip*):
     - Jika bit tanda (bit-63) adalah `0` (bilangan positif): balik bit-63 saja (`u ^ 0x8000000000000000`).
     - Jika bit tanda adalah `1` (bilangan negatif): balik seluruh 64 bit (`~u`).
   - Setelah konversi bit $O(1)$ tersebut, urutan numerik `float64` identik 100% dengan urutan `uint64` biasa! Radix Sort 8-pass di Numba `@njit` dapat mengurutkan 10 juta `float64` dalam hitungan **< 0,3 detik** secara paralel.

---

### Pengembangan 4: Stabilitas Sorting (*Stable Sort*) dan Multi-Kolom (*Composite Key*)

- **Menjamin Stability**: Saat ini jika dua pelanggan memiliki `Age = 30`, Quick Sort bisa menukar urutan `Customer_ID` mereka. Caranya agar stabil tanpa menambah memori: saat perbandingan `kunci[a] == kunci[b]`, gunakan `offset[a] < offset[b]` sebagai *tie-breaker* (karena `offset` di file CSV sumber selalu monotonik naik sesuai urutan baris asli).
- **Multi-Kolom Sorting**: Menggunakan *structured NumPy dtype* (misalnya `np.dtype([("k1", "f8"), ("k2", "f8"), ("off", "i8")])`) atau melakukan *radix/stable sort* berurutan dari kolom sekunder ke kolom primer.

---

### Pengembangan 5: Ekspor CSV Tanpa 10 Juta Random Seek

**Masalah**: `ekspor_hasil` melakukan 10 juta `masukan.seek()` acak yang menjadi bottleneck I/O.

**Solusi — Two-Pass Bucketed Sequential Export**:
- Alih-alih melompat acak ke seluruh file 689 MB sebanyak 10 juta kali:
  1. Kita sudah tahu hasil akhir akan dipecah menjadi $B = 10$ file (`hasil_terurut_001.csv` .. `010.csv`), masing-masing 1 juta baris.
  2. Jika RAM mencukupi untuk 1 bucket (~69 MB teks CSV): lakukan **1 kali pemindaian sekuensial** pada CSV sumber, atau petakan CSV sumber dengan `mmap` (read-only) lalu paralelkan penulisan 10 file keluaran sekaligus (Worker 1 menulis `hasil_terurut_001.csv`, ..., Worker 6 menulis `hasil_terurut_006.csv` secara simultan!).
  3. Untuk skenario RAM sangat ketat pada 100 juta+ data: lakukan *scatter* sekuensial ke $B$ file bucket sementara (1 kali baca sekuensial), lalu urutkan dan tulis tiap bucket secara independen di RAM. Semua operasi disk berubah dari *random I/O* menjadi **100% sequential I/O**.

---

### Pengembangan 6: Skalabilitas Out-of-Core (> RAM) dan Komputasi Terdistribusi (100 Juta – 1 Miliar Record)

Jika ukuran data tumbuh hingga **100 juta record (~7 GB CSV, 1,6 GB indeks)** atau **1 miliar record (~70 GB CSV, 16 GB indeks)** yang melampaui kapasitas RAM satu mesin:

```mermaid
flowchart TB
    subgraph DIST["Arsitektur Terdistribusi (100M - 1B+ Record)"]
        M["Coordinator / Master Node\n(Sample Splitters & Orkestrasi)"]
        M --> W1["Worker Node 1\n(External Sort + NVMe)"]
        M --> W2["Worker Node 2\n(External Sort + NVMe)"]
        M --> W3["Worker Node N\n(External Sort + NVMe)"]
        W1 <-->|"Range Shuffle\n(Arrow Flight / gRPC)"| W2
        W2 <-->|"Range Shuffle\n(Arrow Flight / gRPC)"| W3
        W1 --> S["Distributed Storage\n(Parquet Shards + SHA-256 Manifest)"]
        W2 --> S
        W3 --> S
    end
```

1. **Single-Node Out-of-Core (External Merge Sort)**:
   - Memecah input menjadi *runs* seukuran anggaran RAM aman (misal 2 GB per run), mengurutkan tiap run di RAM dengan Introsort/Radix Sort paralel, menulisnya ke disk sebagai *sorted run*, lalu menggabungkan seluruh run dengan **Multi-Pass K-Way Merge** menggunakan *read/write buffer* tetap (misal 4 MB per run).
2. **Multi-Node Distributed Sorting (Evolusi dari Konsep Master-Worker TCP/IP di Makalah)**:
   - Konsep Master-Worker TCP/IP yang dahulu direncanakan sebagai fitur Beta di makalah dapat direalisasikan secara modern menggunakan **Sample Sort Terdistribusi**:
     1. Setiap node mengambil sampel acak kecil dari data lokalnya dan mengirimkannya ke Master.
     2. Master menentukan batas kuantil (*global splitters*) untuk membagi rentang nilai secara merata ke $N$ node.
     3. Setiap node men-shuffle data ke node tujuan sesuai rentang nilai (menggunakan protokol biner berkecepatan tinggi seperti **Apache Arrow Flight / gRPC**, bukan JSON/pickle over raw TCP).
     4. Setiap node mengurutkan partisi akhirnya secara lokal -> hasil akhir sudah terurut global tanpa perlu K-Way Merge terpusat di Master!
