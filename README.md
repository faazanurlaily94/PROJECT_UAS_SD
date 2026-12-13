# SISTEM AKADEMIK DAN REGISTRASI

## 1. Deskripsi Program

Sistem Akademik dan Registrasi merupakan program berbasis Python yang dibuat untuk mengelola data akademik mahasiswa, dosen, mata kuliah, serta proses pengisian Kartu Rencana Studi (KRS).

Program ini merupakan implementasi materi Struktur Data dengan menggunakan beberapa struktur data linear dan non-linear.

Struktur data yang digunakan meliputi:

- **List:** Menyimpan data mahasiswa, dosen, mata kuliah, dan KRS.
- **Linked List:** Menyimpan riwayat perubahan KRS.
- **Stack:** Mengelola fitur undo untuk membatalkan aksi KRS terakhir.
- **Queue:** Mengelola antrean layanan registrasi.
- **Binary Search Tree (BST):** Mengelola dan mencari data mahasiswa berdasarkan NIM.
- **Hash Table:** Mengelola dan mencari mata kuliah berdasarkan kode mata kuliah.
- **Graph:** Mengelola hubungan prasyarat antar mata kuliah.

## 2. Anggota Kelompok

1. Nama: [Faaza Nur Laily Muyasaroh] - NIM: [12550121085]
2. Nama: [Habib Iskandar Azzikri] - NIM: [12550111191]
3. Nama: [Muhammad Fauzi Zamril] - NIM: [12550111391]


## 3. Kebutuhan Perangkat

Perangkat lunak dan kebutuhan untuk menjalankan program:

- Sistem Operasi: Windows.
- Code Editor: Visual Studio Code.
- Bahasa Pemrograman: Python 3.
- Terminal: Terminal bawaan Visual Studio Code.

**Library:**

Program menggunakan modul bawaan Python dan tidak memerlukan instalasi library eksternal.

## 4. Struktur Folder Proyek

```text
PROJECT_UAS_SD-main/
│
├── DATA/
│   └── data_simulasi.py
│
├── DS/
│   ├── __init__.py
│   ├── antrean.py
│   ├── bst.py
│   ├── daftar_data.py
│   ├── graph.py
│   ├── hash_table.py
│   ├── linked_list.py
│   └── stack.py
│
├── models/
│   ├── __init__.py
│   ├── dosen.py
│   ├── krs.py
│   ├── mahasiswa.py
│   └── matakuliah.py
│
├── main.py
├── sistem.py
├── tes_otomatis.py
├── benchmark.py
└── graph_variasi.py
```

## 5. Cara Menggunakan Program melalui Visual Studio Code

### A. Membuka Proyek

1. Ekstrak file proyek `PROJECT_UAS_SD_main.zip`.
2. Buka aplikasi Visual Studio Code.
3. Pilih menu **File → Open Folder**.
4. Cari folder `PROJECT_UAS_SD_main` yang sudah diekstrak.
5. Klik **Select Folder**.
6. Pastikan folder proyek berhasil terbuka dan file `main.py` terlihat pada bagian Explorer.

### B. Membuka Terminal

1. Pada bagian menu atas Visual Studio Code, pilih **Terminal**.
2. Klik **New Terminal**.
3. Terminal akan muncul pada bagian bawah VS Code.
4. Pastikan lokasi terminal berada di dalam folder `PROJECT_UAS_SD_main`.

### C. Memeriksa Python

Sebelum menjalankan program, pastikan Python sudah terpasang.

Ketik perintah berikut pada terminal VS Code:

```bash
python --version
```

Tekan Enter.

Jika Python sudah terpasang, terminal akan menampilkan versi Python.

### D. Menjalankan Program

1. Pastikan terminal berada di folder utama proyek.
2. Ketik perintah berikut:

```bash
python main.py
```

3. Tekan Enter.
4. Program akan berjalan dan menampilkan menu utama pada terminal VS Code.

### E. Menggunakan Menu Utama

Setelah program berjalan, akan muncul menu utama berikut:

