# Arsitektur dan Desain Sistem

Dokumen ini membedah secara menyeluruh arsitektur perangkat lunak, aliran data, mekanisme paralelisme, manajemen memori, serta mekanisme keamanan sumber daya yang diterapkan pada [`proyek_sorting_kerja/`](file:///home/maulln/Documents/KELOMPOK%204/proyek_sorting_kerja).

---

## 1. Gambaran Besar Arsitektur (Layered Modular Architecture)

Sistem ini dibangun dengan pendekatan **Arsitektur Modular Berlapis** (*Layered Modular Architecture*) yang memisahkan secara tegas antara antarmuka pengguna, orkestrasi alur kerja, kernel komputasi numerik, pemantauan perangkat keras, serta utilitas pengujian/verifikasi.

```mermaid
flowchart TB
    subgraph UI["Lapisan Presentasi (GUI)"]
        GUI["antarmuka_utama.py\n(AplikasiUtama / CustomTkinter)\nEvent Loop + Polling Queue 100ms + RAM Guard 3s"]
    end

    subgraph ORCH["Lapisan Orkestrasi & Eksperimen"]
        BENCH["benchmark.py\n(jalankan_benchmark)\n9 Kombinasi + Speedup & Efisiensi"]
        ENGINE["mesin_pengurut.py\n(urutkan_berkas & ekspor_hasil)\nBaca Offset -> Dispatch Worker -> Validasi -> K-Way Merge -> Ekspor"]
    end

    subgraph CORE["Lapisan Kernel Komputasi & Hardware Guard"]
        ALGO["algoritma_urut.py\n(Numba @njit nogil=True)\n_bubble, _selection, _quick, _terurut"]
        RES["pantau_sumber_daya.py\n(psutil + Linux sysfs)\nDeteksi Core Fisik/Logis, RAM, CPU"]
    end

    subgraph DATA["Lapisan Penyimpanan & Memmap"]
        CSV_IN[("Dataset CSV Sumber\n(20K / 1M / 10M record)")]
        TMP[("Berkas Kerja Memmap\nkunci.bin | offset.bin | batal.bin")]
        IDX_OUT[("indeks_terurut_*.bin\n(Array int64 Offset Terurut)")]
        CSV_OUT[("hasil_terurut_001..N.csv\n+ manifest_hasil.json (SHA-256)")]
    end

    subgraph UTIL["Utilitas Independen (CLI)"]
        GEN["generator_data.py"]
        VER["verifikasi_ekspor.py"]
        TEST["uji_integritas.py"]
    end

    GUI --> BENCH
    GUI --> ENGINE
    GUI --> RES
    BENCH --> ENGINE
    BENCH --> ALGO
    ENGINE --> ALGO
    ENGINE --> RES
    ENGINE --> CSV_IN
    ENGINE --> TMP
    ALGO --> TMP
    ENGINE --> IDX_OUT
    ENGINE --> CSV_OUT
    GEN -.-> CSV_IN
    VER -.-> CSV_OUT
    TEST -.-> ENGINE
    TEST -.-> VER
```

### Mengapa Pemisahan Lapisan Ini Penting?
1. **GUI Tidak Pernah Membeku (*Non-Blocking*)**: Semua komputasi berat dijalankan pada *background thread* sehingga *main thread* Tkinter tetap responsif untuk merender *progress bar*, menerima klik tombol **Batalkan proses**, dan memantau RAM.
2. **Engine Dapat Diuji Secara Terisolasi**: `mesin_pengurut.py` tidak memiliki ketergantungan apa pun terhadap Tkinter/CustomTkinter. Oleh karena itu, `uji_integritas.py` dan `benchmark.py` dapat memanggil engine secara langsung tanpa membuka jendela GUI.
3. **Kernel Komputasi Terisolasi untuk JIT**: `algoritma_urut.py` hanya berisi operasi array NumPy murni yang kompatibel dengan mode *nopython* Numba (`@njit`), sehingga dapat dikompilasi ke kode mesin native tanpa beban objek Python.

---

## 2. Alur Pipeline Pengurutan Data (End-to-End)

Ketika pengguna menekan **Mulai pengurutan** (atau menjalankan `urutkan_berkas`), data mengalir melalui **5 tahap terstruktur**:

```mermaid
flowchart LR
    A["Tahap 1: Indeksasi CSV\n(_baca_indeks_csv)"] --> B["Tahap 2: Pembagian & Sortir\n(_rentang + Worker)"]
    B --> C["Tahap 3: Validasi Bagian\n(_terurut Numba)"]
    C --> D["Tahap 4: K-Way Merge\n(_gabung heapq)"]
    D --> E["Tahap 5: Ekspor & Audit\n(ekspor_hasil + SHA-256)"]
```

### Tahap 1: Indeksasi Berbasis Byte Offset (`_baca_indeks_csv`)
Alih-alih memuat seluruh teks CSV (9 kolom per baris) ke dalam RAM sebagai `list of dict`, sistem membaca file CSV secara *streaming* baris demi baris dalam mode biner (`"rb"`):
- Sebelum membaca setiap baris, posisi pointer berkas dicatat menggunakan `sumber.tell()`. Angka ini adalah **byte offset** (alamat byte tepat di mana baris tersebut dimulai di dalam file CSV).
- Nilai kolom numerik target (misalnya `Total_Spent`) di-parse menjadi `float`, divalidasi dengan `math.isfinite(nilai)` (menolak `NaN`, `+inf`, `-inf`), lalu ditulis sebagai biner 8-byte (`np.float64`) ke `kunci.bin`.
- Posisi byte offset ditulis sebagai biner 8-byte (`np.int64`) ke `offset.bin`.

### Tahap 2: Pembagian Beban Kerja (`_rentang`) dan Eksekusi Sorting
- Jumlah total record $N$ dibagi secara seimbang kepada $W$ pekerja menggunakan `divmod(N, W)`. Jika $N$ tidak habis dibagi $W$, maka $sisa$ pekerja pertama masing-masing mendapat tambahan 1 record. Selisih beban antar pekerja dijamin **maksimal 1 record**.
- Setiap pekerja memetakan file `kunci.bin` dan `offset.bin` melalui `np.memmap(..., mode="r+")` dan hanya menyentuh irisan indeks `[awal, akhir)` miliknya sendiri.
- Karena rentang indeks antar pekerja **saling lepas (*disjoint*)**, tidak terjadi *race condition* atau kebutuhan *lock/mutex* selama proses sorting berlangsung.
- Setiap kali dua elemen kunci ditukar (`kunci[i]` dan `kunci[j]`), elemen `offset[i]` dan `offset[j]` pada indeks yang sama **ikut ditukar bersamaan** (*co-sorting*).

### Tahap 3: Validasi Urutan Per Bagian (`_terurut`)
Setelah seluruh pekerja selesai, sistem menjalankan fungsi `_terurut` (terkompilasi Numba) untuk memverifikasi secara matematis bahwa setiap partisi `[awal, akhir)` benar-benar monotonik (menaik atau menurun). Jika ada satu saja pelanggaran urutan, sistem langsung melempar `RuntimeError` dan membatalkan proses sebelum penggabungan.

### Tahap 4: Penggabungan Multi-Arah / K-Way Merge (`_gabung`)
- Jika hanya ada 1 bagian (mode `Serial`), `offset.bin` langsung disalin ke `hasil_offset.bin`.
- Jika ada $k \ge 2$ bagian (mode `Thread` atau `Process`), setiap bagian sudah terurut secara internal, tetapi belum terurut secara global.
- Sistem menggunakan struktur data **Min-Heap** (`heapq`) berukuran $k$:
  - Awalnya, elemen pertama dari masing-masing $k$ bagian dimasukkan ke dalam heap dalam bentuk tuple `(nilai_kunci, nomor_bagian)`. Untuk pengurutan **menurun**, nilai kunci dinegasikan (`-nilai`) agar *min-heap* berperilaku seperti *max-heap*.
  - Pada setiap iterasi, elemen terkecil di puncak heap di-`heappop`, lalu byte offset-nya ditulis berurutan ke `hasil_offset.bin`.
  - Elemen berikutnya dari bagian yang sama kemudian di-`heappush` ke dalam heap.
- Kompleksitas tahap ini adalah $O(N \log k)$ dengan pemakaian RAM sangat kecil karena heap hanya menyimpan $k$ elemen pada satu waktu.
- Terakhir, `hasil_offset.bin` dipindahkan secara atomik (`os.replace`) menjadi `indeks_terurut_<timestamp_ns>.bin`, dan folder temporer `sorting_*` otomatis dihapus oleh `tempfile.TemporaryDirectory`.

### Tahap 5: Ekspor CSV Terpecah & Audit Kriptografis (`ekspor_hasil`)
- Ketika pengguna menekan **Ekspor hasil CSV**, program membaca `indeks_terurut_*.bin` secara berurutan.
- Untuk setiap offset, program melompat langsung ke posisi baris di CSV sumber dengan `masukan.seek(offset)` lalu membaca satu baris penuh dan menuliskannya ke file keluaran `hasil_terurut_001.csv`, `hasil_terurut_002.csv`, dan seterusnya.
- Setiap file dibatasi maksimal **1.000.000 record** (validasi keras 1 hingga 1.048.575 record agar pasti dapat dibuka di Microsoft Excel yang batas barisnya 1.048.576 termasuk header).
- Sambil menulis setiap baris, sistem menghitung hash **SHA-256** secara *streaming* dan mencatat nama file, jumlah record, ukuran byte, serta hash SHA-256 ke dalam `manifest_hasil.json`.

---

## 3. Analisis Efisiensi Memori: Mengapa `np.memmap` + Offset Indexing?

Salah satu pertanyaan paling sering dari penguji pada sistem skala besar adalah: *"Bagaimana mungkin laptop biasa bisa mengurutkan 10 juta data (689 MB CSV) tanpa crash kehabisan RAM?"*

Mari kita bandingkan kalkulasi kebutuhan memorinya untuk $N = 10.000.000$ record:

| Pendekatan | Estimasi Kebutuhan RAM | Dampak pada Sistem |
| :--- | :--- | :--- |
| **`list of dict` Python murni** (seperti di makalah versi awal) | ~4 GB hingga > 8 GB (overhead objek `dict`, `str`, `float`, pointer list di CPython). Jika disalin ke 6 worker proses lewat `pickle`, kebutuhan RAM bisa meledak > 20 GB. | Memicu *swapping* parah atau *Out-Of-Memory (OOM) Kill*. |
| **Offset Indexing + `np.memmap`** (kode aktual `proyek_sorting_kerja`) | `kunci.bin`: $10^7 \times 8\text{ byte} = 80\text{ MB}$<br>`offset.bin`: $10^7 \times 8\text{ byte} = 80\text{ MB}$<br>`hasil_offset.bin`: $80\text{ MB}$<br>**Total file kerja hanya ~240 MB** dan dikelola oleh *page cache* OS! | **Zero-copy antar proses**: worker hanya menerima path string file, bukan menyalin data via `pickle`. Penggunaan RAM tetap rendah dan stabil. |

---

## 4. Strategi Menembus GIL Python: Serial vs Multi-Thread vs Multi-Core

Di Python standar (CPython), terdapat **Global Interpreter Lock (GIL)**, yaitu kunci mutex yang memastikan hanya satu *thread* yang dapat mengeksekusi *bytecode* Python pada satu waktu. Akibatnya, *multithreading* di Python murni tidak pernah mempercepat komputasi CPU-bound.

Namun, pada proyek ini **mode Multi-Thread benar-benar berjalan paralel di banyak core CPU**. Mengapa?

1. **Kompilasi Native + Pelepasan GIL**: Semua fungsi sorting di `algoritma_urut.py` diberi dekorator:
   ```python
   @njit(nogil=True, cache=True)
   ```
   - `@njit` (No-Python JIT) mengompilasi kode Python menjadi kode mesin C/LLVM native.
   - `nogil=True` memerintahkan Numba untuk **melepaskan GIL** sebelum memasuki loop komputasi native dan mengambilnya kembali setelah selesai.
   - `cache=True` menyimpan hasil kompilasi ke disk (`__pycache__`) agar eksekusi berikutnya tidak perlu mengompilasi ulang.
2. **Perbandingan Tiga Mode Eksekusi**:
   - **Serial**: 1 alur eksekusi langsung di thread latar belakang. Tidak ada overhead pembuatan pool, tidak perlu K-Way Merge (cukup salin offset). Menjadi *baseline* ($T_1$) untuk perhitungan *speedup*.
   - **Paralel Multi-Thread (`ThreadPoolExecutor`)**: Menggunakan banyak thread dalam **satu proses yang sama**. Karena GIL dilepas oleh Numba, setiap thread dapat berjalan simultan pada *logical processor* berbeda dengan overhead pembuatan thread yang sangat kecil dan memori yang langsung berbagi (*shared address space*).
   - **Paralel Multi-Core (`ProcessPoolExecutor` dengan `mp.get_context("spawn")`)**: Membuat proses OS terpisah dengan ruang alamat memori independen. Dipilih metode `spawn` (bukan `fork`) karena lebih aman dikombinasikan dengan aplikasi GUI (`Tkinter`/`CustomTkinter`) yang bersifat *multithreaded* (mencegah *deadlock* akibat `fork()` pada proses multithread). Konsekuensinya, ada *startup overhead* untuk memunculkan interpreter Python baru di tiap proses worker.

---

## 5. Arsitektur Konkurensi GUI & Pembatalan Kooperatif

Aplikasi GUI berbasis Tkinter memiliki aturan emas: **seluruh pembaruan widget UI hanya boleh dilakukan oleh *main thread***. Melakukan update widget dari *background thread* dapat menyebabkan *crash* atau *segmentation fault*.

Sistem ini menerapkan pola **Producer-Consumer berbasis Queue** dan **Cooperative Cancellation**:

```mermaid
sequenceDiagram
    participant Main as Main Thread (Tkinter GUI)
    participant Q as queue.Queue
    participant BG as Background Thread
    participant Watch as Thread Pemantau Batal
    participant Flag as batal.bin (memmap int8)
    participant W as Worker (Thread / Process + Numba)

    Main->>BG: Start thread _jalankan()
    BG->>Watch: Start thread pantau_batal() (poll 50ms)
    BG->>W: Submit tugas _sortir_bagian()
    W-->>BG: Selesai sebagian
    BG->>Q: put(("progres", (nilai, pesan)))
    Main->>Q: _periksa_antrean() tiap 100ms
    Main->>Main: Update progress bar & label status

    Note over Main,W: Jika pengguna klik "Batalkan proses"
    Main->>Main: self.batal.set() (threading.Event)
    Watch->>Flag: Tulis flag_batal[0] = 1 & flush()
    W->>Flag: Cek batal[0] tiap 8192 iterasi / batas loop
    W-->>BG: Return lebih awal
    BG->>Q: put(("gagal", "Proses pengurutan dibatalkan."))
    Main->>Main: Tampilkan status & aktifkan tombol kembali
```

### Tiga Mekanisme Keandalan Penting di GUI:
1. **Penjaga Race Condition Metadata (`self.generasi_dataset`)**:
   Saat pengguna memilih file CSV, perhitungan jumlah baris dilakukan di *background thread* (`_hitung_metadata`). Jika pengguna memilih file A (besar, lambat dihitung), lalu sebelum selesai langsung mengganti ke file B (kecil, cepat), hasil file A yang datang belakangan akan **diabaikan** karena nomor `generasi` tidak cocok dengan `self.generasi_dataset` terbaru.
2. **Pembatalan Kooperatif Lintas Proses (`batal.bin`)**:
   `threading.Event` tidak dapat dibaca secara langsung oleh proses anak (`ProcessPoolExecutor`) maupun kode mesin Numba. Solusinya, mesin membuat file biner 1-byte `batal.bin` yang dipetakan via `np.memmap(dtype=np.int8)`. Thread pemantau (`pantau_batal`) mengecek `threading.Event` setiap 50 ms; begitu dibatalkan, ia menulis `1` ke `batal.bin`. Kernel Numba memeriksa `batal[0]` secara berkala (setiap iterasi luar atau setiap 8.192 iterasi dalam) dan langsung berhenti dengan rapi tanpa merusak file atau meninggalkan *zombie process*.
3. **Pemantauan RAM Berkelanjutan (`_pantau_ram`)**:
   - **Sebelum mulai**: Jika RAM tersedia `< 2 GB`, sistem menolak menjalankan pengurutan/benchmark.
   - **Saat berjalan**: Setiap 3.000 ms (3 detik), GUI mengecek `psutil.virtual_memory().available`. Jika turun di bawah `< 1 GB`, muncul dialog konfirmasi menawarkan pembatalan proses segera agar OS tidak mengalami *hang*.

---

## 6. Deteksi Topologi Hardware & Kebijakan Batas Worker

Modul [`pantau_sumber_daya.py`](file:///home/maulln/Documents/KELOMPOK%204/proyek_sorting_kerja/pantau_sumber_daya.py) tidak sekadar memakai `os.cpu_count()`. Ia membaca kapasitas riil yang diizinkan untuk proses aplikasi:

- **Logical Processor tersedia**: Mengecek `os.process_cpu_count()` atau `psutil.Process().cpu_affinity()` (penting jika aplikasi berjalan di container, VM, atau dibatasi `taskset`/cgroup).
- **Core Fisik tersedia**: Di Linux, modul membaca langsung pasangan `(physical_package_id, core_id)` dari `/sys/devices/system/cpu/cpu<N>/topology/` untuk seluruh CPU yang masuk dalam `cpu_affinity`, lalu menghitung jumlah pasangan uniknya. Jika gagal (misalnya di Windows/macOS), otomatis *fallback* ke `psutil.cpu_count(logical=False)`.
- **Kebijakan Batas Worker**:
  - Mode **Process (Multi-Core)**: dibatasi maksimal sejumlah **core fisik** yang tersedia untuk aplikasi (pada perangkat uji saat ini: **6 core fisik**).
  - Mode **Thread (Multi-Thread)**: dibatasi maksimal sejumlah **logical processor** yang tersedia untuk aplikasi (pada perangkat uji saat ini: **12 logical processor**).
  - Mode **Benchmark 9 Kombinasi**: Agar perbandingan antara Multi-Thread dan Multi-Core **adil (*apple-to-apple*)**, keduanya otomatis disetel memakai jumlah worker yang sama, yaitu `min(core_fisik_tersedia, logical_tersedia)` (pada perangkat uji saat ini: **6 worker**).
