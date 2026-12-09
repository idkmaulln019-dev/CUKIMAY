# Panduan Demonstrasi dan Bank Tanya Jawab Dosen Penguji

Dokumen ini dirancang khusus sebagai *playbook* presentasi Anda di hadapan dosen pengampu dan penguji. Tujuannya bukan membuat Anda menghafal teks, melainkan memastikan Anda memahami **mengapa setiap keputusan teknis diambil** dan mampu mendemonstrasikan aplikasi secara terstruktur, tenang, dan meyakinkan.

---

## 1. Checklist Persiapan Sebelum Maju Presentasi (5 Menit Sebelumnya)

1. **Pastikan RAM Lega**: Tutup aplikasi berat (banyak tab browser, IDE yang tidak dipakai) agar RAM tersedia jauh di atas 2 GB (batas aman aplikasi).
2. **Panaskan Cache Numba**: Jalankan perintah berikut satu kali di terminal agar kompilasi JIT tersimpan di `__pycache__`:
   ```bash
   cd "/home/maulln/Documents/KELOMPOK 4/proyek_sorting_kerja"
   .venv/bin/python uji_integritas.py
   ```
   Pastikan seluruh 4 tes lulus (`OK`).
3. **Siapkan Dua Jendela**:
   - Terminal (siap di direktori `proyek_sorting_kerja`) untuk demo CLI (`uji_integritas.py`, `verifikasi_ekspor.py`, dan membuka GUI).
   - Editor kode (opsional, terbuka pada `algoritma_urut.py` dan `mesin_pengurut.py`) jika dosen meminta melihat implementasi kode secara langsung.

---

## 2. Skenario Demonstrasi Terstruktur (4 Babak, Total ~8–10 Menit)

### Babak 1: Pembuktian Kebenaran Sistem via Uji Integritas Otomatis (~1 menit)
**Aksi di Terminal:**
```bash
.venv/bin/python uji_integritas.py
```
**Poin Narasi ke Dosen:**
- "Sebelum mendemokan antarmuka dan performa, kami membuktikan dahulu kebenaran fungsional sistem melalui unit test otomatis."
- "Skrip `uji_integritas.py` menguji seluruh 9 kombinasi (Bubble, Selection, Quick Sort x Serial, Multi-Thread, Multi-Core), mengecek keseimbangan pembagian partisi (`_rentang`), menguji arah menaik dan menurun, mengekspor hasilnya ke CSV terpecah, lalu memverifikasi integritas checksum SHA-256 lewat `verifikasi_ekspor.py`. Semuanya lulus."

