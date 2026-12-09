# Daftar Fitur, Instalasi, dan Panduan Pengoperasian Program

Dokumen ini menjelaskan seluruh fitur yang tersedia pada aplikasi, spesifikasi lingkungan eksekusi, panduan instalasi, perintah pengoperasian (GUI dan CLI), inventaris dataset, serta panduan pemecahan masalah (*troubleshooting*).

---

## 1. Katalog Fitur Lengkap Sistem

### A. Fitur Antarmuka Pengguna (`antarmuka_utama.py`)
1. **Pemilihan & Inspeksi Dataset Asinkron**: Membaca header CSV, memvalidasi 9 kolom wajib, menghitung jumlah record dan ukuran berkas (MB) di latar belakang tanpa membekukan UI.
2. **Konfigurasi Pengurutan Fleksibel**:
   - 5 atribut numerik pilihan: `Age`, `Annual_Income`, `Purchase_Frequency`, `Average_Spending_Per_Transaction`, `Total_Spent`.
   - 3 algoritma sorting: `Bubble Sort`, `Selection Sort`, `Quick Sort`.
   - 2 arah pengurutan: `Menurun` (Descending) dan `Menaik` (Ascending).
   - 3 mode eksekusi: `Serial`, `Paralel — Multi-Core (Process)`, dan `Paralel — Multi-Thread (Thread)`.
3. **Kartu Kapasitas Perangkat Dinamis**: Menampilkan jumlah Core Fisik dan Logical Processor yang tersedia untuk aplikasi dibanding total sistem, sekaligus otomatis membatasi pilihan dropdown jumlah worker.
4. **Pengaman Sumber Daya & Konfirmasi Cerdas**:
   - Menolak eksekusi jika RAM tersedia `< 2 GB`.
   - Memberikan dialog peringatan jika beban CPU awal `>= 80%` atau jika pengguna memakai seluruh kapasitas worker.
   - Memberikan dialog konfirmasi khusus saat memilih algoritma $O(n^2)$ (`Bubble Sort` / `Selection Sort`).
   - Pemantauan RAM berkala setiap 3 detik selama proses berjalan (peringatan pembatalan jika RAM `< 1 GB`).
5. **Pembatalan Kooperatif (*Cancelable Execution*)**: Tombol **Batalkan proses** aktif selama sorting, benchmark, maupun ekspor, dan dapat menghentikan worker Thread maupun Process dengan bersih.
6. **Benchmark Otomatis 9 Kombinasi**: Menjalankan `3 algoritma x 3 mode` secara otomatis dengan jumlah worker setara, menghitung `waktu_komputasi`, `speedup`, dan `efisiensi_persen`, lalu menyimpan laporan JSON.
7. **Ekspor CSV Kompatibel Excel + Manifest SHA-256**: Mengekspor hasil pengurutan menjadi beberapa file CSV maksimal 1.000.000 record/file lengkap dengan `manifest_hasil.json`.

### B. Fitur Utilitas CLI (Command-Line Interface)
1. **Generator Dataset Sintetis** (`generator_data.py`): Membuat dataset CSV pelanggan dalam jumlah berapa pun secara deterministik (`--seed`).
2. **Auditor Integritas Ekspor** (`verifikasi_ekspor.py`): Memverifikasi keutuhan berkas CSV hasil ekspor terhadap checksum SHA-256 dan jumlah record pada `manifest_hasil.json`.
3. **Pengujian Integritas Otomatis** (`uji_integritas.py`): Menjalankan suite `unittest` untuk memastikan seluruh algoritma, mode, pembagian rentang, dan ekspor bekerja benar.

---

## 2. Spesifikasi Lingkungan dan Dependensi

