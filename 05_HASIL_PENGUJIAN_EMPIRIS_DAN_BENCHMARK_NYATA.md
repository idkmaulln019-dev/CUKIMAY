# Hasil Pengujian Empiris, Verifikasi Ekspor 10 Juta Data, dan Analisis Benchmark Nyata

Dokumen ini menyajikan **seluruh hasil eksekusi dan pengukuran empiris yang benar-benar telah dijalankan** pada perangkat pengujian aktual. Semua angka di bawah ini bukan estimasi maupun simulasi, melainkan hasil observasi langsung terhadap kode pada [`proyek_sorting_kerja/`](file:///home/maulln/Documents/KELOMPOK%204/proyek_sorting_kerja).

---

## 1. Spesifikasi Lingkungan Pengujian Terverifikasi

| Parameter | Spesifikasi Aktual Terukur |
| :--- | :--- |
| **Prosesor (CPU)** | AMD Ryzen 5 PRO 4650U with Radeon Graphics (Zen 2, 1,4 GHz – 4,0 GHz) |
| **Topologi Core** | **6 Core Fisik** / **12 Logical Processor** (2 thread SMT per core, 1 socket) |
| **Hierarki Cache** | L1d: 192 KiB (6 × 32 KiB) · L1i: 192 KiB (6 × 32 KiB) · L2: 3 MiB (6 × 512 KiB) · L3: 8 MiB (2 × 4 MiB CCX) |
| **Memori (RAM)** | 14,84 GiB total (~11 GiB tersedia saat pengujian; Swap 8 GiB, terpakai 0 B) |
| **Penyimpanan** | NVMe SSD (`/dev/nvme0n1p6`, 220 GiB ruang kosong) |
| **Runtime & Pustaka** | Python `3.14.10`, `customtkinter 6.0.0`, `psutil 7.2.2`, `numpy 2.5.4`, `numba 0.68.1` |

---

## 2. Hasil Verifikasi Fungsional, GUI, dan Audit SHA-256 10 Juta Record

Sebelum mengukur performa, seluruh komponen kebenaran fungsional telah dieksekusi dan diverifikasi:

| Jenis Pengujian | Perintah / Target | Hasil Terverifikasi | Durasi |
| :--- | :--- | :--- | :---: |
| **Unit Test Integritas** | `.venv/bin/python uji_integritas.py` | **4/4 test LULUS (`OK`)** — mencakup 9 kombinasi algoritma × mode, arah menaik/menurun, keseimbangan `_rentang`, ekspor terpecah, dan audit SHA-256. | `4,168 dtk` |
| **Audit Ekspor 10 Juta Data** | `.venv/bin/python verifikasi_ekspor.py data/manifest_hasil.json` | **`VALID`**: seluruh 10 berkas (`hasil_terurut_001.csv` s.d. `010.csv`, total 10.000.000 record, ~689 MB) cocok 100% checksum SHA-256 dan jumlah barisnya. | `25,674 dtk` |
| **Smoke Test GUI** | Instansiasi `AplikasiUtama()` (`antarmuka_utama.py`) | **OK** — Jendela terinisialisasi bersih pada `DISPLAY=:0`/`wayland-1`, kartu hardware menampilkan `6 / 6` Core Fisik dan `12 / 12` Logical Processor, perpindahan mode Serial/Process/Thread memperbarui batas worker (`2–6` vs `2–12`) dengan tepat. | `< 2 dtk` |

---

## 3. Eksperimen 1: Benchmark 9 Kombinasi pada `pelanggan2.csv` (20.000 Record)

Konfigurasi: Atribut `Total_Spent`, arah `Menurun`, jumlah worker paralel disetarakan (**6 worker** untuk `Thread` dan `Process`), dijalankan setelah `panaskan_kernel()`.

| Algoritma | Mode | Worker | `waktu_baca` (dtk) | `waktu_sort` (dtk) | `waktu_gabung` (dtk) | `waktu_komputasi` (dtk) | `waktu_total` (dtk) | **Speedup** | **Efisiensi** |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Bubble Sort** | Serial | 1 | 0,146 | 1,497 | 0,001 | 1,498 | 1,645 | 1,000x | 100,0% |
| **Bubble Sort** | Thread | 6 | 0,144 | 0,066 | 0,034 | 0,100 | 0,245 | **15,041x** | **250,7%** |
| **Bubble Sort** | Process | 6 | 0,143 | 1,406 | 0,031 | 1,437 | 1,581 | 1,042x | 17,4% |
| **Selection Sort** | Serial | 1 | 0,144 | 0,312 | 0,001 | 0,312 | 0,457 | 1,000x | 100,0% |
| **Selection Sort** | Thread | 6 | 0,147 | 0,040 | 0,031 | 0,071 | 0,218 | **4,398x** | **73,3%** |
| **Selection Sort** | Process | 6 | 0,147 | 1,278 | 0,029 | 1,307 | 1,455 | 0,239x | 4,0% |
| **Quick Sort** | Serial | 1 | 0,140 | **0,003** | 0,0004 | **0,003** | **0,144** | 1,000x | 100,0% |
| **Quick Sort** | Thread | 6 | 0,139 | 0,012 | 0,032 | 0,044 | 0,184 | 0,076x | 1,3% |
| **Quick Sort** | Process | 6 | 0,145 | 1,337 | 0,049 | 1,386 | 1,531 | 0,002x | 0,04% |

### Analisis Mendalam Eksperimen 1 (Poin Emas untuk Presentasi):

1. **Fenomena *Super-Linear Speedup* pada Bubble Sort Thread (`15,041x`, Efisiensi `250,7%`)**:
   - Mengapa 6 worker bisa menghasilkan percepatan **15 kali lipat** (melampaui batas ideal $6\times$)?
   - Ini adalah **efek pengurangan kompleksitas algoritmik $O(n^2)$ akibat partisi**. Pada mode Serial, Bubble Sort mengerjakan $\propto N^2$ operasi ($20.000^2 = 4 \times 10^8$). Ketika dibagi menjadi $p = 6$ partisi berukuran $N/6 \approx 3.333$, beban kerja *tiap* partisi turun menjadi $(N/6)^2 = \frac{1}{36} N^2$. Total kerja seluruh 6 partisi hanyalah $\frac{1}{6} N^2$, dan karena dijalankan serentak di 6 core, waktu *sort* turun drastis dari `1,497 dtk` menjadi `0,066 dtk` (**22,74x lebih cepat!**), lalu sisa pekerjaannya digantikan oleh K-Way Merge $O(N \log 6)$ yang hanya butuh `0,034 dtk`.
2. **Overhead `spawn` pada `ProcessPoolExecutor` (~1,05–1,35 detik)**:
   - Terlihat konsisten di ketiga algoritma bahwa mode `Process` (6 worker) selalu memiliki `waktu_sort` minimal **~1,28 – 1,41 detik**, bahkan pada Quick Sort yang komputasi aslinya hanya `0,003 detik`!
   - Penyebabnya: `mp.get_context("spawn")` harus menyalakan 6 interpreter Python baru dan mengimpor `numpy` serta `numba` pada setiap proses anak. Pada dataset 20.000 record, biaya *startup* proses ini sepenuhnya menenggelamkan manfaat paralelisme.
3. **Kemenangan Mutlak Algoritma $O(n \log n)$**:
   - Quick Sort **Serial** hanya membutuhkan **0,003 detik** (3 milidetik!) untuk mengurutkan 20.000 data — **33 kali lebih cepat** dibanding Bubble Sort Paralel 6 Thread (`0,100 dtk`). Ini membuktikan kaidah utama ilmu komputer: *memilih algoritma $O(n \log n)$ jauh lebih berdampak daripada memparalelkan algoritma $O(n^2)$.*

---

## 4. Eksperimen 2: Quick Sort pada `pelanggan3.csv` (1.000.000 Record, 68 MB)

Konfigurasi: Atribut `Total_Spent`, arah `Menurun`, Algoritma `Quick Sort`.

| Mode | Worker | `waktu_baca` (dtk) | `waktu_sort` (dtk) | **Speedup Murni Sort** | `waktu_validasi` (dtk) | `waktu_gabung` (dtk) | `waktu_komputasi` (dtk) | `waktu_total` (dtk) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Serial** | 1 | 4,876 | 0,115 | 1,00x | 0,001 | 0,007 | **0,121** | **4,999** |
| **Thread** | 6 | 4,244 | 0,043 | **2,68x** | 0,003 | 0,909 | 0,951 | 5,199 |
| **Thread** | 12 | 4,273 | **0,022** | **5,10x** | 0,002 | 0,964 | 0,986 | 5,262 |
| **Process** | 6 | 4,288 | 1,091 | 0,10x | 0,002 | 0,918 | 2,009 | 6,299 |

**Temuan Kunci pada 1 Juta Record:**
- Fase pengurutan murni (`waktu_sort`) pada `Thread 12w` melesat hingga **0,022 detik** (22 milidetik — **5,10x lebih cepat** dari Serial `0,115 dtk`), membuktikan bahwa Numba `nogil=True` menskalakan eksekusi paralel secara nyata.
- Namun, `waktu_gabung` (K-Way Merge di Python `heapq`) memakan **~0,91–0,96 detik** — sekitar **43x lebih lambat** daripada fase sorting Numba `Thread 12w` itu sendiri!

---

## 5. Eksperimen 3: Quick Sort pada `data/pelanggan_10_juta.csv` (10.000.000 Record, 689 MB)

Konfigurasi: Atribut `Total_Spent`, arah `Menurun`, Algoritma `Quick Sort`.

| Mode | Worker | `waktu_baca` (dtk) | `waktu_sort` (dtk) | **Speedup Murni Sort** | **Efisiensi Murni Sort** | `waktu_validasi` (dtk) | `waktu_gabung` (dtk) | `waktu_komputasi` (dtk) | `waktu_total` (dtk) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Serial** | 1 | 43,267 | 1,335 | 1,00x | 100,0% | 0,011 | 0,065 | **1,399** | **44,678** |
| **Thread** | 6 | 42,838 | 0,305 | **4,37x** | **72,8%** | 0,015 | 9,119 | 9,424 | 52,277 |
| **Thread** | 12 | 42,967 | **0,236** | **5,67x** | 47,2% | 0,016 | 9,461 | 9,697 | 52,681 |
| **Process** | 6 | 42,902 | 1,383 | 0,97x | 16,1% | 0,024 | 9,183 | 10,566 | 53,493 |

---

## 6. Bedah Akar Masalah dari Data Empiris 10 Juta Record (Hukum Amdahl Nyata)

Data 10 juta record di atas adalah bukti empiris paling kuat untuk menjawab setiap pertanyaan kritis dosen penguji mengenai **perilaku nyata sistem paralel**:

### 1. Pembuktian Skalabilitas Core Fisik vs SMT (6 Worker vs 12 Worker)
- Pada fase **sorting murni (`waktu_sort`)**:
  - `Serial (1 core)` = **1,335 detik**
  - `Thread (6 core fisik)` = **0,305 detik** -> **Speedup 4,37x (Efisiensi 72,8%)**.
  - `Thread (12 logical SMT)` = **0,236 detik** -> **Speedup 5,67x (Efisiensi 47,2%)**.
- Penambahan dari 6 thread ke 12 thread (memanfaatkan SMT/Hyper-Threading pada 6 core fisik yang sama) masih memberi percepatan tambahan **+29,7%** (`0,305 dtk` -> `0,236 dtk`), bukan 2x lipat, karena dua thread SMT pada satu core berbagi unit eksekusi, L1d/L2 cache, dan *memory bandwidth*.

### 2. Pembuktian Biaya `spawn` pada `ProcessPoolExecutor`
- Pada `Process (6 worker)`, `waktu_sort` adalah **1,383 detik**, sedangkan `Thread (6 worker)` mengerjakan beban komputasi yang **sama persis** dalam **0,305 detik**.
- Selisih `1,383 - 0,305 = 1,078 detik` adalah **biaya tetap *startup* (`spawn`) 6 proses Python + impor NumPy/Numba**. Jika beban komputasi > 10 detik (misalnya 100 juta data atau algoritma berat), biaya tetap ~1,08 detik ini menjadi tidak signifikan (< 10%).

### 3. Pembuktian Hukum Amdahl pada `waktu_gabung` & `waktu_baca`
Lihat proporsi waktu pada `Thread 6 worker` (total `52,277 detik`):
- **`waktu_baca` (CSV parsing serial di Python)**: `42,838 detik` (**81,9%** dari waktu total).
- **`waktu_gabung` (K-Way Merge serial di Python `heapq`)**: `9,119 detik` (**17,4%** dari waktu total, dan **96,8%** dari `waktu_komputasi`!).
- **`waktu_sort` (Quick Sort paralel di Numba native)**: `0,305 detik` (**0,6%** dari waktu total!).
- **`waktu_validasi` (Cek urutan di Numba native)**: `0,015 detik` (**0,03%** dari waktu total).

**Kesimpulan Ilmiah untuk Disampaikan ke Dosen Penguji:**
> "Pengujian empiris pada 10 juta record membuktikan secara kuantitatif bahwa kernel Numba `nogil=True` kami berhasil mempercepat fase pengurutan dari `1,335 detik` menjadi `0,236 detik` (**5,67x speedup**). Namun berdasarkan **Hukum Amdahl**, karena tahap pembacaan CSV (`42,9 detik`) dan penggabungan K-Way Merge (`9,1 detik`) masih berjalan pada interpreter Python serial, keduanya menjadi *bottleneck* dominan yang membatasi percepatan *end-to-end*. Temuan inilah yang menjadi dasar kuat bagi peta jalan pengembangan lanjutan kami pada dokumen `06_ANALISIS_AKAR_SISTEM_DAN_PENGEMBANGAN_LANJUTAN_10_JUTA.md` (memindahkan K-Way Merge ke Numba/Parallel Merge Path dan memparalelkan parsing CSV)."