```text
=== SISTEM AKADEMIK & REGISTRASI ===

1. Data Master (List)
2. Mahasiswa (BST)
3. Mata Kuliah (Hash Table)
4. Prasyarat MK (Graph)
5. KRS (List, Linked List, Stack)
6. Antrean Registrasi (Queue)
7. Benchmark Big-O
0. Keluar

Pilih:
```

Masukkan nomor menu yang ingin digunakan, kemudian tekan Enter.

**Penjelasan setiap menu:**

**1. Data Master (List)**

Digunakan untuk:
- Menampilkan data mahasiswa.
- Menampilkan data mata kuliah.
- Menampilkan data dosen.
- Menambahkan dosen.
- Mencari dosen berdasarkan ID.
- Menghapus dosen.

**2. Mahasiswa (BST)**

Digunakan untuk:
- Menambahkan mahasiswa.
- Mencari mahasiswa berdasarkan NIM.
- Menghapus mahasiswa.
- Menampilkan data menggunakan Preorder, Inorder, dan Postorder.
- Menampilkan bentuk Binary Search Tree.

**3. Mata Kuliah (Hash Table)**

Digunakan untuk:
- Menambahkan mata kuliah.
- Mencari mata kuliah berdasarkan kode.
- Menghapus mata kuliah.
- Mengatur dosen pengampu.
- Menampilkan isi Hash Table.
- Melihat Load Factor.

**4. Prasyarat MK (Graph)**

Digunakan untuk:
- Menampilkan hubungan prasyarat mata kuliah.
- Melihat prasyarat menggunakan BFS.
- Melihat prasyarat menggunakan DFS.
- Memeriksa kelayakan mahasiswa mengambil mata kuliah.
- Menambahkan relasi prasyarat.
- Menghapus relasi prasyarat.
- Melihat ilustrasi variasi Graph.

**5. KRS (List, Linked List, Stack)**

Digunakan untuk:
- Menambahkan mata kuliah ke KRS.
- Membatalkan KRS.
- Melakukan Undo aksi terakhir.
- Melihat riwayat KRS.
- Melihat Stack Undo.
- Melihat seluruh KRS.
- Menandai KRS sebagai Lulus.
- Melihat KRS berdasarkan mahasiswa.

**6. Antrean Registrasi (Queue)**

Digunakan untuk:
- Mengambil nomor antrean.
- Melayani antrean.
- Melihat daftar antrean registrasi.

**7. Benchmark Big-O**

Digunakan untuk mengukur dan membandingkan performa struktur data berdasarkan ukuran data yang berbeda.

**0. Keluar**

Digunakan untuk mengakhiri program.

### F. Mengakhiri Program

Untuk menghentikan program:

1. Masukkan angka `0` pada menu utama.
2. Tekan Enter.
3. Program akan menampilkan pesan `Selesai.`

## 6. Pengujian Program melalui VS Code

Selain menjalankan aplikasi utama, pengujian dapat dilakukan melalui terminal VS Code.

### A. Pengujian Otomatis

1. Buka terminal VS Code.
2. Pastikan berada di folder utama proyek.
3. Jalankan perintah:

```bash
python tes_otomatis.py
```

4. Tekan Enter.
5. Program akan menjalankan pengujian otomatis untuk memeriksa fungsi dan implementasi struktur data.

### B. Pengujian Benchmark

Untuk mengukur performa struktur data, jalankan:

```bash
python benchmark.py
```

Tekan Enter dan tunggu hingga proses pengukuran selesai.

Hasil pengujian disimpan dalam file `hasil_benchmark.txt`.

## 7. Informasi Tambahan

- Data awal mahasiswa, dosen, mata kuliah, prasyarat, dan riwayat kelulusan merupakan data simulasi.
- NIM harus terdiri dari 7 angka.
- Semester mahasiswa berada pada rentang 1–14.
- SKS mata kuliah berada pada rentang 1–6.
- Kode dan ID seperti NIM, kode mata kuliah, serta ID dosen otomatis diubah menjadi huruf kapital.
- Program dijalankan melalui terminal Visual Studio Code.
- Data yang ditambahkan selama program berjalan disimpan dalam memori program. Perubahan tersebut tidak otomatis disimpan secara permanen ketika program ditutup.

---

**Proyek Mata Kuliah Struktur Data**