Berkas [`requirements.txt`](file:///home/maulln/Documents/KELOMPOK%204/proyek_sorting_kerja/requirements.txt) mendefinisikan 4 pustaka utama. Lingkungan virtual `.venv` yang sudah terpasang dan terverifikasi pada proyek ini memiliki versi berikut:

| Komponen | Syarat di `requirements.txt` | Versi Terverifikasi di `.venv` | Peran dalam Sistem |
| :--- | :--- | :--- | :--- |
| **Python** | Python 3.11+ | `3.14.10` | Runtime utama (termasuk `hashlib.file_digest` & `os.process_cpu_count`). |
| **customtkinter** | `>=5.2.2` | `6.0.0` | Framework GUI desktop modern berbasis Tkinter dengan tema gelap. |
| **psutil** | `>=5.9.0` | `7.2.2` | Membaca jumlah core CPU, CPU affinity, utilisasi CPU, dan RAM tersedia. |
| **numpy** | `>=2.3.0` | `2.5.4` | Menyediakan `np.memmap`, `float64`, `int64`, dan `int8` untuk indeks biner. |
| **numba** | `>=0.65.1` | `0.68.1` | Kompilasi JIT (`@njit(nogil=True, cache=True)`) untuk kecepatan native & lepas GIL. |

---

## 3. Cara Instalasi dan Menjalankan Program

### 3.1 Menjalankan Langsung dengan `.venv` yang Sudah Tersedia (Disarankan untuk Demo)

Buka terminal dan arahkan ke direktori kode sumber:

```bash
cd "/home/maulln/Documents/KELOMPOK 4/proyek_sorting_kerja"
```

1. **Menjalankan Aplikasi GUI Utama**:
   ```bash
   .venv/bin/python antarmuka_utama.py
   ```
2. **Menjalankan Uji Integritas Otomatis (`unittest`)**:
   ```bash
   .venv/bin/python uji_integritas.py
   ```
   *Hasil terverifikasi pada mesin ini: 4 pengujian (mencakup 9 sub-uji algoritma x mode + ekspor + verifikasi SHA-256) lulus `OK` dalam ~4,17 detik.*

3. **Menjalankan Verifikasi Hasil Ekspor 10 Juta Data yang Sudah Ada**:
   ```bash
   .venv/bin/python verifikasi_ekspor.py data/manifest_hasil.json
   ```
   *(Catatan: Karena memverifikasi SHA-256 dan menghitung 10 juta baris pada 10 berkas berukuran total ~689 MB, perintah ini membutuhkan beberapa detik hingga ~1 menit tergantung kecepatan SSD).*

4. **Membuat Dataset Baru dengan `generator_data.py` (Opsional)**:
   ```bash
   # Contoh membuat dataset kecil 50.000 record untuk demo cepat
   .venv/bin/python generator_data.py --output data/pelanggan_50k.csv --jumlah 50000 --seed 2026
   ```

5. **Menjalankan Benchmark Langsung via CLI Python (Opsional)**:
   ```bash
   .venv/bin/python -c "from benchmark import jalankan_benchmark; import pprint; pprint.pprint(jalankan_benchmark('pelanggan2.csv', 'Total_Spent', True, 6, 6, 'hasil_sorting'))"
   ```

### 3.2 Instalasi Ulang dari Nol (Jika Pindah Laptop / Windows)

**Di Linux:**
```bash
cd "/home/maulln/Documents/KELOMPOK 4/proyek_sorting_kerja"
python3 -m venv .venv
source .venv/bin/activate
pip install --upgrade pip
pip install -r requirements.txt
python antarmuka_utama.py
```

**Di Windows (PowerShell / CMD):**
```powershell
cd "path\ke\KELOMPOK 4\proyek_sorting_kerja"
python -m venv .venv
.venv\Scripts\activate
pip install --upgrade pip
pip install -r requirements.txt
python antarmuka_utama.py
```

---

## 4. Inventaris Dataset yang Sudah Siap Dipakai

Tidak perlu membuat data dari nol saat presentasi; tersedia 3 skala dataset yang sudah siap di dalam folder proyek:

| Berkas | Jumlah Record | Ukuran | Rekomendasi Penggunaan Saat Demo |
| :--- | :---: | :---: | :--- |
| [`pelanggan2.csv`](file:///home/maulln/Documents/KELOMPOK%204/proyek_sorting_kerja/pelanggan2.csv) | 20.000 | 1,4 MB | **Ideal untuk Demo Benchmark 9 Kombinasi** (Bubble, Selection, Quick x Serial, Thread, Process) karena selesai dengan cepat di depan dosen. |
| [`pelanggan3.csv`](file:///home/maulln/Documents/KELOMPOK%204/proyek_sorting_kerja/pelanggan3.csv) | 1.000.000 | 68 MB | **Ideal untuk Demo Quick Sort Serial vs Multi-Thread vs Multi-Core** yang memperlihatkan *speedup* paralel secara nyata dalam beberapa detik. |
| [`data/pelanggan_10_juta.csv`](file:///home/maulln/Documents/KELOMPOK%204/proyek_sorting_kerja/data/pelanggan_10_juta.csv) | 10.000.000 | 689 MB | **Ideal untuk Demo Skalabilitas Big Data** (Quick Sort saja; jangan menjalankan Bubble/Selection sampai selesai pada 10 juta data, cukup tunjukkan peringatan $O(n^2)$ dan fitur tombol **Batalkan proses**). |

Selain itu, hasil ekspor untuk 10 juta data sudah tersedia pada `data/hasil_terurut_001.csv` hingga `data/hasil_terurut_010.csv` beserta [`data/manifest_hasil.json`](file:///home/maulln/Documents/KELOMPOK%204/proyek_sorting_kerja/data/manifest_hasil.json) (hasil pengurutan `Total_Spent` menurun dengan Quick Sort mode Thread).

---

## 5. Pemecahan Masalah (*Troubleshooting*)

| Gejala / Pesan Error | Penyebab | Solusi |
| :--- | :--- | :--- |
| **Eksekusi pertama terasa sedikit lebih lambat 2–4 detik** | Numba sedang mengompilasi fungsi `@njit` ke kode mesin native dan menyimpannya ke cache (`__pycache__`). | Normal pada eksekusi pertama. Jalankan `uji_integritas.py` sekali sebelum presentasi agar cache Numba sudah hangat (*warmed up*). |
| **`Kolom wajib tidak ditemukan: ...`** | File CSV yang dipilih tidak memiliki salah satu dari 9 kolom wajib (`KOLOM_WAJIB`). | Pastikan memilih file yang dibuat oleh `generator_data.py` atau dataset pelanggan standar (`pelanggan2.csv`, `pelanggan3.csv`, `pelanggan_10_juta.csv`). |
| **`RAM yang tersedia tidak cukup aman...`** | RAM bebas sistem kurang dari 2 GB. | Tutup tab browser atau aplikasi berat lainnya sebelum menjalankan sorting/benchmark. |
| **`Ruang disk tidak cukup...`** | Ruang kosong disk di bawah `max(256 MB, ukuran_csv // 2)` untuk sorting atau `max(256 MB, ukuran_csv)` untuk ekspor. | Kosongkan ruang disk atau pilih folder tujuan ekspor pada partisi dengan ruang kosong minimal 1 GB (untuk dataset 10 juta). |
| **GUI tidak muncul di Linux (`TclError: no display name`)** | Menjalankan aplikasi di sesi terminal tanpa server tampilan (X11/Wayland). | Pastikan menjalankan dari terminal desktop lokal dengan variabel `DISPLAY` / `WAYLAND_DISPLAY` aktif. |
| **Bubble Sort / Selection Sort terasa "macet" di dataset 1 juta / 10 juta** | Kompleksitas $O(n^2)$ membutuhkan ratusan miliar hingga puluhan triliun operasi. Aplikasi sebenarnya tidak macet. | Tekan tombol **Batalkan proses**; sistem akan mengirim sinyal via `batal.bin` dan berhenti dengan rapi dalam sepersekian detik. |