### Babak 2: Pengenalan GUI, Deteksi Hardware, dan Benchmark 9 Kombinasi (~3 menit)
**Aksi:**
1. Jalankan GUI: `.venv/bin/python antarmuka_utama.py`.
2. Klik **Pilih dataset CSV** -> pilih [`pelanggan2.csv`](file:///home/maulln/Documents/KELOMPOK%204/proyek_sorting_kerja/pelanggan2.csv) (20.000 record, 1,4 MB).
3. Tunjukkan panel **DATASET** yang langsung menampilkan jumlah record, jumlah kolom, ukuran MB, dan status validasi `Struktur kolom sesuai`.
4. Ubah **Mode eksekusi** dari `Serial` ke `Paralel`. Tunjukkan kartu **KAPASITAS PERANGKAT** (Core Fisik `6 / 6` dan Logical Processor `12 / 12`), lalu ubah **Jenis paralel** antara `Multi-Core (Process)` (batas 2–6 worker) dan `Multi-Thread (Thread)` (batas 2–12 worker).
5. Klik **Benchmark 3 algoritma x 3 mode** -> tunjukkan dialog konfirmasi yang menjelaskan penyetaraan jumlah worker (6 worker untuk Process dan 6 worker untuk Thread agar *apple-to-apple*) -> klik **Yes**.

**Poin Narasi ke Dosen:**
- "Saat dataset dipilih, perhitungan baris berjalan di *background thread* sehingga GUI tidak macet."
- "Perhatikan bahwa sistem otomatis mendeteksi topologi perangkat: mode Process dibatasi sesuai jumlah core fisik (6), sedangkan mode Thread sesuai logical processor (12)."
- "Pada hasil benchmark 9 kombinasi di panel kanan, kita bisa melihat langsung perbandingan `waktu_komputasi`, `speedup`, dan `efisiensi`. Terlihat jelas perbedaan kompleksitas $O(n^2)$ pada Bubble/Selection Sort dibanding $O(n \log n)$ pada Quick Sort, serta perbandingan overhead antara Process dan Thread."

### Babak 3: Demo Skalabilitas & Perbandingan Nyata pada 1 Juta / 10 Juta Data (~3 menit)
**Aksi:**
1. Klik **Pilih dataset CSV** -> pilih [`pelanggan3.csv`](file:///home/maulln/Documents/KELOMPOK%204/proyek_sorting_kerja/pelanggan3.csv) (1.000.000 record) atau [`data/pelanggan_10_juta.csv`](file:///home/maulln/Documents/KELOMPOK%204/proyek_sorting_kerja/data/pelanggan_10_juta.csv) (10.000.000 record).
2. Pilih: Atribut `Total_Spent`, Algoritma `Quick Sort`, Arah `Menurun`.
3. Jalankan sekali pada mode **Serial** -> catat `Waktu pengurutan` dan `Waktu total` di panel kanan.
4. Jalankan sekali pada mode **Paralel -> Multi-Thread (Thread)** (misal 6 atau 12 worker) -> bandingkan penurunan `Waktu pengurutan`, lalu tunjukkan juga adanya komponen `Waktu gabung` (K-Way Merge).
5. *(Opsional untuk menunjukkan fitur keamanan)*: Pilih `Bubble Sort` pada dataset 1 juta/10 juta -> klik **Mulai pengurutan** -> tunjukkan dialog **Konfirmasi algoritma kuadratik** -> klik **Yes**, biarkan berjalan 2–3 detik, lalu klik **Batalkan proses** untuk membuktikan pembatalan kooperatif lintas proses (`batal.bin`) berhenti seketika tanpa merusak aplikasi.

**Poin Narasi ke Dosen:**
- "Sistem sanggup memproses jutaan baris tanpa memuatnya ke tabel GUI atau `list of dict` di RAM karena kami menggunakan *offset indexing* dengan `NumPy memmap` (`kunci.bin` 8 byte + `offset.bin` 8 byte per record)."
- "Setelah tiap worker selesai mengurutkan partisinya, sistem menjalankan validasi urutan per partisi (`_terurut`), lalu menggabungkannya dengan **K-Way Merge** berbasis *min-heap* (`heapq`)."

### Babak 4: Demo Ekspor Kompatibel Excel & Audit SHA-256 (~1–2 menit)
**Aksi:**
1. Setelah sorting `pelanggan3.csv` selesai (atau gunakan hasil 10 juta data yang sudah ada di `data/`), tunjukkan struktur [`data/manifest_hasil.json`](file:///home/maulln/Documents/KELOMPOK%204/proyek_sorting_kerja/data/manifest_hasil.json) yang berisi 10 file `hasil_terurut_001.csv` .. `hasil_terurut_010.csv` (masing-masing 1.000.000 record) beserta checksum SHA-256-nya.
2. *(Atau ekspor dari hasil `pelanggan2.csv` / `pelanggan3.csv` ke folder baru, lalu verifikasi di terminal)*:
   ```bash
   .venv/bin/python verifikasi_ekspor.py <path_ke_manifest_hasil.json>
   ```
   Tunjukkan output: `VALID: checksum dan jumlah seluruh record sesuai manifest.`

**Poin Narasi ke Dosen:**
- "Microsoft Excel hanya sanggup membuka maksimal 1.048.576 baris per lembar kerja. Oleh karena itu fitur ekspor kami memecah hasil menjadi maksimal 1 juta record per file dan menghasilkan `manifest_hasil.json` berisi hash SHA-256 agar keutuhan data pasca-ekspor dapat diaudit secara kriptografis."

---

## 3. Bank Pertanyaan Kritis Dosen Penguji dan Jawaban Mendalam

### Kategori A: Komputasi Paralel, GIL, Speedup, dan Hukum Amdahl

**Q1: "Di Python kan ada GIL (Global Interpreter Lock). Kenapa di aplikasi kalian ada mode Multi-Thread dan justru bisa lebih cepat dari Serial?"**
> **Jawaban:** Betul Pak/Bu, pada kode Python murni GIL memang mencegah dua thread mengeksekusi bytecode secara bersamaan sehingga *multithreading* tidak mempercepat beban CPU-bound. Namun pada proyek ini, seluruh kernel sorting di `algoritma_urut.py` dikompilasi ke kode mesin native menggunakan **Numba dengan dekorator `@njit(nogil=True, cache=True)`**. Opsi `nogil=True` secara eksplisit melepaskan GIL saat thread masuk ke loop komputasi native. Hasilnya, beberapa thread benar-benar dieksekusi paralel di core CPU berbeda tanpa overhead pembuatan proses baru.

**Q2: "Kalau Multi-Thread sudah bisa paralel dengan Numba `nogil=True`, kenapa masih membandingkannya dengan Multi-Core (`ProcessPoolExecutor`)? Apa perbedaan kinerjanya?"**
> **Jawaban:** Justru itu nilai analisisnya dalam mata kuliah Komputasi Paralel.
> - **Multi-Thread (`ThreadPoolExecutor`)** berbagi ruang memori dalam satu proses, *startup overhead*-nya nyaris nol, dan bisa memanfaatkan hingga *logical processor* (SMT/Hyper-Threading).
> - **Multi-Core (`ProcessPoolExecutor`)** menjalankan interpreter Python terpisah di tiap proses (dengan konteks `spawn`). Isolasi memorinya lebih kuat, tetapi memiliki *startup overhead* pembuatan proses OS yang terasa pada dataset kecil (seperti 20.000 data), sehingga pada data kecil Multi-Thread biasanya lebih cepat daripada Multi-Core.

**Q3: "Kenapa `ProcessPoolExecutor` memakai `mp.get_context('spawn')` dan bukan `fork` (default Linux)?"**
> **Jawaban:** Karena aplikasi ini adalah aplikasi GUI (`Tkinter`/`CustomTkinter`) yang sudah memiliki beberapa thread aktif (main thread GUI, thread pemantau batal, background thread). Memanggil `fork()` dari proses yang *multithreaded* di Linux berbahaya karena dapat mewarisi lock OS yang sedang terkunci di thread lain dan menyebabkan *deadlock*. Konteks `spawn` memulai proses anak yang bersih dan aman lintas sistem operasi (Linux maupun Windows).

**Q4: "Kenapa nilai Speedup tidak pernah 100% linear (misalnya 6 worker tapi speedup-nya bukan 6x, efisiensinya di bawah 100%)?"**
> **Jawaban:** Hal ini sesuai dengan **Hukum Amdahl (Amdahl's Law)**:
> $$S(p) = \frac{1}{(1 - P) + \frac{P}{p}}$$
> Bagian yang dapat diparalelkan ($P$) hanyalah pengurutan per partisi. Sementara masih ada bagian yang tetap bersifat **serial** ($1 - P$) dan **overhead paralel**, yaitu:
> 1. Pembuatan pool worker (terutama *spawn* pada `ProcessPoolExecutor`),
> 2. **K-Way Merge (`_gabung`)** yang berjalan secara serial menggunakan *min-heap* $O(N \log k)$,
> 3. *Memory bandwidth* & *cache contention* saat banyak core mengakses memori/disk secara bersamaan.
> Semakin kecil $N$ atau semakin cepat algoritmanya (`Quick Sort` $O(n \log n)$), porsi overhead dan K-Way Merge relatif lebih besar dibanding waktu sorting, sehingga efisiensi `Quick Sort` lebih rendah dibanding algoritma kuadratik ($O(n^2)$) yang waktu komputasi paralelnya sangat dominan.

**Q5: "Mengapa pada `benchmark.py`, rumus Speedup memakai `waktu_komputasi_detik` (`waktu_sort + waktu_gabung`), bukan `waktu_total`?"**
> **Jawaban:** Karena `waktu_total` mencakup `waktu_baca` (membaca file CSV dari disk, yang merupakan I/O serial identik di semua mode) dan `waktu_validasi` (cek keamanan). Jika `waktu_baca` dimasukkan ke perhitungan *speedup*, hasil percepatan komputasi paralel akan tertutup oleh kecepatan baca SSD/HDD. Dengan menggunakan $T_{\text{sort}} + T_{\text{gabung}}$, kita mengukur secara adil percepatan algoritma sorting **sekaligus** menanggung biaya overhead penggabungan paralel (K-Way Merge).

**Q6: "Mengapa pada Benchmark 9 Kombinasi, Multi-Thread tidak memakai 12 worker padahal logical processor ada 12?"**
> **Jawaban:** Agar perbandingan antara Multi-Core (Process) dan Multi-Thread **setara (*fair / apple-to-apple*)**, `antarmuka_utama.py` menyamakan jumlah worker keduanya pada `min(core_fisik_tersedia, logical_tersedia)` (yaitu 6 worker). Pengujian Multi-Thread hingga 12 worker tetap bisa dijalankan secara terpisah dari menu pengurutan utama.

---

### Kategori B: Algoritma Sorting & K-Way Merge

**Q7: "Kenapa Quick Sort kalian ditulis secara iteratif pakai `tumpukan` (stack), bukan rekursif biasa?"**
> **Jawaban:** Pertama, menghindari risiko *RecursionError* / *Stack Overflow* pada dataset jutaan record. Kedua, di dalam implementasi `_quick`, kami menerapkan **optimasi pembatasan kedalaman stack**: partisi yang lebih kecil dimasukkan ke `tumpukan`, sedangkan partisi yang lebih besar langsung dilanjutkan pada loop `while kiri < kanan`. Dengan teknik ini, ukuran stack dijamin maksimal $O(\log n)$ (sekitar 24 item untuk 10 juta data) bahkan pada skenario partisi yang tidak seimbang.

**Q8: "Kenapa pivot Quick Sort diambil dari indeks tengah `(kiri + kanan) // 2`, bukan elemen pertama atau terakhir?"**
> **Jawaban:** Jika pivot selalu diambil dari elemen pertama atau terakhir, maka pada data yang sudah terurut (atau hampir terurut), partisi akan sangat timpang ($0$ dan $n-1$) sehingga Quick Sort jatuh ke kasus terburuk $O(n^2)$. Memilih elemen tengah mencegah degenerasi tersebut pada data yang sudah terurut atau terurut terbalik.

**Q9: "Jelaskan bagaimana K-Way Merge bekerja di fungsi `_gabung`! Dan kenapa untuk urutan menurun nilai kunci diberi tanda minus (`-nilai`)?"**
> **Jawaban:** Setelah $k$ pekerja mengurutkan partisinya masing-masing, kita memiliki $k$ sub-array yang terurut secara internal. Fungsi `_gabung` membuat sebuah *min-heap* (`heapq`) yang berisi tepat 1 elemen terdepan dari setiap partisi dalam format `(kunci, nomor_partisi)`.
> - Setiap langkah, elemen terkecil di puncak heap diambil (`heappop`), offset-nya ditulis ke file hasil, lalu elemen berikutnya dari `nomor_partisi` tersebut dimasukkan ke heap (`heappush`).
> - Karena `heapq` di Python hanya menyediakan **min-heap** (selalu mengeluarkan nilai terkecil), maka untuk pengurutan **menurun (descending)** kita menegasi nilainya (`-nilai`). Nilai asli terbesar (misal `50.000.000`) menjadi nilai negatif terkecil (`-50.000.000`) sehingga selalu keluar paling awal dari min-heap.
> - Kompleksitasnya $O(N \log k)$ karena ada $N$ operasi push/pop pada heap berukuran paling banyak $k$.

**Q10: "Kenapa Bubble Sort dan Selection Sort tetap disertakan padahal sangat lambat pada 10 juta data?"**
> **Jawaban:** Justru untuk membuktikan secara empiris perbedaan kelas kompleksitas $O(n^2)$ vs $O(n \log n)$ sesuai tujuan mata kuliah Komputasi Paralel. Menariknya, pada dataset menengah, Bubble Sort dan Selection Sort sering menunjukkan **efisiensi paralel mendekati ideal** karena rasio waktu komputasi per partisi jauh lebih besar dibanding overhead paralel. Namun meski diparalelkan 6 core sekalipun, algoritma $O(n^2)$ tetap kalah jauh oleh Quick Sort $O(n \log n)$ mode Serial pada data besar — membuktikan prinsip fundamental bahwa **memilih algoritma yang tepat jauh lebih berdampak daripada sekadar menambah core CPU**.

**Q11: "Apa optimasi yang ada di Bubble Sort kalian?"**
> **Jawaban:** Kami menggunakan flag `berubah` (*early exit*). Jika dalam satu lintasan penuh tidak ada satu pun pertukaran elemen, artinya seluruh partisi sudah terurut sehingga loop langsung berhenti (`break`), membuat *best case*-nya menjadi $O(n)$.

---

### Kategori C: Memori (`np.memmap`), Offset Indexing, & Konkurensi

**Q12: "Bagaimana cara program ini mengurutkan 10 juta baris CSV (689 MB) tanpa kehabisan RAM?"**
> **Jawaban:** Kami menggunakan teknik **Offset-Based Indexing dengan `np.memmap`**:
> 1. Saat membaca CSV, kami tidak menyimpan string teks 9 kolom ke RAM. Kami hanya menyimpan 2 angka biner per baris: nilai kunci (`float64`, 8 byte) ke `kunci.bin` dan alamat posisi byte baris pada file CSV (`int64`, 8 byte) ke `offset.bin`.
> 2. Untuk 10 juta baris, total ukurannya hanya 80 MB + 80 MB = 160 MB (jauh lebih kecil dari beberapa GB jika memakai `list of dict`).
> 3. Saat sorting berjalan, setiap penukaran pada `kunci` ikut menukar `offset` di indeks yang sama.
> 4. File `memmap` memungkinkan proses worker mengakses potongan file secara langsung (*zero-copy*) tanpa serialisasi `pickle` antar proses, dan OS mengelola pemuatan halaman memori (*page cache*) secara otomatis.

**Q13: "Apakah tidak terjadi *race condition* ketika 6 worker menulis ke file `kunci.bin` dan `offset.bin` yang sama secara bersamaan?"**
> **Jawaban:** Tidak, karena fungsi `_rentang(jumlah, pekerja)` membagi indeks array menjadi rentang `[awal, akhir)` yang **saling lepas (*disjoint*)** tanpa tumpang tindih. Worker 0 hanya memodifikasi `[0, akhir_0)`, Worker 1 hanya `[akhir_0, akhir_1)`, dan seterusnya. Karena tidak ada alamat memori yang ditulis oleh lebih dari satu worker, proses sorting bebas *race condition* tanpa memerlukan *lock*.

**Q14: "Bagaimana cara tombol 'Batalkan proses' menghentikan proses yang sedang berjalan di dalam `ProcessPoolExecutor` dan kode mesin Numba?"**
> **Jawaban:** `threading.Event` hanya berlaku di dalam satu proses dan tidak bisa dibaca langsung oleh kode native Numba atau proses anak. Oleh karena itu, kami menggunakan mekanisme **Cooperative Cancellation melalui shared memory-mapped file `batal.bin`** berukuran 1 byte (`np.int8`):
> - Saat tombol batal diklik, `self.batal.set()` dipicu di GUI.
> - Thread pemantau `pantau_batal` (polling tiap 50 ms) mendeteksi event tersebut dan menulis angka `1` ke `batal.bin`.
> - Setiap worker (baik Thread maupun Process) memetakan `batal.bin` dalam mode baca, dan kernel Numba memeriksa `batal[0]` secara periodik (tiap iterasi luar dan tiap 8.192 iterasi dalam). Begitu bernilai `1`, kernel langsung `return` dengan bersih.

**Q15: "Kenapa ada variabel `self.generasi_dataset` di `antarmuka_utama.py`?"**
> **Jawaban:** Untuk mencegah *race condition* pada tampilan metadata GUI. Jika pengguna memilih file CSV sangat besar (yang butuh beberapa detik untuk dihitung jumlah barisnya di thread latar belakang), lalu sebelum selesai pengguna langsung mengganti ke file kecil, tanpa `generasi_dataset` hasil file lama yang datang terlambat bisa menimpa informasi file baru. Dengan pencocokan `if generasi != self.generasi_dataset: continue`, hasil usang otomatis dibuang.

---

### Kategori D: Keamanan Sumber Daya, Ekspor, & Integritas Data

**Q16: "Bagaimana sistem mendeteksi jumlah Core Fisik secara akurat jika berjalan di lingkungan terbatas (VM/container/affinity)?"**
> **Jawaban:** Di `pantau_sumber_daya.py`, kami tidak hanya memanggil `os.cpu_count()`. Pertama kami mengecek `cpu_affinity()` proses untuk mengetahui daftar CPU logis yang benar-benar diizinkan oleh OS. Lalu di Linux, kami membaca berkas topologi kernel `/sys/devices/system/cpu/cpu<N>/topology/physical_package_id` dan `core_id` untuk menghitung pasangan unik core fisik yang masuk dalam affinity tersebut. Jika berjalan di OS selain Linux (Windows/macOS), fungsi otomatis *fallback* ke `psutil.cpu_count(logical=False)`.

**Q17: "Mengapa batas ekspor per file CSV dibatasi maksimal 1.048.575 record?"**
> **Jawaban:** Karena batas baris maksimum Microsoft Excel (`.xlsx`/CSV yang dibuka di Excel) adalah tepat **1.048.576 baris**. Karena 1 baris pertama digunakan untuk *header* kolom, maka jumlah record data maksimum agar tidak terpotong di Excel adalah $1.048.576 - 1 = 1.048.575$ record. Secara default aplikasi memakai angka bulat **1.000.000 record per file**, sehingga 10 juta data terpecah rapi menjadi 10 file (`hasil_terurut_001.csv` s.d. `010.csv`).

**Q18: "Untuk apa ada SHA-256 di `manifest_hasil.json` dan skrip `verifikasi_ekspor.py`?"**
> **Jawaban:** Pada proses ekspor data berukuran ratusan megabyte (10 juta baris), kerusakan data akibat gangguan disk, pemotongan tulis, atau modifikasi tak sengaja bisa saja terjadi. Dengan menghitung hash kriptografis **SHA-256** secara *streaming* saat ekspor dan mencatatnya ke `manifest_hasil.json`, pengguna atau auditor dapat membuktikan secara matematis melalui `verifikasi_ekspor.py` bahwa seluruh file CSV utuh 100%, tidak korup satu bit pun, dan total record-nya tepat sama dengan dataset sumber.

**Q19: "Kenapa ekspor CSV dari 10 juta data membutuhkan waktu lebih lama dibanding sorting-nya sendiri?"**
> **Jawaban:** Karena pada tahap `ekspor_hasil`, program melakukan **random disk seek** (`masukan.seek(int(indeks[posisi]))`) sebanyak 10 juta kali untuk mengambil baris teks lengkap dari CSV sumber sesuai urutan baru, lalu menulis 689 MB teks ke disk sekaligus menghitung SHA-256. Operasi ini bersifat *I/O-bound*, berbeda dengan tahap sorting yang bekerja pada array biner terkompresi di *page cache* memori.

---

### Kategori E: Pertanyaan Kritis tentang Makalah vs Kode & Keterbatasan Sistem

**Q20: "Di makalah kalian tertulis dataset 2.000 data, pakai `list of dict`, ada filter kota/Top-K, dan fitur Beta Master-Worker TCP/IP. Kenapa di program yang didemokan berbeda?"**
> **Jawaban (Jujur, Terstruktur, dan Profesional):** "Terima kasih atas pertanyaannya Pak/Bu. Rancangan di makalah merupakan versi prototipe awal kami pada skala 2.000 record. Saat kami evaluasi lebih lanjut, skala 2.000 data dengan `list of dict` terlalu kecil untuk memperlihatkan manfaat nyata komputasi paralel karena seluruh waktunya habis oleh overhead `pickle` dan pembuatan proses. Oleh karena itu, pada implementasi kerja (`proyek_sorting_kerja`), kami merancang ulang arsitekturnya menggunakan `NumPy memmap` dan `Numba nogil` agar mampu menangani hingga **10 juta record** secara stabil, menambahkan perbandingan langsung **Serial vs Multi-Thread vs Multi-Core**, melengkapi pengaman topologi CPU & RAM, serta menambahkan ekspor kompatibel Excel dengan audit SHA-256. Fitur filter dan TCP/IP Beta kami fokuskan ulang agar arsitektur utama tetap bersih, teruji, dan fokus pada pembuktian komputasi paralel skala besar."

**Q21: "Apa keterbatasan dari sistem yang kalian buat saat ini, dan bagaimana rencana pengembangannya jika dilanjutkan?"**
> **Jawaban:**
> 1. **Stabilitas Sorting (*Stability*)**: Quick Sort dan Selection Sort tidak bersifat *stable*, sehingga record dengan nilai kunci sama (misal `Age` yang sama) urutan relatifnya bisa berubah. *Pengembangan*: Bisa menambahkan `offset` sebagai *tie-breaker* sekunder saat kunci sama.
> 2. **K-Way Merge Masih Serial**: Tahap `_gabung` masih berjalan di 1 thread Python menggunakan `heapq`. Pada dataset sangat besar, tahap ini bisa menjadi *bottleneck* (sesuai Hukum Amdahl). *Pengembangan*: Menerapkan *Parallel Tree-Based Merge* atau memindahkan loop K-Way Merge ke Numba `@njit`.
> 3. **Ekspor Random Seek**: Ekspor CSV melakukan *random seek* ke file sumber. Jika dataset disimpan di HDD mekanis (bukan SSD), ini bisa lambat. *Pengembangan*: Menggunakan *buffered chunked external merge* atau format kolom modern seperti Apache Parquet.
> 4. **Multi-Kolom Sorting**: Saat ini pengurutan dilakukan berdasarkan 1 kolom numerik. *Pengembangan*: Mendukung *composite key* (pengurutan multi-kolom).
