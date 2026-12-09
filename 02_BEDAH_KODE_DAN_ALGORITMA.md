# Bedah Kode Sumber dan Analisis Algoritma Lengkap

Dokumen ini membedah secara mendalam seluruh **8 berkas Python** pada [`proyek_sorting_kerja/`](file:///home/maulln/Documents/KELOMPOK%204/proyek_sorting_kerja), lengkap dengan fungsi, parameter, logika algoritma, kompleksitas matematis, serta alasan di balik setiap detail implementasi.

---

## 1. [`algoritma_urut.py`](file:///home/maulln/Documents/KELOMPOK%204/proyek_sorting_kerja/algoritma_urut.py) — Kernel Sorting Numba JIT (106 Baris)

Berkas ini adalah inti komputasi yang mengeksekusi pengurutan pada array `kunci` (`float64`) sambil ikut menukar array `offset` (`int64`) agar relasi ke baris asli CSV tidak pernah putus.

### 1.1 Perbandingan Kompleksitas Tiga Algoritma

| Algoritma | Best Case | Average Case | Worst Case | Memori Tambahan (*Auxiliary Space*) | Stabil (*Stable*)? | Karakteristik pada $N = 10.000.000$ |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| **Bubble Sort** (`_bubble`) | $O(n)$ (karena *early exit*) | $O(n^2)$ | $O(n^2)$ | $O(1)$ (*in-place*) | Ya | Memerlukan $\approx 5 \times 10^{13}$ perbandingan. Sangat lambat meski sudah dikompilasi Numba. |
| **Selection Sort** (`_selection`) | $O(n^2)$ | $O(n^2)$ | $O(n^2)$ | $O(1)$ (*in-place*) | Tidak | Jumlah pertukaran (*swap*) maksimal $n - 1$, tetapi perbandingan tetap $\frac{n(n-1)}{2} \approx 5 \times 10^{13}$. |
| **Quick Sort** (`_quick`) | $O(n \log n)$ | $O(n \log n)$ | $O(n^2)$ (kasus patologis pivot) | $O(\log n)$ (stack eksplisit) | Tidak | Hanya $\approx 2,3 \times 10^8$ operasi dasar. Selesai dalam hitungan detik untuk 10 juta data. |

### 1.2 Bedah Fungsi demi Fungsi

1. **`_bubble(kunci, offset, awal, akhir, menurun, batal)`** ([L7-L22](file:///home/maulln/Documents/KELOMPOK%204/proyek_sorting_kerja/algoritma_urut.py#L7-L22))
   - **Cara kerja**: Melakukan *pass* dari `awal` hingga `batas` yang menyusut setiap iterasi (`range(akhir - 1, awal, -1)`). Elemen yang salah posisi dibanding tetangganya langsung ditukar bersama `offset`-nya.
   - **Optimasi *Early Exit***: Variabel `berubah = False` disetel di tiap iterasi luar. Jika dalam satu *pass* penuh tidak ada satu pun pertukaran (`if not berubah: break`), array dijamin sudah terurut sehingga loop langsung berhenti ($O(n)$ pada data terurut).
   - **Pengecekan Batal**: Mengecek `batal[0]` setiap awal *pass* dan setiap `i % 8192 == 0` di dalam loop dalam agar tidak memperlambat CPU tetapi tetap responsif terhadap tombol batal.

2. **`_selection(kunci, offset, awal, akhir, menurun, batal)`** ([L25-L39](file:///home/maulln/Documents/KELOMPOK%204/proyek_sorting_kerja/algoritma_urut.py#L25-L39))
   - **Cara kerja**: Untuk setiap posisi `i`, mencari indeks `terbaik` (nilai terbesar jika `menurun=True`, atau terkecil jika `menurun=False`) pada rentang `[i + 1, akhir)`. Pertukaran (`swap`) hanya dilakukan **maksimal 1 kali per iterasi luar** jika `terbaik != i`.
   - **Mengapa lebih sedikit *write* dibanding Bubble Sort?** Pada Bubble Sort, setiap perbandingan yang salah memicu operasi tulis ke `memmap`. Pada Selection Sort, operasi tulis ke memori jauh lebih jarang, namun jumlah perbandingan tetap kuadratik $O(n^2)$.

3. **`_quick(kunci, offset, awal, akhir, menurun, batal)`** ([L42-L71](file:///home/maulln/Documents/KELOMPOK%204/proyek_sorting_kerja/algoritma_urut.py#L42-L71))
   - **Desain Iteratif (Non-Rekursif)**: Alih-alih memakai fungsi rekursif (yang berisiko memicu *Stack Overflow* pada jutaan data), implementasi ini menggunakan stack manual `tumpukan = [(awal, akhir - 1)]`.
   - **Strategi Pivot Tengah & Partisi Dua Arah (*Hoare-style*)**:
     - Memilih `pivot = kunci[(kiri + kanan) // 2]` untuk menghindari kasus terburuk $O(n^2)$ pada data yang sudah terurut atau terbalik (yang sering terjadi jika pivot selalu diambil dari ujung kiri/kanan).
     - Pointer `i` bergerak ke kanan mencari elemen yang melanggar urutan terhadap pivot, sementara pointer `j` bergerak ke kiri. Saat `i <= j`, keduanya ditukar bersama `offset`.
   - **Optimasi Pembatasan Kedalaman Stack (`if j - kiri < kanan - i`)** ([L64-L71](file:///home/maulln/Documents/KELOMPOK%204/proyek_sorting_kerja/algoritma_urut.py#L64-L71)):
     - Bagian partisi yang **lebih kecil** dimasukkan ke `tumpukan`, sedangkan bagian yang **lebih besar** langsung diproses pada iterasi `while kiri < kanan` berikutnya (*tail-call elimination*).
     - Dengan trik ini, ukuran `tumpukan` secara matematis **dijamin tidak pernah melebihi $\lceil \log_2 n \rceil$** (maksimal ~24 elemen stack untuk 10 juta data!).

4. **`_sortir_bagian(argumen)`** ([L74-L83](file:///home/maulln/Documents/KELOMPOK%204/proyek_sorting_kerja/algoritma_urut.py#L74-L83))
   - Fungsi *entry point* untuk `ThreadPoolExecutor` dan `ProcessPoolExecutor`.
   - Menerima satu `tuple` berisi `(metode, jalur_kunci, jalur_offset, jalur_batal, awal, akhir, menurun)`. Hanya menerima tipe primitif (`str`, `int`, `bool`) sehingga biaya serialisasi `pickle` untuk proses anak nyaris nol.
   - Membuka `np.memmap` dengan `mode="r+"` untuk kunci & offset dan `mode="r"` untuk `batal`, memanggil kernel yang sesuai, lalu memanggil `.flush()` agar perubahan dipastikan sinkron ke disk/OS buffer.

5. **`_terurut(kunci, awal, akhir, menurun)`** ([L88-L95](file:///home/maulln/Documents/KELOMPOK%204/proyek_sorting_kerja/algoritma_urut.py#L88-L95))
   - Kernel Numba berkecepatan $O(n)$ untuk memvalidasi bahwa setiap pasangan bersebelahan `kunci[i-1]` dan `kunci[i]` memenuhi relasi urutan yang diminta.

6. **`panaskan_kernel()`** ([L98-L106](file:///home/maulln/Documents/KELOMPOK%204/proyek_sorting_kerja/algoritma_urut.py#L98-L106))
   - Menjalankan `_bubble`, `_selection`, `_quick`, dan `_terurut` pada array dummy 3 elemen `[3.0, 1.0, 2.0]`.
   - **Tujuan**: Memicu kompilasi JIT Numba (atau memuat cache JIT) **sebelum** timer benchmark dimulai, sehingga waktu kompilasi pertama tidak mencemari hasil pengukuran performa (`waktu_sort`).

---

## 2. [`mesin_pengurut.py`](file:///home/maulln/Documents/KELOMPOK%204/proyek_sorting_kerja/mesin_pengurut.py) — Orkestrator Pipeline & Ekspor (279 Baris)

### 2.1 Konstanta Domain ([L23-L34](file:///home/maulln/Documents/KELOMPOK%204/proyek_sorting_kerja/mesin_pengurut.py#L23-L34))
- `ALGORITMA`: `("Bubble Sort", "Selection Sort", "Quick Sort")`
- `ATRIBUT`: 5 kolom numerik yang dapat menjadi kunci pengurutan:
  - `Age` (Umur)
  - `Annual_Income` (Pendapatan Tahunan)
  - `Purchase_Frequency` (Frekuensi Pembelian)
  - `Average_Spending_Per_Transaction` (Rata-rata Transaksi)
  - `Total_Spent` (Total Pengeluaran)
- `KOLOM_WAJIB`: 9 kolom standar dataset pelanggan (`Customer_ID`, `Age`, `Gender`, `City`, `Annual_Income`, `Purchase_Frequency`, `Average_Spending_Per_Transaction`, `Preferred_Product_Category`, `Total_Spent`).

### 2.2 Bedah Fungsi demi Fungsi

1. **`_baca_indeks_csv(...)`** ([L37-L70](file:///home/maulln/Documents/KELOMPOK%204/proyek_sorting_kerja/mesin_pengurut.py#L37-L70))
   - Membuka CSV sumber dalam mode `"rb"` (biner) agar `sumber.tell()` mengembalikan byte offset yang akurat (di mode teks Python, `tell()` tidak boleh dicampur dengan `readline()` atau bisa menghasilkan *opaque cookie*).
   - Mendekode header dengan `utf-8-sig` untuk otomatis membersihkan BOM (*Byte Order Mark*) jika file berasal dari Excel Windows.
   - Memvalidasi keberadaan seluruh `KOLOM_WAJIB`.
   - Menulis pasangan `(np.float64(nilai).tobytes(), np.int64(awal).tobytes())` ke `kunci.bin` dan `offset.bin`, serta melapor progres setiap 100.000 record.

2. **`_rentang(jumlah, pekerja)`** ([L73-L82](file:///home/maulln/Documents/KELOMPOK%204/proyek_sorting_kerja/mesin_pengurut.py#L73-L82))
   - Membagi `jumlah` data menjadi `pekerja_efektif = min(jumlah, pekerja)` potongan seimbang menggunakan `ukuran_dasar, sisa = divmod(jumlah, pekerja_efektif)`.
   - Contoh: `_rentang(10, 4)` menghasilkan `[(0, 3), (3, 6), (6, 8), (8, 10)]` — panjangnya `3, 3, 2, 2` (selisih maksimal 1).

3. **`_gabung(...)` — Algoritma K-Way Merge** ([L85-L114](file:///home/maulln/Documents/KELOMPOK%204/proyek_sorting_kerja/mesin_pengurut.py#L85-L114))
   - Menggunakan modul standar `heapq` (binary min-heap).
   - Memelihara daftar indeks aktif `posisi[nomor]` dan batas atas `akhir[nomor]` untuk tiap partisi $0 \dots k-1$.
   - Karena `heapq` adalah *min-heap*, untuk urutan menurun (`menurun=True`), kunci dimasukkan sebagai `-nilai`.
   - Kompleksitas waktu: $O(N \log k)$ di mana $k$ adalah jumlah partisi/pekerja. Karena $k$ kecil (misal 6 atau 12), $\log_2 k \approx 2,6 \dots 3,6$, sangat efisien.
   - Melakukan pengecekan akhir: `if ditulis != jumlah: raise RuntimeError(...)` untuk memastikan **tidak ada satu pun record yang hilang atau terduplikasi**.

4. **`urutkan_berkas(...)`** ([L117-L227](file:///home/maulln/Documents/KELOMPOK%204/proyek_sorting_kerja/mesin_pengurut.py#L117-L227))
   - **Validasi Pra-Kondisi**: Memvalidasi kolom, algoritma, mode (`Serial`/`Thread`/`Process`), jumlah pekerja minimal (minimal 2 untuk mode paralel), batas hardware via `batas_worker()`, keberadaan berkas sumber, serta ruang disk bebas minimal `max(256 MB, ukuran_csv // 2)`.
   - **Direktori Kerja Temporer**: Menggunakan `tempfile.TemporaryDirectory(prefix="sorting_", dir=tujuan_dir)` agar file sementara berada di partisi disk yang sama dengan tujuan (memungkinkan `os.replace()` berjalan atomik dan instan tanpa menyalin file antar partisi) serta otomatis dibersihkan meski terjadi error atau pembatalan.
   - **Pengukuran Waktu Terpisah** menggunakan `time.perf_counter()` (jam monotonik resolusi tertinggi di Python):
     - `waktu_baca`: Ekstraksi kunci dan offset dari CSV.
     - `waktu_sort`: Eksekusi sorting (serial atau paralel).
     - `waktu_validasi`: Verifikasi urutan tiap partisi dengan `_terurut`.
     - `waktu_gabung`: Penyalinan (serial) atau K-Way Merge (paralel).
     - `waktu_total`: Total keseluruhan sejak mulai baca hingga file indeks final selesai.
   - Mengembalikan `dict` hasil berisi semua metrik waktu, metadata konfigurasi, dan `jalur_indeks` (`indeks_terurut_<timestamp_ns>.bin`).

5. **`ekspor_hasil(...)`** ([L230-L279](file:///home/maulln/Documents/KELOMPOK%204/proyek_sorting_kerja/mesin_pengurut.py#L230-L279))
   - Memvalidasi `1 <= batas_record <= 1_048_575` (batas baris Excel 1.048.576 dikurangi 1 baris header).
   - Memeriksa ruang disk bebas minimal `max(256 MB, ukuran_csv_sumber)`.
   - Membaca `indeks_terurut_*.bin`, melompat (`seek`) ke posisi byte tiap record pada CSV sumber, menulis baris ke `hasil_terurut_001.csv` dst., sambil menghitung `hashlib.sha256()` secara *streaming*.
   - Menulis `manifest_hasil.json` yang memuat format, total record, batas per file, jumlah file, parameter sorting, dan daftar rincian (nama file, jumlah record, hash SHA-256, ukuran byte).

---

## 3. [`pantau_sumber_daya.py`](file:///home/maulln/Documents/KELOMPOK%204/proyek_sorting_kerja/pantau_sumber_daya.py) — Pemantau Hardware & Pengaman (95 Baris)

1. **`_core_fisik_tersedia(logis_tersedia, cpu_diizinkan)`** ([L9-L24](file:///home/maulln/Documents/KELOMPOK%204/proyek_sorting_kerja/pantau_sumber_daya.py#L9-L24))
   - Membaca topologi CPU Linux dari `/sys/devices/system/cpu/cpu<N>/topology/physical_package_id` dan `core_id` untuk membedakan *physical core* sejati dari *Hyper-Threading/SMT logical thread*.
2. **`kapasitas_cpu()`** ([L27-L44](file:///home/maulln/Documents/KELOMPOK%204/proyek_sorting_kerja/pantau_sumber_daya.py#L27-L44))
   - Mengembalikan `dict`: `fisik`, `logis`, `core_tersedia_aplikasi`, `tersedia_aplikasi`.
   - Pada perangkat uji saat ini, terdeteksi: **6 core fisik** dan **12 logical processor** (semuanya tersedia untuk aplikasi).
3. **`batas_worker(kapasitas, mode)`** ([L47-L54](file:///home/maulln/Documents/KELOMPOK%204/proyek_sorting_kerja/pantau_sumber_daya.py#L47-L54))
   - `Process` -> `core_tersedia_aplikasi`, `Thread` -> `tersedia_aplikasi`, `Serial` -> `1`.
4. **`kondisi_sumber_daya()`** ([L57-L68](file:///home/maulln/Documents/KELOMPOK%204/proyek_sorting_kerja/pantau_sumber_daya.py#L57-L68))
   - Mengukur penggunaan CPU (`interval=0.2` detik) dan RAM via `psutil.virtual_memory()`.
   - Menetapkan flag `ram_tertekan = memori.available < 2 * 1024**3` (< 2 GB) dan `cpu_tinggi = cpu >= 80.0`.
5. **`pesan_peringatan(kondisi, pekerja, mode)`** ([L71-L95](file:///home/maulln/Documents/KELOMPOK%204/proyek_sorting_kerja/pantau_sumber_daya.py#L71-L95))
   - Menghasilkan daftar peringatan ramah pengguna jika CPU sudah tinggi (>= 80%), pengguna memilih seluruh kapasitas worker, atau RAM di bawah batas aman 2 GB.

---

## 4. [`benchmark.py`](file:///home/maulln/Documents/KELOMPOK%204/proyek_sorting_kerja/benchmark.py) — Mesin Eksperimen & Metrik Kinerja (74 Baris)

Fungsi utama **`jalankan_benchmark(...)`** ([L15-L74](file:///home/maulln/Documents/KELOMPOK%204/proyek_sorting_kerja/benchmark.py#L15-L74)):
- Memanggil `panaskan_kernel()` terlebih dahulu agar waktu kompilasi JIT tidak bias ke algoritma pertama.
- Menjalankan **9 kombinasi** secara berurutan: `3 Algoritma (Bubble, Selection, Quick)` $\times$ `3 Mode (Serial, Thread, Process)`.
- Menghapus file indeks biner hasil tiap iterasi (`Path(...).unlink(missing_ok=True)`) agar disk tidak penuh saat benchmark 9 kali berjalan.
- **Definisi Metrik Kinerja yang Digunakan**:
  - **Waktu Komputasi**:
    $$T_{\text{komputasi}} = T_{\text{sort}} + T_{\text{gabung}}$$
    *(Alasan ilmiah: $T_{\text{baca}}$ adalah I/O disk yang identik di semua mode, dan $T_{\text{validasi}}$ adalah cek integritas; dengan fokus pada $T_{\text{sort}} + T_{\text{gabung}}$, kita mengukur secara murni percepatan komputasi paralel termasuk overhead K-Way Merge).*
  - **Speedup**:
    $$S(p) = \frac{T_{\text{serial}}}{T_{\text{paralel}}(p)}$$
  - **Efisiensi Paralel (%)**:
    $$E(p) = \frac{S(p)}{p} \times 100\%$$
    (Untuk mode Serial, efisiensi ditetapkan `100.0%`).
- Menyimpan laporan lengkap ke berkas JSON `laporan_benchmark_<timestamp_ns>.json`.

---

## 5. [`antarmuka_utama.py`](file:///home/maulln/Documents/KELOMPOK%204/proyek_sorting_kerja/antarmuka_utama.py) — Aplikasi Desktop GUI (541 Baris)

Kelas **`AplikasiUtama(ctk.CTk)`** mengatur seluruh interaksi pengguna:
- **Tema & Layout**: Mode gelap (`dark`), tema biru (`blue`), ukuran awal `1280x820` (minimum `1060x700`), terbagi menjadi 2 panel:
  - **Panel Kiri (`CTkScrollableFrame`, lebar 390px)**: Bagian **Dataset**, **Pengaturan Pengurutan** (Atribut, Algoritma, Arah, Mode Eksekusi, serta frame dinamis `frame_paralel` berisi Jenis Paralel, Jumlah Worker, dan Kartu Kapasitas Perangkat), serta bagian **Tindakan** (Mulai, Batal, Benchmark, Ekspor).
  - **Panel Kanan**: Judul **Hasil Pengujian**, label status dinamis, `CTkProgressBar`, dan `CTkTextbox` ringkasan hasil (*read-only*).
- **Mekanisme Penting**:
  - `_perubahan_mode()` & `_perubahan_jenis_paralel()`: Menampilkan/menyembunyikan opsi paralel secara dinamis dan menyesuaikan batas pilihan dropdown worker sesuai core fisik vs logical processor.
  - `_pilih_csv()` & `_hitung_metadata()`: Menghitung jumlah record dan validasi 9 kolom wajib secara asinkron dengan penjaga `self.generasi_dataset`.
  - `_mulai()`: Menjalankan pemeriksaan berjenjang (dataset siap -> validasi worker -> cek RAM < 2 GB -> peringatan CPU/full worker -> konfirmasi khusus jika memilih algoritma $O(n^2)$ Bubble/Selection Sort) sebelum menjalankan `_jalankan()` di daemon thread.
  - `_benchmark()`: Menyamakan jumlah worker Process dan Thread (`min(core_fisik, logical)`) agar eksperimen adil, lalu menjalankan `jalankan_benchmark` di daemon thread.
  - `_periksa_antrean()`: Loop polling setiap 100 ms (`self.after(100, ...)`) yang memproses pesan `"progres"`, `"metadata"`, `"metadata_gagal"`, `"selesai"`, `"gagal"`, `"ekspor"`, dan `"benchmark"`.
  - `_pantau_ram()`: Loop polling setiap 3 detik (`self.after(3000, ...)`) yang menawarkan pembatalan jika RAM tersedia turun di bawah 1 GB saat pengurutan aktif.
  - `_tutup()`: Mencegah penutupan jendela secara tidak sengaja saat proses berjalan; jika pengguna konfirmasi tutup, ia memicu `self.batal.set()` sebelum `self.destroy()`.

---

## 6. Utilitas Pendukung: Generator, Verifikasi, dan Pengujian

### 6.1 [`generator_data.py`](file:///home/maulln/Documents/KELOMPOK%204/proyek_sorting_kerja/generator_data.py) (56 Baris)
- Menghasilkan dataset pelanggan sintetis deterministik menggunakan `random.Random(seed)` (default `seed=2026`, `jumlah=10_000_000`).
- Memeriksa ketersediaan ruang disk (estimasi `jumlah * 80` byte) sebelum mulai menulis dengan buffer 1 MB (`buffering=1024 * 1024`).
- Kolom yang dibangkitkan:
  - `Customer_ID`: `C00000001` .. `C10000000`
  - `Age`: bilangan bulat 18–65
  - `Gender`: `Male` / `Female`
  - `City`: 12 kota Indonesia (Jakarta, Bandung, Surabaya, Bekasi, Purwakarta, Bogor, Semarang, Yogyakarta, Makassar, Medan, Depok, Tangerang)
  - `Annual_Income`: Rp 3.000.000 – Rp 25.000.000 (2 desimal)
  - `Purchase_Frequency`: 1–40
  - `Average_Spending_Per_Transaction`: Rp 25.000 – Rp 2.525.000 (2 desimal)
  - `Preferred_Product_Category`: 7 kategori (Electronics, Fashion, Food, Books, Home, Sports, Beauty)
  - `Total_Spent`: `round(frekuensi * rata_transaksi, 2)`

### 6.2 [`verifikasi_ekspor.py`](file:///home/maulln/Documents/KELOMPOK%204/proyek_sorting_kerja/verifikasi_ekspor.py) (44 Baris)
- Membaca `manifest_hasil.json` lalu mengaudit setiap file CSV bagian:
  1. Memastikan file fisik ada di disk.
  2. Menghitung ulang hash SHA-256 berkas dengan `hashlib.file_digest(..., "sha256")` dan membandingkannya dengan nilai pada manifest.
  3. Menghitung ulang jumlah record CSV dan mencocokkannya dengan manifest baik per berkas maupun total keseluruhan.
- Keluar dengan kode status `0` jika valid, atau `1` jika ditemukan ketidaksesuaian.

### 6.3 [`uji_integritas.py`](file:///home/maulln/Documents/KELOMPOK%204/proyek_sorting_kerja/uji_integritas.py) (72 Baris)
- Suite pengujian otomatis berbasis `unittest` yang membuat dataset uji 600 record (`seed=91`) di folder temporer dan memverifikasi **4 skenario pengujian**:
  1. `test_semua_algoritma_dan_mode`: Menguji seluruh **9 kombinasi** (3 algoritma $\times$ 3 mode) pada `Total_Spent` menurun, mengekspor dalam potongan 250 record, memeriksa total 600 record, memastikan urutan monotonik menurun (`a >= b`), dan memverifikasi manifest SHA-256 via `verifikasi()`.
  2. `test_batas_worker_mengikuti_topologi_perangkat`: Memverifikasi pemetaan batas worker `Process` (core fisik) vs `Thread` (logical processor) pada skenario 6/12 dan 8/16.
  3. `test_pembagian_rentang_seimbang`: Memverifikasi `_rentang(10, 4)` mencakup 0..10 tanpa celah, total 10, dan selisih antar partisi $\le 1$.
  4. `test_arah_menaik`: Memverifikasi pengurutan menaik (`menurun=False`) pada kolom `Age`.
